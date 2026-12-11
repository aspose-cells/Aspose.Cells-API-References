---
title: SsrmEngine.ReadBlockAsync
second_title: Aspose.Cells for .NET API Reference
description: SsrmEngine method. Reads one gzipcompressed row block of a sheet. An empty or current generationId reads from the current generation a block that is not built yet is built on demand. A stale generationId reads that historical generation readonly and the result still reports the current generation id so the client can detect the change. Throws SsrmQueueFullException HTTP 429 when ondemand building saturates the queue FileNotFoundException HTTP 404 when the block does not exist in the requested generation and ArgumentOutOfRangeException HTTP 400 when the block index is out of range in the current generation
type: docs
url: /net/aspose.cells.gridjs/ssrmengine/readblockasync/
---
## SsrmEngine.ReadBlockAsync method

Reads one gzip-compressed row block of a sheet. An empty or current *generationId* reads from the current generation; a block that is not built yet is built on demand. A stale *generationId* reads that historical generation read-only, and the result still reports the current generation id so the client can detect the change. Throws [`SsrmQueueFullException`](../../ssrmqueuefullexception/) (HTTP 429) when on-demand building saturates the queue, FileNotFoundException (HTTP 404) when the block does not exist in the requested generation, and ArgumentOutOfRangeException (HTTP 400) when the block index is out of range in the current generation.

```csharp
public Task<SsrmBlockResult> ReadBlockAsync(string uid, string sheetId, string generationId, 
    int blockIdx, CancellationToken ct)
```

| Parameter | Type | Description |
| --- | --- | --- |
| uid | String | The workbook uid. |
| sheetId | String | The sheet id, e.g. "s0". |
| generationId | String | The generation to read from; empty means the current generation. |
| blockIdx | Int32 | Zero-based block index. |
| ct | CancellationToken | Cancellation token observing the caller's request lifetime. |

### Return Value

The block payload with its generation and version information.

### See Also

* class [SsrmBlockResult](../../ssrmblockresult/)
* class [SsrmEngine](../)
* namespace [Aspose.Cells.GridJs](../../../aspose.cells.gridjs/)
* assembly [Aspose.Cells.GridJs](../../../)


