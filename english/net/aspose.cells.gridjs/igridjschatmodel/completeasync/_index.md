---
title: IGridJsChatModel.CompleteAsync
second_title: Aspose.Cells for .NET API Reference
description: IGridJsChatModel method. Performs one model call. Returns the assistant message as JSON preserving tool call IDs
type: docs
url: /net/aspose.cells.gridjs/igridjschatmodel/completeasync/
---
## IGridJsChatModel.CompleteAsync method

Performs one model call. Returns the assistant message as JSON, preserving tool call IDs.

```csharp
public Task<string> CompleteAsync(string messagesJson, string toolsJson, 
    CancellationToken cancellationToken)
```

| Parameter | Type | Description |
| --- | --- | --- |
| messagesJson | String | The JSON array of chat messages. |
| toolsJson | String | The JSON array of tool definitions available to the model. |
| cancellationToken | CancellationToken | Token used to cancel the request. |

### Return Value

A JSON object representing the assistant message, including any tool call IDs.

### See Also

* interface [IGridJsChatModel](../)
* namespace [Aspose.Cells.GridJs](../../../aspose.cells.gridjs/)
* assembly [Aspose.Cells.GridJs](../../../)


