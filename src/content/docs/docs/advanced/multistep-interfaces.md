---
title: "多步骤界面"
slug: "docs/advanced/multistep-interfaces"
original: "https://ai-sdk.dev/docs/advanced/multistep-interfaces"
sourceHash: "2cdde8b7fa0158522bc8ce83af6d9ddde5dd27ddf2c25399a6178366a8c932c6"
---

多步骤界面指的是需要执行多个独立步骤才能完成特定任务的用户界面。

要理解多步骤界面，了解以下两个概念十分重要：

- 工具组合
- 应用上下文

**工具组合**是将多个[工具](/zh-doc-ai-sdk/docs/ai-sdk-core/tools-and-tool-calling/)组合起来创建新工具的过程。这是一个强大的概念，可以让你将复杂任务拆解为更小、更容易管理的步骤。

**应用上下文**指应用在任意时刻的状态，其中包括用户输入、语言模型的输出以及其他相关信息。

设计多步骤界面时，你需要考虑如何将应用中的工具组合起来，形成连贯的用户体验，同时还要考虑随着用户在界面中逐步操作，应用上下文如何发生变化。

## 应用上下文 {#application-context}

可以将应用上下文理解为用户与语言模型之间的对话历史。上下文越丰富，模型就有越多的信息可以用于生成相关响应。

在多步骤界面中，应用上下文变得更加重要。这是因为**用户在某个步骤中的输入可能会影响模型在下一步骤中的输出**。

例如，假设有一款帮助用户追踪每日食物摄入量的饮食记录应用。语言模型获得了以下工具：

- `log_meal` 接收食物名称、数量、进食时间等参数，用于记录一餐。
- `delete_meal` 接收要删除的餐食名称。

用户记录一餐时，模型会生成响应，确认这餐已经记录。

```txt {2}
User: Log a chicken shawarma for lunch.
Tool: log_meal("chicken shawarma", "250g", "12:00 PM")
Model: Chicken shawarma has been logged for lunch.
```

当用户决定删除这餐时，模型应当能够参考上一步来确定要删除哪一餐。

```txt {7}
User: Log a chicken shawarma for lunch.
Tool: log_meal("chicken shawarma", "250g", "12:00 PM")
Model: Chicken shawarma has been logged for lunch.
...
...
User: I skipped lunch today, can you update my log?
Tool: delete_meal("chicken shawarma")
Model: Chicken shawarma has been deleted from your log.
```

在这个示例中，管理应用上下文对于模型生成正确的响应十分重要。模型需要掌握先前操作的信息，才能据此生成 `delete_meal` 工具所需的参数。

## 工具组合 {#tool-composition}

工具组合是将多个工具组合起来创建新工具的过程。这涉及定义每个工具的输入和输出，以及它们如何相互交互。

如何将这些工具组合起来形成多步骤界面，其设计对于应用的用户体验和模型生成正确输出的能力都至关重要。

例如，假设有一个能够帮助用户预订航班的航班预订助手。可以为该助手设计以下工具：

- `searchFlights`：根据用户查询搜索航班。
- `lookupFlight`：根据航班号查询特定航班的详细信息。
- `bookFlight`：根据用户选择预订航班。

当用户希望查询特定航线的航班时，会调用 `searchFlights` 工具。这通常意味着工具应能够接收出发地和目的地等参数。

当用户希望了解某个特定航班的更多详情时，会调用 `lookupFlight` 工具。这通常意味着工具应能够接收航班号等参数并返回座位可用情况。

当用户决定预订航班时，会调用 `bookFlight` 工具。为了确定要预订的航班，该工具应能够接收航班号、出行日期和乘客详情等参数。

因此，用户与模型之间的对话可能如下所示：

```txt {8}
User: I want to book a flight from New York to London.
Tool: searchFlights("New York", "London")
Model: Here are the available flights from New York to London.
User: I want to book flight number BA123 on 12th December for myself and my wife.
Tool: lookupFlight("BA123") -> "4 seats available"
Model: Sure, there are seats available! Can you provide the names of the passengers?
User: John Doe and Jane Doe.
Tool: bookFlight("BA123", "12th December", ["John Doe", "Jane Doe"])
Model: Your flight has been booked!
```

`lookupFlight` 返回之后，`bookFlight` 工具所需的乘客详情尚未出现在应用上下文中。模型会向用户询问这些详情；当用户提供姓名后，模型就可以调用 `bookFlight`。

假设用户已登录应用，还可以提供一个查询乘客信息的工具，让模型在调用 `bookFlight` 前先调用它。这样，模型就无需向用户询问乘客详情，可以继续预订。

```txt {5,6}
User: I want to book a flight from New York to London.
Tool: searchFlights("New York", "London")
Model: Here are the available flights from New York to London.
User: I want to book flight number BA123 on 12th December for myself and my wife.
Tool: lookupContacts() -> ["John Doe", "Jane Doe"]
Tool: bookFlight("BA123", "12th December", ["John Doe", "Jane Doe"])
Model: Your flight has been booked!
```

在调用 `bookFlight` 工具之前先调用 `lookupContacts` 工具，可以确保在预订航班时乘客详情已存在于应用上下文中。这样，模型能够减少用户需要执行的步骤，并利用其调用工具来补充上下文的能力，使用这些信息完成预订流程。

现在，我们引入另一个名为 `lookupBooking` 的工具，它可以将乘客姓名作为参数，展示预订详情。该工具能够与已有的工具组合，为用户提供更完整的体验。

```txt {2-4}
User: What's the status of my wife's upcoming flight?
Tool: lookupContacts() -> ["John Doe", "Jane Doe"]
Tool: lookupBooking("Jane Doe") -> "BA123 confirmed"
Tool: lookupFlight("BA123") -> "Flight BA123 is scheduled to depart on 12th December."
Model: Your wife's flight BA123 is confirmed and scheduled to depart on 12th December.
```

在这个示例中，`lookupBooking` 工具用于向用户展示他妻子即将搭乘的航班的状态。通过将这一工具与已有工具组合，模型能够生成包含预订状态和航班出发日期的响应，而不要求用户提供额外信息。

因此，你设计的能够相互组合的工具越多，应用就能变得越复杂、越强大。
