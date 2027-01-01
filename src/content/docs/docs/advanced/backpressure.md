---
title: "背压"
slug: "docs/advanced/backpressure"
original: "https://ai-sdk.dev/docs/advanced/backpressure"
sourceHash: "b3651b62273e3c4a4447eec94f6e6c5ddeeed8ab1b76e007c50bcdcbfadd6a6d"
---

本页重点介绍流的背压（backpressure）与取消机制。使用 AI SDK 并不要求你掌握这些知识，不过对于感兴趣的读者，本页将深入解释 SDK 为何能够以优化的方式流式传输响应，以及它是如何实现的。

接下来，我们将通过一个简单的示例程序来探索背压与取消，讨论主动生产数据的方式可能引发的问题，并演示惰性生产如何解决这些问题。

## 流的背压与取消 {#back-pressure-and-cancellation-with-streams}

首先编写一个简单的示例程序：

```jsx
// A generator that will yield positive integers
async function* integers() {
  let i = 1;
  while (true) {
    console.log(`yielding ${i}`);
    yield i++;

    await sleep(100);
  }
}
function sleep(ms) {
  return new Promise(resolve => setTimeout(resolve, ms));
}

// Wraps a generator into a ReadableStream
function createStream(iterator) {
  return new ReadableStream({
    async start(controller) {
      for await (const v of iterator) {
        controller.enqueue(v);
      }
      controller.close();
    },
  });
}

// Collect data from stream
async function run() {
  // Set up a stream of integers
  const stream = createStream(integers());

  // Read values from our stream
  const reader = stream.getReader();
  for (let i = 0; i < 10_000; i++) {
    // we know our stream is infinite, so there's no need to check `done`.
    const { value } = await reader.read();
    console.log(`read ${value}`);

    await sleep(1_000);
  }
}
run();
```

在这个示例中，我们创建了一个依次产出正整数的异步生成器、一个包装整数生成器的 `ReadableStream`，以及一个从流中读取值的读取器。注意，整数生成器会打印 <code v-pre>"yielding ${i}"</code>，读取器则会打印 <code v-pre>"read ${value}"</code>。两者处理数据都需要一定时间：这里分别用生成器的 100 毫秒休眠和读取器的 1 秒休眠来模拟。

## 背压 {#back-pressure}

如果运行这个程序，你会注意到一个有趣的现象：每出现一条“read”日志，大约就会出现十条“yield”日志。这似乎很显然，因为生成器推送值的速度是读取器获取值速度的十倍。但这也意味着一个问题：`stream` 必须维护一个不断增大的队列，存放已推入却尚未取出的数据项。

问题源于我们将生成器包装成流的方式。注意 `start` 处理函数中的 `for await (…)`。这是一个**主动执行（eager）**的循环，它持续运行，不断从生成器获取下一个值并将其放入流的队列中。这意味着我们的流不遵循背压机制，即消费者向生产者发出的“*暂时*不需要更多值”的信号。实际上，我们相当于启动了一个持续向流中推送更多数据的执行线程，它以最快的速度立即推送新数据。更糟糕的是，当我们不需要额外数据时，也无法通知它停止运行。

为解决这个问题，`ReadableStream` 支持 `pull` 处理函数。每当消费者尝试从流中读取更多数据（且内部队列中没有现成数据）时，就会调用 `pull`。但仅将 `for await(…)` 移到 `pull` 中还不够，我们还需要将主动入队改为**惰性入队（lazy）**。完成这两个改变之后，就可以响应消费者的需求：需要更多数据时，我们可以轻松生产；不需要时，就无需花时间做多余的工作。

```jsx
function createStream(iterator) {
  return new ReadableStream({
    async pull(controller) {
      const { value, done } = await iterator.next();

      if (done) {
        controller.close();
      } else {
        controller.enqueue(value);
      }
    },
  });
}
```

现在 `createStream` 的代码略微长了一些，但新增代码很重要。首先，我们需要手动调用 `iterator.next()` 方法。它返回一个 `Promise`，其兑现值是类型签名为 `{ done: boolean, value: T }` 的对象。如果 `done` 为 `true`，说明迭代器不会再产出任何值，我们必须调用 `close` 关闭流（这样消费者就能知道流也已经完成了值的生产）。否则，需要调用 `enqueue` 将刚产生的值放入队列。

