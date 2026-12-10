---
title: GridJsService
second_title: Aspose.Cells for Java API Reference
description: Provides the basic operation apis used in controller actions.
type: docs
url: /java/com.aspose.gridjs/gridjsservice/
---

**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
[com.aspose.gridjs.IGridJsService](../../com.aspose.gridjs/igridjsservice)
```
public class GridJsService implements IGridJsService
```

Provides the basic operation apis used in controller actions.
## Constructors

| Constructor | Description |
| --- | --- |
| [GridJsService(GridJsOptions options)](#GridJsService-com.aspose.gridjs.GridJsOptions-) | The constructor for GridJsService for hosts that build the options object themselves (the browser WASM host, and any non-DI server setup). |
## Methods

| Method | Description |
| --- | --- |
| [addImage(String p, String uid, InputStream filestream)](#addImage-java.lang.String-java.lang.String-java.io.InputStream-) | Applies the add image from local file operation. |
| [addImageByURL(String p, String uid, InputStream filestream, String imageurl)](#addImageByURL-java.lang.String-java.lang.String-java.io.InputStream-java.lang.String-) | Applies the add image from local file operation. |
| [applySsrmOptions(SsrmOptions options)](#applySsrmOptions-com.aspose.gridjs.SsrmOptions-) | Copies GridJsOptions.Ssrm into Config.Ssrm field by field. |
| [checkInCacheForCollaborative(String uid)](#checkInCacheForCollaborative-java.lang.String-) | Checks whether the workbook instance is in the in-memory cache. |
| [clearAllJsonCache()](#clearAllJsonCache--) | Clears all JSON cache entries (memory and disk). |
| [clearJsonCacheForUid(String uid)](#clearJsonCacheForUid-java.lang.String-) | Clears all JSON cache entries belonging to the specified unique id. |
| [copyImage(String p, String uid)](#copyImage-java.lang.String-java.lang.String-) | Applies the copy image operation. |
| [destroy()](#destroy--) | this method is for java only ,it implement the destroy method in DisposableBean ,which will be called automatically by Spring when finish request, actually it will call Dispose method |
| [detailFileJsonWithUid(String filePath, String uid)](#detailFileJsonWithUid-java.lang.String-java.lang.String-) | Gets JSON string for the file by the specified unique id. . |
| [detailStreamJson(OutputStream stream, String filePath)](#detailStreamJson-java.io.OutputStream-java.lang.String-) | Write the JSON string for the file to the stream . |
| [detailStreamJsonWithUid(OutputStream stream, String filePath, String uid)](#detailStreamJsonWithUid-java.io.OutputStream-java.lang.String-java.lang.String-) | Write the JSON string for the file to the stream by the specified unique id. |
| [dispose()](#dispose--) | Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources. |
| [download(String p, String uid, String filename)](#download-java.lang.String-java.lang.String-java.lang.String-) | Applies the download file operation |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getFile(String fileid)](#getFile-java.lang.String-) | Get file stream |
| [getSSRMWorkbookAuthorizer()](#getSSRMWorkbookAuthorizer--) | Gets or sets the SSRM workbook authorizer for access control. |
| [getSettings()](#getSettings--) | Represents the workbook settings. |
| [getUserProvider()](#getUserProvider--) | Gets or sets the user provider for multi-user collaboration. |
| [hashCode()](#hashCode--) |  |
| [image(String uid, String picid)](#image-java.lang.String-java.lang.String-) | Get Stream of image. |
| [imageUrl(String baseURL, String picid, String uid)](#imageUrl-java.lang.String-java.lang.String-java.lang.String-) | Gets the image URL. |
| [lazyLoadingJson(String sheetName, String uid)](#lazyLoadingJson-java.lang.String-java.lang.String-) | Gets the JSON string of the specified sheet in the file from the cache using the specified unique id. |
| [lazyLoadingStreamJson(OutputStream stream, String sheetName, String uid)](#lazyLoadingStreamJson-java.io.OutputStream-java.lang.String-java.lang.String-) | Writes the JSON string of the specified sheet in the file from the cache using the specified unique id to the stream.. |
| [load(String uid, String filename)](#load-java.lang.String-java.lang.String-) | Gets the JSON string of the file from the cache using the specified unique id,set the output filename in the JSON. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [ole(String uid, String sheetname, int oleid, String label)](#ole-java.lang.String-java.lang.String-int-java.lang.String-) | Gets the byte array data of the embedded ole object . |
| [purgeExpiredJsonCache()](#purgeExpiredJsonCache--) | Purges JSON cache files on disk that exceeded the disk TTL, together with orphan metadata and leftover temp files. |
| [setSSRMWorkbookAuthorizer(ISsrmWorkbookAuthorizer value)](#setSSRMWorkbookAuthorizer-com.aspose.gridjs.ISsrmWorkbookAuthorizer-) | Gets or sets the SSRM workbook authorizer for access control. |
| [setSettings(GridWorkbookSettings value)](#setSettings-com.aspose.gridjs.GridWorkbookSettings-) | Represents the workbook settings. |
| [setSkipPermissionCheck(boolean v)](#setSkipPermissionCheck-boolean-) | Sets whether permission checks are skipped. |
| [setUserProvider(CoWorkUserProvider value)](#setUserProvider-com.aspose.gridjs.CoWorkUserProvider-) | Gets or sets the user provider for multi-user collaboration. |
| [ssrmApplyOperationsAsync(String uid, String sheetId, String opsJson)](#ssrmApplyOperationsAsync-java.lang.String-java.lang.String-java.lang.String-) | Applies a server-side row model operation batch. |
| [ssrmBlockAsync(String uid, String sheetId, String generationId, int blockIdx)](#ssrmBlockAsync-java.lang.String-java.lang.String-java.lang.String-int-) | Reads one compressed server-side row model block. |
| [ssrmGenerationStatus(String uid, String sheetId)](#ssrmGenerationStatus-java.lang.String-java.lang.String-) | Gets generation diagnostics for a server-side row model sheet. |
| [ssrmInitAsync(String uid, String sheetId, String locale)](#ssrmInitAsync-java.lang.String-java.lang.String-java.lang.String-) | Initializes a server-side row model sheet. |
| [ssrmSearchAsync(String uid, String sheetId, String generationId, String query, String lookin, String within, String searchBy, boolean isCaseSense, boolean matchWhole, int maxResults)](#ssrmSearchAsync-java.lang.String-java.lang.String-java.lang.String-java.lang.String-java.lang.String-java.lang.String-java.lang.String-boolean-boolean-int-) | Searches the current server-side row model generation for an Excel-style query. |
| [toString()](#toString--) |  |
| [translateSheetAsync(String uid, String sheetName, ITextTranslator translator, String targetLanguage)](#translateSheetAsync-java.lang.String-java.lang.String-com.aspose.gridjs.ITextTranslator-java.lang.String-) | Translate all the string value to the target language in the worksheet |
| [updateCell(String p, String uid)](#updateCell-java.lang.String-java.lang.String-) | Applies the update operation. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### GridJsService(GridJsOptions options) {#GridJsService-com.aspose.gridjs.GridJsOptions-}
```
public GridJsService(GridJsOptions options)
```


The constructor for GridJsService for hosts that build the options object themselves (the browser WASM host, and any non-DI server setup).

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| options | [GridJsOptions](../../com.aspose.gridjs/gridjsoptions) | The GridJs configuration options. |

### addImage(String p, String uid, InputStream filestream) {#addImage-java.lang.String-java.lang.String-java.io.InputStream-}
```
public String addImage(String p, String uid, InputStream filestream)
```


Applies the add image from local file operation.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| p | java.lang.String | The JSON string parameter |
| uid | java.lang.String | The unique id for the file cache. |
| filestream | java.io.InputStream | The filestream of the image |

**Returns:**
java.lang.String - The JSON string result
### addImageByURL(String p, String uid, InputStream filestream, String imageurl) {#addImageByURL-java.lang.String-java.lang.String-java.io.InputStream-java.lang.String-}
```
public String addImageByURL(String p, String uid, InputStream filestream, String imageurl)
```


Applies the add image from local file operation.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| p | java.lang.String | The JSON string parameter |
| uid | java.lang.String | The unique id for the file cache. |
| filestream | java.io.InputStream | The filestream of the image |
| imageurl | java.lang.String | Specify the image URL. |

**Returns:**
java.lang.String - The JSON string result
### applySsrmOptions(SsrmOptions options) {#applySsrmOptions-com.aspose.gridjs.SsrmOptions-}
```
public static void applySsrmOptions(SsrmOptions options)
```


Copies GridJsOptions.Ssrm into Config.Ssrm field by field. Public static: test seam and external assembly (mirror of ApplyJsonCacheOptions; Config.Ssrm is never replaced, so callers holding the static instance keep working).

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| options | [SsrmOptions](../../com.aspose.gridjs/ssrmoptions) | The SSRM options to copy from. |

### checkInCacheForCollaborative(String uid) {#checkInCacheForCollaborative-java.lang.String-}
```
public boolean checkInCacheForCollaborative(String uid)
```


Checks whether the workbook instance is in the in-memory cache. Applies to collaborative mode only.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| uid | java.lang.String | The unique id for the file cache. |

**Returns:**
boolean - `true` if the workbook is in the in-memory cache; otherwise, `false`.
### clearAllJsonCache() {#clearAllJsonCache--}
```
public void clearAllJsonCache()
```


Clears all JSON cache entries (memory and disk).

### clearJsonCacheForUid(String uid) {#clearJsonCacheForUid-java.lang.String-}
```
public void clearJsonCacheForUid(String uid)
```


Clears all JSON cache entries belonging to the specified unique id. Call this after modifying the source file out of band so the next request regenerates the JSON.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| uid | java.lang.String | The unique id for the file cache. |

### copyImage(String p, String uid) {#copyImage-java.lang.String-java.lang.String-}
```
public String copyImage(String p, String uid)
```


Applies the copy image operation.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| p | java.lang.String | The JSON string parameter |
| uid | java.lang.String | The unique id for the file cache. |

**Returns:**
java.lang.String - The JSON string result
### destroy() {#destroy--}
```
public void destroy()
```


this method is for java only ,it implement the destroy method in DisposableBean ,which will be called automatically by Spring when finish request, actually it will call Dispose method

### detailFileJsonWithUid(String filePath, String uid) {#detailFileJsonWithUid-java.lang.String-java.lang.String-}
```
public StringBuilder detailFileJsonWithUid(String filePath, String uid)
```


Gets JSON string for the file by the specified unique id. .

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| filePath | java.lang.String | The full file path |
| uid | java.lang.String | The unique id for the file cache. |

**Returns:**
java.lang.StringBuilder
### detailStreamJson(OutputStream stream, String filePath) {#detailStreamJson-java.io.OutputStream-java.lang.String-}
```
public void detailStreamJson(OutputStream stream, String filePath)
```


Write the JSON string for the file to the stream .

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| stream | java.io.OutputStream | The stream that will be written |
| filePath | java.lang.String | The full file path |

### detailStreamJsonWithUid(OutputStream stream, String filePath, String uid) {#detailStreamJsonWithUid-java.io.OutputStream-java.lang.String-java.lang.String-}
```
public void detailStreamJsonWithUid(OutputStream stream, String filePath, String uid)
```


Write the JSON string for the file to the stream by the specified unique id.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| stream | java.io.OutputStream | The stream that will be written |
| filePath | java.lang.String | The full file path |
| uid | java.lang.String | The unique id for the file cache. |

### dispose() {#dispose--}
```
public void dispose()
```


Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources.

### download(String p, String uid, String filename) {#download-java.lang.String-java.lang.String-java.lang.String-}
```
public String download(String p, String uid, String filename)
```


Applies the download file operation

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| p | java.lang.String | The JSON parameter |
| uid | java.lang.String | The unique id for the file cache. |
| filename | java.lang.String | The file name |

**Returns:**
java.lang.String - The file URL
### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getFile(String fileid) {#getFile-java.lang.String-}
```
public InputStream getFile(String fileid)
```


Get file stream

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| fileid | java.lang.String | the file id |

**Returns:**
java.io.InputStream - The stream of the file
### getSSRMWorkbookAuthorizer() {#getSSRMWorkbookAuthorizer--}
```
public ISsrmWorkbookAuthorizer getSSRMWorkbookAuthorizer()
```


Gets or sets the SSRM workbook authorizer for access control.

**Returns:**
[ISsrmWorkbookAuthorizer](../../com.aspose.gridjs/issrmworkbookauthorizer)
### getSettings() {#getSettings--}
```
public GridWorkbookSettings getSettings()
```


Represents the workbook settings.

**Returns:**
[GridWorkbookSettings](../../com.aspose.gridjs/gridworkbooksettings)
### getUserProvider() {#getUserProvider--}
```
public CoWorkUserProvider getUserProvider()
```


Gets or sets the user provider for multi-user collaboration.

**Returns:**
[CoWorkUserProvider](../../com.aspose.gridjs/coworkuserprovider)
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### image(String uid, String picid) {#image-java.lang.String-java.lang.String-}
```
public InputStream image(String uid, String picid)
```


Get Stream of image.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| uid | java.lang.String | The unique id for the file cache. |
| picid | java.lang.String | The image id. |

**Returns:**
java.io.InputStream - The image stream
### imageUrl(String baseURL, String picid, String uid) {#imageUrl-java.lang.String-java.lang.String-java.lang.String-}
```
public String imageUrl(String baseURL, String picid, String uid)
```


Gets the image URL.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| baseURL | java.lang.String | The base action URL. |
| picid | java.lang.String | The image id. |
| uid | java.lang.String | The unique id for the file cache. |

**Returns:**
java.lang.String - The image URL
### lazyLoadingJson(String sheetName, String uid) {#lazyLoadingJson-java.lang.String-java.lang.String-}
```
public StringBuilder lazyLoadingJson(String sheetName, String uid)
```


Gets the JSON string of the specified sheet in the file from the cache using the specified unique id.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| sheetName | java.lang.String | the sheet name. |
| uid | java.lang.String | The unique id for the file cache. |

**Returns:**
java.lang.StringBuilder
### lazyLoadingStreamJson(OutputStream stream, String sheetName, String uid) {#lazyLoadingStreamJson-java.io.OutputStream-java.lang.String-java.lang.String-}
```
public void lazyLoadingStreamJson(OutputStream stream, String sheetName, String uid)
```


Writes the JSON string of the specified sheet in the file from the cache using the specified unique id to the stream..

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| stream | java.io.OutputStream | The stream that will be written |
| sheetName | java.lang.String | The sheet name. |
| uid | java.lang.String | The unique id for the file cache. |

### load(String uid, String filename) {#load-java.lang.String-java.lang.String-}
```
public String load(String uid, String filename)
```


Gets the JSON string of the file from the cache using the specified unique id,set the output filename in the JSON.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| uid | java.lang.String | The unique id for the file cache. |
| filename | java.lang.String | Specifies the file name in the JSON. If set to null,the default filename is: book1. |

**Returns:**
java.lang.String - The JSON string
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### ole(String uid, String sheetname, int oleid, String label) {#ole-java.lang.String-java.lang.String-int-java.lang.String-}
```
public byte[] ole(String uid, String sheetname, int oleid, String label)
```


Gets the byte array data of the embedded ole object .

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| uid | java.lang.String | The unique id for the file cache. |
| sheetname | java.lang.String | The worksheet name. |
| oleid | int | The id for the embedded ole object. |
| label | java.lang.String | The display label of the embedded ole object. |

**Returns:**
byte[] - The byte array data of the embedded ole object .
### purgeExpiredJsonCache() {#purgeExpiredJsonCache--}
```
public int purgeExpiredJsonCache()
```


Purges JSON cache files on disk that exceeded the disk TTL, together with orphan metadata and leftover temp files. The library enforces the TTL lazily on read only, so files of workbooks that are never reopened would otherwise stay until the disk size limit evicts them; call this periodically (e.g. at startup or on a timer in the host application). Supported by the default cache implementation only.

**Returns:**
int - The number of deleted files.
### setSSRMWorkbookAuthorizer(ISsrmWorkbookAuthorizer value) {#setSSRMWorkbookAuthorizer-com.aspose.gridjs.ISsrmWorkbookAuthorizer-}
```
public void setSSRMWorkbookAuthorizer(ISsrmWorkbookAuthorizer value)
```


Gets or sets the SSRM workbook authorizer for access control.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [ISsrmWorkbookAuthorizer](../../com.aspose.gridjs/issrmworkbookauthorizer) |  |

### setSettings(GridWorkbookSettings value) {#setSettings-com.aspose.gridjs.GridWorkbookSettings-}
```
public void setSettings(GridWorkbookSettings value)
```


Represents the workbook settings.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [GridWorkbookSettings](../../com.aspose.gridjs/gridworkbooksettings) |  |

### setSkipPermissionCheck(boolean v) {#setSkipPermissionCheck-boolean-}
```
public void setSkipPermissionCheck(boolean v)
```


Sets whether permission checks are skipped. Used when synchronizing history.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| v | boolean | `true` to skip permission checks; otherwise, `false`. |

### setUserProvider(CoWorkUserProvider value) {#setUserProvider-com.aspose.gridjs.CoWorkUserProvider-}
```
public void setUserProvider(CoWorkUserProvider value)
```


Gets or sets the user provider for multi-user collaboration.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [CoWorkUserProvider](../../com.aspose.gridjs/coworkuserprovider) |  |

### ssrmApplyOperationsAsync(String uid, String sheetId, String opsJson) {#ssrmApplyOperationsAsync-java.lang.String-java.lang.String-java.lang.String-}
```
public Future ssrmApplyOperationsAsync(String uid, String sheetId, String opsJson)
```


Applies a server-side row model operation batch.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| uid | java.lang.String | The workbook uid. |
| sheetId | java.lang.String | The sheet id. |
| opsJson | java.lang.String | The JSON string containing the operations to apply. |

**Returns:**
java.util.concurrent.Future - A task that represents the asynchronous apply operation and yields the resulting status.
### ssrmBlockAsync(String uid, String sheetId, String generationId, int blockIdx) {#ssrmBlockAsync-java.lang.String-java.lang.String-java.lang.String-int-}
```
public Future ssrmBlockAsync(String uid, String sheetId, String generationId, int blockIdx)
```


Reads one compressed server-side row model block.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| uid | java.lang.String | The workbook uid. |
| sheetId | java.lang.String | The sheet id. |
| generationId | java.lang.String | The id of the generation to read from. |
| blockIdx | int | The zero-based index of the block to read. |

**Returns:**
java.util.concurrent.Future - A task that represents the asynchronous read operation and yields the requested block result.
### ssrmGenerationStatus(String uid, String sheetId) {#ssrmGenerationStatus-java.lang.String-java.lang.String-}
```
public String ssrmGenerationStatus(String uid, String sheetId)
```


Gets generation diagnostics for a server-side row model sheet.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| uid | java.lang.String | The workbook uid. |
| sheetId | java.lang.String | The sheet id. |

**Returns:**
java.lang.String - A diagnostic JSON document describing the SSRM state of the sheet.
### ssrmInitAsync(String uid, String sheetId, String locale) {#ssrmInitAsync-java.lang.String-java.lang.String-java.lang.String-}
```
public Future ssrmInitAsync(String uid, String sheetId, String locale)
```


Initializes a server-side row model sheet.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| uid | java.lang.String | The workbook uid. |
| sheetId | java.lang.String | The sheet id. |
| locale | java.lang.String | The locale used by the initialization. |

**Returns:**
java.util.concurrent.Future - A task that represents the asynchronous initialization operation.
### ssrmSearchAsync(String uid, String sheetId, String generationId, String query, String lookin, String within, String searchBy, boolean isCaseSense, boolean matchWhole, int maxResults) {#ssrmSearchAsync-java.lang.String-java.lang.String-java.lang.String-java.lang.String-java.lang.String-java.lang.String-java.lang.String-boolean-boolean-int-}
```
public Future ssrmSearchAsync(String uid, String sheetId, String generationId, String query, String lookin, String within, String searchBy, boolean isCaseSense, boolean matchWhole, int maxResults)
```


Searches the current server-side row model generation for an Excel-style query.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| uid | java.lang.String | The workbook uid. |
| sheetId | java.lang.String | The sheet id. |
| generationId | java.lang.String | The id of the generation to search. |
| query | java.lang.String | The search text. |
| lookin | java.lang.String | Where to search, for example values or formulas. |
| within | java.lang.String | The scope of the search, for example sheet or workbook. |
| searchBy | java.lang.String | The search order, for example rows or columns. |
| isCaseSense | boolean | Whether the search is case-sensitive. |
| matchWhole | boolean | Whether only whole-cell matches are returned. |
| maxResults | int | The maximum number of matches to return. |

**Returns:**
java.util.concurrent.Future - A task that represents the asynchronous search operation and yields the search result.
### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### translateSheetAsync(String uid, String sheetName, ITextTranslator translator, String targetLanguage) {#translateSheetAsync-java.lang.String-java.lang.String-com.aspose.gridjs.ITextTranslator-java.lang.String-}
```
public String translateSheetAsync(String uid, String sheetName, ITextTranslator translator, String targetLanguage)
```


Translate all the string value to the target language in the worksheet

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| uid | java.lang.String | The unique id for the file cache. |
| sheetName | java.lang.String | The sheet name |
| translator | [ITextTranslator](../../com.aspose.gridjs/itexttranslator) | The translator which implement translate function |
| targetLanguage | java.lang.String | The target language |

**Returns:**
java.lang.String - The translated sheet content.
### updateCell(String p, String uid) {#updateCell-java.lang.String-java.lang.String-}
```
public String updateCell(String p, String uid)
```


Applies the update operation.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| p | java.lang.String | The JSON format string of update operation. |
| uid | java.lang.String | The unique id for the file cache. |

**Returns:**
java.lang.String
### wait() {#wait--}
```
public final void wait()
```




### wait(long arg0) {#wait-long-}
```
public final native void wait(long arg0)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

