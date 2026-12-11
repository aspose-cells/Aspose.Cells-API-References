---
title: SsrmEngine.InitAsync
second_title: Aspose.Cells for .NET API Reference
description: SsrmEngine method. Initializes SSRM for one sheet and returns the init response JSON generation id sheet metadata and the first row blocks. When the workbook content has not changed since a previous init the existing generation is reused and no rebuild happens concurrent init requests for the same sheet are coalesced into a single execution. Throws SsrmQueueFullException when the build queue is saturated HTTP 429
type: docs
url: /net/aspose.cells.gridjs/ssrmengine/initasync/
---
## SsrmEngine.InitAsync method

Initializes SSRM for one sheet and returns the init response JSON (generation id, sheet metadata and the first row blocks). When the workbook content has not changed since a previous init, the existing generation is reused and no rebuild happens; concurrent init requests for the same sheet are coalesced into a single execution. Throws [`SsrmQueueFullException`](../../ssrmqueuefullexception/) when the build queue is saturated (HTTP 429).

```csharp
public Task<string> InitAsync(string uid, string sheetId, string locale, CancellationToken ct)
```

| Parameter | Type | Description |
| --- | --- | --- |
| uid | String | The workbook uid. |
| sheetId | String | The sheet id, e.g. "s0". |
| locale | String | Optional locale used for localized cell display values. |
| ct | CancellationToken | Cancellation token observing the caller's request lifetime. |

### Return Value

A JSON string with the generation id, metadata and first blocks.

### See Also

* class [SsrmEngine](../)
* namespace [Aspose.Cells.GridJs](../../../aspose.cells.gridjs/)
* assembly [Aspose.Cells.GridJs](../../../)