运行程序后，可以看到“yield”与“read”日志已经成对出现。我们不再每读取一个整数就产出十个整数了！同时，流的内部缓冲区只需要维护一个数据项。实际上，我们把控制权交给了消费者，由它按需触发新值的生产。很不错！

## 取消 {#cancellation}

回到最初主动生产的示例，只做一处小修改：现在不再读取 10,000 个整数，而是只读取 3 个：

```jsx
// A generator that will yield positive integers
async function* integers() {
  let i = 1;
  while (true) {
    console.log(`yielding ${i}`);
    yield i++;

    await sleep(100);
  }
}
function sleep(ms) {
  return new Promise(resolve => setTimeout(resolve, ms));
}

// Wraps a generator into a ReadableStream
function createStream(iterator) {
  return new ReadableStream({
    async start(controller) {
      for await (const v of iterator) {
        controller.enqueue(v);
      }
      controller.close();
    },
  });
}
// Collect data from stream
async function run() {
  // Set up a stream of integers
  const stream = createStream(integers());

  // Read values from our stream
  const reader = stream.getReader();
  // We're only reading 3 items this time:
  for (let i = 0; i < 3; i++) {
    // we know our stream is infinite, so there's no need to check `done`.
    const { value } = await reader.read();
    console.log(`read ${value}`);

    await sleep(1000);
  }
}
run();
```

我们又回到了产出的值数量是读取数量十倍的情况。但请注意，读完三个值后，生成器仍在继续产出新值。我们知道读取器永远不会再次读取，可流却不知道！主动执行的 `for await (…)` 会无限运行，不断输出日志、将新值加入流的缓冲区，使内存占用持续增加，直到耗尽程序所有可用内存。

修复方法完全相同：使用 `pull` 和手动迭代。通过***惰性***地生产值，我们将整数生成器的生命周期与读取器的生命周期关联起来。一旦停止读取，也就停止产出：

```jsx
// Wraps a generator into a ReadableStream
function createStream(iterator) {
  return new ReadableStream({
    async pull(controller) {
      const { value, done } = await iterator.next();

      if (done) {
        controller.close();
      } else {
        controller.enqueue(value);
      }
    },
  });
}
```

由于解决方法与实现背压相同，可以看出它们其实是同一问题的两个方面：向流中推送值应采用**惰性**方式，主动推送则会导致上述可预见的问题。

## 将流的惰性机制应用于 AI 响应 {#tying-stream-laziness-to-ai-responses}

现在假设你正在将 AIBot 服务集成到产品中。用户可以输入提示词“从 1 数到无穷大”，浏览器请求你的 AI API 端点，服务端则连接 AIBot 获取响应。然而，“无穷大”是无限的，响应永远不会结束！

几秒后，用户觉得无聊，离开了页面。或者你正在本地开发，热模块重载导致页面刷新。浏览器已经结束与 API 端点的连接，但你的服务端会结束与 AIBot 的连接吗？

如果采用主动执行的 `for await (...)` 方式，连接仍然在运行，服务端会持续向 AIBot 请求越来越多的数据。我们的服务端启动了一个“线程”，却没有任何信号告诉它何时结束主动拉取。最终服务端将耗尽内存（别忘了，已经没有活动的 fetch 连接来读取缓冲中的响应并释放它们了）。

采用惰性方式，这一问题就能得到处理。因为流只会在消费者请求时才向 AIBot 请求新数据，离开页面自然会释放所有资源。fetch 连接被中止，服务端可以清理响应。与该响应关联的 `ReadableStream` 此时便可被垃圾回收，进而释放它持有的 AIBot 连接。

## 延伸阅读 {#ai-sdk-read-more}

- [多个流式对象](/zh-doc-ai-sdk/docs/advanced/multiple-streamables/)：了解如何在应用中处理多个流式对象。
- [限流](/zh-doc-ai-sdk/docs/advanced/rate-limiting/)：了解如何对应用进行限流。
- [使用语言模型渲染 UI](/zh-doc-ai-sdk/docs/advanced/rendering-ui-with-language-models/)：使用语言模型渲染 UI。
- [将语言模型用作路由器](/zh-doc-ai-sdk/docs/advanced/model-as-router/)：生成式用户界面与作为路由器的语言模型。
