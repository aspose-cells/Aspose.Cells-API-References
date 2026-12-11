---
title: SsrmEngine.ApplyOperationsAsync
second_title: Aspose.Cells for .NET API Reference
description: SsrmEngine method. Applies a batch of edit operations cell values row/column structure widths visibility sorting to an SSRM sheet and returns the operation result JSON with the new generation and version information. Edits are serialized per sheet and checked against an optimistic data version so concurrent writers cannot silently overwrite each other small changes are committed immediately while larger batches commit in the background and the response reports the pending state. Throws SsrmQueueFullException HTTP 429 when the write queue is saturated
type: docs
url: /net/aspose.cells.gridjs/ssrmengine/applyoperationsasync/
---
## SsrmEngine.ApplyOperationsAsync method

Applies a batch of edit operations (cell values, row/column structure, widths, visibility, sorting) to an SSRM sheet and returns the operation result JSON with the new generation and version information. Edits are serialized per sheet and checked against an optimistic data version so concurrent writers cannot silently overwrite each other; small changes are committed immediately, while larger batches commit in the background and the response reports the pending state. Throws [`SsrmQueueFullException`](../../ssrmqueuefullexception/) (HTTP 429) when the write queue is saturated.

```csharp
public Task<string> ApplyOperationsAsync(string uid, string sheetId, string opsJson, 
    CancellationToken ct)
```

| Parameter | Type | Description |
| --- | --- | --- |
| uid | String | The workbook uid. |
| sheetId | String | The sheet id, e.g. "s0". |
| opsJson | String | The operations batch JSON, e.g. {"ops":[{"type":"setCell","r":0,"c":0,"v":"x"}],"expectedDataVersion":-1}. |
| ct | CancellationToken | Cancellation token observing the caller's request lifetime. |

### Return Value

A JSON string describing the committed generation and versions.

### See Also

* class [SsrmEngine](../)
* namespace [Aspose.Cells.GridJs](../../../aspose.cells.gridjs/)
* assembly [Aspose.Cells.GridJs](../../../)


