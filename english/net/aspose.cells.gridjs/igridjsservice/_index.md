---
title: Interface IGridJsService
second_title: Aspose.Cells for .NET API Reference
description: Aspose.Cells.GridJs.IGridJsService interface. Reprensents the basic operation apis interface used in controller actions
type: docs
url: /net/aspose.cells.gridjs/igridjsservice/
---
## IGridJsService interface

Reprensents the basic operation apis interface used in controller actions.

```csharp
public interface IGridJsService : IDisposable
```

## Methods

| Name | Description |
| --- | --- |
| [AddImage](../../aspose.cells.gridjs/igridjsservice/addimage/#addimage)(string, string, string, byte[]) | Applies the add image from local file operation, taking the image bytes directly. |
| [AddImage](../../aspose.cells.gridjs/igridjsservice/addimage/#addimage_1)(string, string, string, IFormFileCollection) | Applies the add image from local file operation, taking the uploaded form files. |
| [AddImageByURL](../../aspose.cells.gridjs/igridjsservice/addimagebyurl/)(string, string, string) | Applies the add image from remote URL operation. |
| [CheckInCacheForCollaborative](../../aspose.cells.gridjs/igridjsservice/checkincacheforcollaborative/)(string) | Check wether workbook instance is in memory cache .this method is apply for Collaborative mode only. |
| [ClearAllJsonCache](../../aspose.cells.gridjs/igridjsservice/clearalljsoncache/)() | Clears all JSON cache entries (memory and disk). |
| [ClearJsonCacheForUid](../../aspose.cells.gridjs/igridjsservice/clearjsoncacheforuid/)(string) | Clears all JSON cache entries belonging to the specified unique id. Call this after modifying the source file out of band so the next request regenerates the JSON. |
| [CopyImage](../../aspose.cells.gridjs/igridjsservice/copyimage/)(string, string) | Applies the copy image operation. |
| [DetailFileJsonWithUid](../../aspose.cells.gridjs/igridjsservice/detailfilejsonwithuid/#detailfilejsonwithuid_1)(string, string) | Gets JSON string for the file by the specified unique id. . |
| [DetailFileJsonWithUid](../../aspose.cells.gridjs/igridjsservice/detailfilejsonwithuid/#detailfilejsonwithuid)(Workbook, string, string) | Gets JSON string for the Workbook by the specified unique id. |
| [DetailStreamJson](../../aspose.cells.gridjs/igridjsservice/detailstreamjson/#detailstreamjson_1)(Stream, string) | Write the JSON string for the Workbook to the stream |
| [DetailStreamJson](../../aspose.cells.gridjs/igridjsservice/detailstreamjson/#detailstreamjson)(Stream, Workbook, string) | Write the JSON string for the Workbook to the stream |
| [DetailStreamJsonWithUid](../../aspose.cells.gridjs/igridjsservice/detailstreamjsonwithuid/#detailstreamjsonwithuid_1)(Stream, string, string) | Write the JSON string for the file to the stream by the specified unique id. |
| [DetailStreamJsonWithUid](../../aspose.cells.gridjs/igridjsservice/detailstreamjsonwithuid/#detailstreamjsonwithuid)(Stream, Workbook, string, string) | Write the JSON string for the Workbook to the stream by the specified unique id. |
| [Download](../../aspose.cells.gridjs/igridjsservice/download/)(string, string, string) | Applies the download file operation |
| [GetFile](../../aspose.cells.gridjs/igridjsservice/getfile/)(string) | Get file stream |
| [GetWarningCallback](../../aspose.cells.gridjs/igridjsservice/getwarningcallback/)() | Gets custom warning callback for import file. |
| [Image](../../aspose.cells.gridjs/igridjsservice/image/)(string, string) | Get Stream of image. |
| [ImageUrl](../../aspose.cells.gridjs/igridjsservice/imageurl/)(string, string, string) | Gets the image URL. |
| [LazyLoadingJson](../../aspose.cells.gridjs/igridjsservice/lazyloadingjson/)(string, string) | Gets the JSON string of the specified sheet in the file from the cache using the specified unique id. |
| [LazyLoadingStreamJson](../../aspose.cells.gridjs/igridjsservice/lazyloadingstreamjson/)(Stream, string, string) | Writes the JSON string of the specified sheet in the file from the cache using the specified unique id to the stream.. |
| [Load](../../aspose.cells.gridjs/igridjsservice/load/)(string, string) | Gets the JSON string of the file from the cache using the specified unique id,set the output filename in the JSON. |
| [Ole](../../aspose.cells.gridjs/igridjsservice/ole/)(string, string, int, out string) | Gets the byte array data of the embedded ole object . |
| [PurgeExpiredJsonCache](../../aspose.cells.gridjs/igridjsservice/purgeexpiredjsoncache/)() | Purges JSON cache files on disk that exceeded the disk TTL, together with orphan metadata and leftover temp files. The library enforces the TTL lazily on read only, so files of workbooks that are never reopened would otherwise stay until the disk size limit evicts them; call this periodically (e.g. at startup or on a timer in the host application). Supported by the default cache implementation only. |
| [SetWarningCallback](../../aspose.cells.gridjs/igridjsservice/setwarningcallback/)(IWarningCallback) | Sets custom warning callback for import file. |
| [SsrmApplyOperationsAsync](../../aspose.cells.gridjs/igridjsservice/ssrmapplyoperationsasync/#ssrmapplyoperationsasync)(string, string, string) | Applies a server-side row model operation batch. |
| [SsrmApplyOperationsAsync](../../aspose.cells.gridjs/igridjsservice/ssrmapplyoperationsasync/#ssrmapplyoperationsasync_1)(string, string, string, CancellationToken) | Applies a server-side row model operation batch while observing caller cancellation. |
| [SsrmBlockAsync](../../aspose.cells.gridjs/igridjsservice/ssrmblockasync/#ssrmblockasync)(string, string, string, int) | Reads one compressed server-side row model block. |
| [SsrmBlockAsync](../../aspose.cells.gridjs/igridjsservice/ssrmblockasync/#ssrmblockasync_1)(string, string, string, int, CancellationToken) | Reads one compressed server-side row model block while observing caller cancellation. |
| [SsrmGenerationStatus](../../aspose.cells.gridjs/igridjsservice/ssrmgenerationstatus/#ssrmgenerationstatus)(string, string) | Gets generation diagnostics for a server-side row model sheet. |
| [SsrmGenerationStatus](../../aspose.cells.gridjs/igridjsservice/ssrmgenerationstatus/#ssrmgenerationstatus_1)(string, string, CancellationToken) | Gets generation diagnostics while observing caller cancellation. |
| [SsrmInitAsync](../../aspose.cells.gridjs/igridjsservice/ssrminitasync/#ssrminitasync)(string, string, string) | Initializes a server-side row model sheet and returns its metadata and first blocks. |
| [SsrmInitAsync](../../aspose.cells.gridjs/igridjsservice/ssrminitasync/#ssrminitasync_1)(string, string, string, CancellationToken) | Initializes a server-side row model sheet while observing caller cancellation. |
| [SsrmSearchAsync](../../aspose.cells.gridjs/igridjsservice/ssrmsearchasync/#ssrmsearchasync)(string, string, string, string, string, string, string, bool, bool, int) | Searches the current server-side row model generation for an Excel-style query. |
| [SsrmSearchAsync](../../aspose.cells.gridjs/igridjsservice/ssrmsearchasync/#ssrmsearchasync_1)(string, string, string, string, string, string, string, bool, bool, int, CancellationToken) | Searches the current server-side row model generation while observing caller cancellation. |
| [UpdateCell](../../aspose.cells.gridjs/igridjsservice/updatecell/)(string, string) | Applies the update operation. |

### See Also

* namespace [Aspose.Cells.GridJs](../../aspose.cells.gridjs/)
* assembly [Aspose.Cells.GridJs](../../)


