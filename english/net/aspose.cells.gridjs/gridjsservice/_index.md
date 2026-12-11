---
title: Class GridJsService
second_title: Aspose.Cells for .NET API Reference
description: Aspose.Cells.GridJs.GridJsService class. Provides the basic operation apis used in controller actions
type: docs
url: /net/aspose.cells.gridjs/gridjsservice/
---
## GridJsService class

Provides the basic operation apis used in controller actions.

```csharp
public class GridJsService : IGridJsService
```

## Constructors

| Name | Description |
| --- | --- |
| [GridJsService](gridjsservice/#constructor)(GridJsOptions) | The constructor for GridJsService for hosts that build the options object themselves (the browser WASM host, and any non-DI server setup). |
| [GridJsService](gridjsservice/#constructor_1)(IOptions&lt;GridJsOptions&gt;) | The default constructor for GridJsService. |

## Properties

| Name | Description |
| --- | --- |
| [Settings](../../aspose.cells.gridjs/gridjsservice/settings/) { get; set; } | Represents the workbook settings. |
| [SSRMWorkbookAuthorizer](../../aspose.cells.gridjs/gridjsservice/ssrmworkbookauthorizer/) { get; set; } | Gets or sets the SSRM workbook authorizer for access control. |
| [UserProvider](../../aspose.cells.gridjs/gridjsservice/userprovider/) { get; set; } | Gets or sets the user provider for multi-user collaboration. |

## Methods

| Name | Description |
| --- | --- |
| [AddImage](../../aspose.cells.gridjs/gridjsservice/addimage/#addimage)(string, string, string, byte[]) | Applies the add image from local file operation (file bytes come from JS FormData or any host). |
| [AddImage](../../aspose.cells.gridjs/gridjsservice/addimage/#addimage_1)(string, string, string, IFormFileCollection) | Applies the add image from local file operation. |
| [AddImageByURL](../../aspose.cells.gridjs/gridjsservice/addimagebyurl/)(string, string, string) | Applies the add image from remote URL operation. |
| [CheckInCacheForCollaborative](../../aspose.cells.gridjs/gridjsservice/checkincacheforcollaborative/)(string) | Checks whether the workbook instance is in the in-memory cache. Applies to collaborative mode only. |
| [ClearAllJsonCache](../../aspose.cells.gridjs/gridjsservice/clearalljsoncache/)() | Clears all JSON cache entries (memory and disk). |
| [ClearJsonCacheForUid](../../aspose.cells.gridjs/gridjsservice/clearjsoncacheforuid/)(string) | Clears all JSON cache entries belonging to the specified unique id. Call this after modifying the source file out of band so the next request regenerates the JSON. |
| [CopyImage](../../aspose.cells.gridjs/gridjsservice/copyimage/)(string, string) | Applies the copy image operation. |
| [Destroy](../../aspose.cells.gridjs/gridjsservice/destroy/)() | this method is for java only ,it implement the destroy method in DisposableBean ,which will be called automatically by Spring when finish request, actually it will call Dispose method |
| [DetailFileJsonWithUid](../../aspose.cells.gridjs/gridjsservice/detailfilejsonwithuid/#detailfilejsonwithuid_1)(string, string) | Gets JSON string for the file by the specified unique id. . |
| [DetailFileJsonWithUid](../../aspose.cells.gridjs/gridjsservice/detailfilejsonwithuid/#detailfilejsonwithuid)(Workbook, string, string) | Gets JSON string for the Workbook by the specified unique id. |
| [DetailStreamJson](../../aspose.cells.gridjs/gridjsservice/detailstreamjson/#detailstreamjson_1)(Stream, string) | Write the JSON string for the file to the stream . |
| [DetailStreamJson](../../aspose.cells.gridjs/gridjsservice/detailstreamjson/#detailstreamjson)(Stream, Workbook, string) | Write the JSON string for the Workbook to the stream |
| [DetailStreamJsonWithUid](../../aspose.cells.gridjs/gridjsservice/detailstreamjsonwithuid/#detailstreamjsonwithuid_1)(Stream, string, string) | Write the JSON string for the file to the stream by the specified unique id. |
| [DetailStreamJsonWithUid](../../aspose.cells.gridjs/gridjsservice/detailstreamjsonwithuid/#detailstreamjsonwithuid)(Stream, Workbook, string, string) | Write the JSON string for the Workbook to the stream by the specified unique id. |
| [Dispose](../../aspose.cells.gridjs/gridjsservice/dispose/)() | Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources. |
| [Download](../../aspose.cells.gridjs/gridjsservice/download/)(string, string, string) | Applies the download file operation |
| [GetFile](../../aspose.cells.gridjs/gridjsservice/getfile/)(string) | Get file stream |
| [GetWarningCallback](../../aspose.cells.gridjs/gridjsservice/getwarningcallback/)() | Gets custom warning callback for import file. |
| [Image](../../aspose.cells.gridjs/gridjsservice/image/)(string, string) | Get Stream of image. |
| [ImageUrl](../../aspose.cells.gridjs/gridjsservice/imageurl/)(string, string, string) | Gets the image URL. |
| [LazyLoadingJson](../../aspose.cells.gridjs/gridjsservice/lazyloadingjson/)(string, string) | Gets the JSON string of the specified sheet in the file from the cache using the specified unique id. |
| [LazyLoadingStreamJson](../../aspose.cells.gridjs/gridjsservice/lazyloadingstreamjson/)(Stream, string, string) | Writes the JSON string of the specified sheet in the file from the cache using the specified unique id to the stream.. |
| [Load](../../aspose.cells.gridjs/gridjsservice/load/)(string, string) | Gets the JSON string of the file from the cache using the specified unique id,set the output filename in the JSON. |
| [Ole](../../aspose.cells.gridjs/gridjsservice/ole/)(string, string, int, out string) | Gets the byte array data of the embedded ole object . |
| [PurgeExpiredJsonCache](../../aspose.cells.gridjs/gridjsservice/purgeexpiredjsoncache/)() | Purges JSON cache files on disk that exceeded the disk TTL, together with orphan metadata and leftover temp files. The library enforces the TTL lazily on read only, so files of workbooks that are never reopened would otherwise stay until the disk size limit evicts them; call this periodically (e.g. at startup or on a timer in the host application). Supported by the default cache implementation only. |
| [SetWarningCallback](../../aspose.cells.gridjs/gridjsservice/setwarningcallback/)(IWarningCallback) | Sets custom warning callback for import file. |
| [SsrmApplyOperationsAsync](../../aspose.cells.gridjs/gridjsservice/ssrmapplyoperationsasync/#ssrmapplyoperationsasync)(string, string, string) | Applies a server-side row model operation batch. |
| [SsrmApplyOperationsAsync](../../aspose.cells.gridjs/gridjsservice/ssrmapplyoperationsasync/#ssrmapplyoperationsasync_1)(string, string, string, CancellationToken) | Applies a server-side row model operation batch while observing caller cancellation. |
| [SsrmBlockAsync](../../aspose.cells.gridjs/gridjsservice/ssrmblockasync/#ssrmblockasync)(string, string, string, int) | Reads one compressed server-side row model block. |
| [SsrmBlockAsync](../../aspose.cells.gridjs/gridjsservice/ssrmblockasync/#ssrmblockasync_1)(string, string, string, int, CancellationToken) | Reads one compressed server-side row model block while observing caller cancellation. |
| [SsrmGenerationStatus](../../aspose.cells.gridjs/gridjsservice/ssrmgenerationstatus/#ssrmgenerationstatus)(string, string) | Gets generation diagnostics for a server-side row model sheet. |
| [SsrmGenerationStatus](../../aspose.cells.gridjs/gridjsservice/ssrmgenerationstatus/#ssrmgenerationstatus_1)(string, string, CancellationToken) | Gets generation diagnostics while observing caller cancellation. |
| [SsrmInitAsync](../../aspose.cells.gridjs/gridjsservice/ssrminitasync/#ssrminitasync)(string, string, string) | Initializes a server-side row model sheet. |
| [SsrmInitAsync](../../aspose.cells.gridjs/gridjsservice/ssrminitasync/#ssrminitasync_1)(string, string, string, CancellationToken) | Initializes a server-side row model sheet while observing caller cancellation. |
| [SsrmSearchAsync](../../aspose.cells.gridjs/gridjsservice/ssrmsearchasync/#ssrmsearchasync)(string, string, string, string, string, string, string, bool, bool, int) | Searches the current server-side row model generation for an Excel-style query. |
| [SsrmSearchAsync](../../aspose.cells.gridjs/gridjsservice/ssrmsearchasync/#ssrmsearchasync_1)(string, string, string, string, string, string, string, bool, bool, int, CancellationToken) | Searches the current server-side row model generation while observing caller cancellation. |
| [TranslateSheetAsync](../../aspose.cells.gridjs/gridjsservice/translatesheetasync/)(string, string, ITextTranslator, string) | Translate all the string value to the target language in the worksheet |
| [UpdateCell](../../aspose.cells.gridjs/gridjsservice/updatecell/)(string, string) | Applies the update operation. |
| static [ApplySsrmOptions](../../aspose.cells.gridjs/gridjsservice/applyssrmoptions/)(SsrmOptions) | Copies GridJsOptions.Ssrm into Config.Ssrm field by field. Public static: test seam and external assembly (mirror of ApplyJsonCacheOptions; Config.Ssrm is never replaced, so callers holding the static instance keep working). |

### See Also

* interface [IGridJsService](../igridjsservice/)
* namespace [Aspose.Cells.GridJs](../../aspose.cells.gridjs/)
* assembly [Aspose.Cells.GridJs](../../)


