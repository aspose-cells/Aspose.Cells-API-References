---
title: Class SsrmEngine
second_title: Aspose.Cells for .NET API Reference
description: Aspose.Cells.GridJs.SsrmEngine class. The serverside row model SSRM engine. SSRM stores large worksheets as gzipcompressed row blocks on disk so the grid can load search and edit them without keeping the whole sheet in memory. The engine is a processwide singleton shared by all GridJs services it shuts down automatically when the process exits and Shutdown can be called earlier from the host applications stop hook to release builder tasks and workbook handles deterministically
type: docs
url: /net/aspose.cells.gridjs/ssrmengine/
---
## SsrmEngine class

The server-side row model (SSRM) engine. SSRM stores large worksheets as gzip-compressed row blocks on disk so the grid can load, search and edit them without keeping the whole sheet in memory. The engine is a process-wide singleton shared by all GridJs services; it shuts down automatically when the process exits, and [`Shutdown`](./shutdown/) can be called earlier from the host application's stop hook to release builder tasks and workbook handles deterministically.

```csharp
public sealed class SsrmEngine
```

## Methods

| Name | Description |
| --- | --- |
| static [GetOrCreate](../../aspose.cells.gridjs/ssrmengine/getorcreate/)() | Gets the process-wide SSRM engine instance, creating it on first use. Existing block data on disk is recovered automatically. |
| [ApplyOperationsAsync](../../aspose.cells.gridjs/ssrmengine/applyoperationsasync/)(string, string, string, CancellationToken) | Applies a batch of edit operations (cell values, row/column structure, widths, visibility, sorting) to an SSRM sheet and returns the operation result JSON with the new generation and version information. Edits are serialized per sheet and checked against an optimistic data version so concurrent writers cannot silently overwrite each other; small changes are committed immediately, while larger batches commit in the background and the response reports the pending state. Throws [`SsrmQueueFullException`](../ssrmqueuefullexception/) (HTTP 429) when the write queue is saturated. |
| [CurrentDrawingGenerationId](../../aspose.cells.gridjs/ssrmengine/currentdrawinggenerationid/)(string, string) | Returns the current generation id of a sheet, or null when it has none. Used to fill the currentGenerationId field of a 409 response body. |
| [EvictLingering](../../aspose.cells.gridjs/ssrmengine/evictlingering/)() | Evict Builders past the linger window (port of toy EvictLingering). Called by warmup-gated polling and Shutdown. |
| [GetStatus](../../aspose.cells.gridjs/ssrmengine/getstatus/)(string, string) | Returns a diagnostic JSON document describing the SSRM state of one sheet: current and historical generations, block readiness and builder activity. Returns `{"empty":true}` when the sheet has no SSRM state. |
| [InitAsync](../../aspose.cells.gridjs/ssrmengine/initasync/)(string, string, string, CancellationToken) | Initializes SSRM for one sheet and returns the init response JSON (generation id, sheet metadata and the first row blocks). When the workbook content has not changed since a previous init, the existing generation is reused and no rebuild happens; concurrent init requests for the same sheet are coalesced into a single execution. Throws [`SsrmQueueFullException`](../ssrmqueuefullexception/) when the build queue is saturated (HTTP 429). |
| [ReadBlockAsync](../../aspose.cells.gridjs/ssrmengine/readblockasync/)(string, string, string, int, CancellationToken) | Reads one gzip-compressed row block of a sheet. An empty or current *generationId* reads from the current generation; a block that is not built yet is built on demand. A stale *generationId* reads that historical generation read-only, and the result still reports the current generation id so the client can detect the change. Throws [`SsrmQueueFullException`](../ssrmqueuefullexception/) (HTTP 429) when on-demand building saturates the queue, FileNotFoundException (HTTP 404) when the block does not exist in the requested generation, and ArgumentOutOfRangeException (HTTP 400) when the block index is out of range in the current generation. |
| [ReadDrawingBundle](../../aspose.cells.gridjs/ssrmengine/readdrawingbundle/)(string, string, string) | Reads the drawing bundle (a zip archive) of a sheet generation for the SsrmBundle endpoint. The generation must be current. An empty generation id is rejected; a sheet without bundle bytes (for example a chart-only sheet) throws FileNotFoundException. |
| [SearchAsync](../../aspose.cells.gridjs/ssrmengine/searchasync/)(string, string, string, string, string, string, string, bool, bool, int, CancellationToken) | Runs an Excel-style search over the sheet blocks of the requested generation and returns the ordered matches. Throws [`SsrmQueueFullException`](../ssrmqueuefullexception/) (HTTP 429) when the search queue is saturated. |
| [Shutdown](../../aspose.cells.gridjs/ssrmengine/shutdown/)() | Shuts the engine down: stops background maintenance, cancels and disposes all block builders and releases their workbook handles. Safe to call more than once; pending requests are cancelled. Register this from the host application's stop hook for deterministic cleanup; otherwise the engine shuts down automatically when the process exits. |
| static [AssertLegacyWorkbookWriteAllowed](../../aspose.cells.gridjs/ssrmengine/assertlegacyworkbookwriteallowed/)(string) | Guards legacy whole-workbook mutation APIs: throws [`SsrmReadOnlyException`](../ssrmreadonlyexception/) when the workbook is SSRM-owned and the call does not originate from the SSRM edit path. SSRM workbooks must be modified through [`ApplyOperationsAsync`](./applyoperationsasync/). |
| static [IsEnabled](../../aspose.cells.gridjs/ssrmengine/isenabled/)() | Returns whether SSRM is enabled for this process. SSRM is enabled when [`BlockRowSize`](../ssrmoptions/blockrowsize/) is at least [`MinBlockRowSize`](../ssrmoptions/minblockrowsize/) and the application is not running in WASM mode. |
| static [IsSheetSsrm](../../aspose.cells.gridjs/ssrmengine/issheetssrm/)(Worksheet) | Returns whether the specified worksheet qualifies for SSRM: a sheet is served by SSRM once its number of data rows reaches [`BlockRowSize`](../ssrmoptions/blockrowsize/) and SSRM is enabled. |
| static [IsWorkbookSsrm](../../aspose.cells.gridjs/ssrmengine/isworkbookssrm/)(string) | Returns whether the workbook identified by this uid is served by SSRM, either through a live in-memory context or through block data already persisted on disk. |

### See Also

* namespace [Aspose.Cells.GridJs](../../aspose.cells.gridjs/)
* assembly [Aspose.Cells.GridJs](../../)


