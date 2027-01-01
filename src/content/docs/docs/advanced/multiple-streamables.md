---
title: "多个可流式传输对象"
slug: "docs/advanced/multiple-streamables"
original: "https://ai-sdk.dev/docs/advanced/multiple-streamables"
sourceHash: "88d35f3ed4705fef0d67a255bdc438abe4c267e2ddba283b6150e172377aed3b"
---

## 多个可流式传输的 UI {#multiple-streamable-uis}

AI SDK RSC 的 API 允许你在单次请求中组合并返回任意数量的可流式传输 UI，同时返回其他数据。当你希望将 UI 拆分成较小的组件并分别进行流式传输时，这种方式非常有用。

```tsx title='app/actions.tsx'
'use server';

import { createStreamableUI } from '@ai-sdk/rsc';

export async function getWeather() {
  const weatherUI = createStreamableUI();
  const forecastUI = createStreamableUI();

  weatherUI.update(<div>Loading weather...</div>);
  forecastUI.update(<div>Loading forecast...</div>);

  getWeatherData().then(weatherData => {
    weatherUI.done(<div>{weatherData}</div>);
  });

  getForecastData().then(forecastData => {
    forecastUI.done(<div>{forecastData}</div>);
  });

  // Return both streamable UIs and other data fields.
  return {
    requestedAt: Date.now(),
    weather: weatherUI.value,
    forecast: forecastUI.value,
  };
}
```

客户端代码与前面的示例类似，不过[工具调用](/zh-doc-ai-sdk/docs/ai-sdk-core/tools-and-tool-calling/)将返回新的数据结构，其中包含天气和天气预报 UI。根据获取天气和预报数据的速度，这两个组件可能会独立更新。

## 嵌套的可流式传输 UI {#nested-streamable-uis}

你可以在其他 UI 组件中流式传输 UI 组件。这使你能够使用较小、可复用的组件构建复杂的 UI。在下面的示例中，我们将可流式传输的 `historyChart` 作为 prop 传给 `StockCard` 组件。StockCard 可以渲染 `historyChart`；当服务器返回新数据时，它会自动更新。

```tsx title='app/actions.tsx'
async function getStockHistoryChart({ symbol }: { symbol: string }) {
  'use server';

  const ui = createStreamableUI(<Spinner />);

  // We need to wrap this in an async IIFE to avoid blocking.
  (async () => {
    const price = await getStockPrice({ symbol });

    // Show a spinner as the history chart for now.
    const historyChart = createStreamableUI(<Spinner />);
    ui.done(<StockCard historyChart={historyChart.value} price={price} />);

    // Getting the history data and then update that part of the UI.
    const historyData = await fetch('https://my-stock-data-api.com');
    historyChart.done(<HistoryChart data={historyData} />);
  })();

  return ui;
}
```
