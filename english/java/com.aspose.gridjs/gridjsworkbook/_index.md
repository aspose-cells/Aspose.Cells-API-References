---
title: GridJsWorkbook
second_title: Aspose.Cells for Java API Reference
description: Represents the main entry class for GridJs
type: docs
url: /java/com.aspose.gridjs/gridjsworkbook/
---

**Inheritance:**
java.lang.Object
```
public class GridJsWorkbook
```

Represents the main entry class for GridJs
## Constructors

| Constructor | Description |
| --- | --- |
| [GridJsWorkbook()](#GridJsWorkbook--) | Creates a new instance of GridJsWorkbook. |
## Fields

| Field | Description |
| --- | --- |
| [CacheImp](#CacheImp) | Custom implemention for cache storage,If you want to store cache in stream way ,you need to set and implement it. |
| [CalculateEngine](#CalculateEngine) | Custom implemention for calculation engine ,If you want to do custom calculation, you need to set and implement it. |
| [PICTURE_TYPE](#PICTURE-TYPE) | const value for the type of the image |
| [UpdateMonitor](#UpdateMonitor) | Gets/Sets the update monitor to track update operation |
## Methods

| Method | Description |
| --- | --- |
| [burnRedactionFile(String excelFilePath, String uid)](#burnRedactionFile-java.lang.String-java.lang.String-) | Burns (applies) all redaction operations in the workbook by removing redaction shapes and their target shapes or clearing target cell range contents. |
| [checkInCacheForCollaborative(String uid)](#checkInCacheForCollaborative-java.lang.String-) | Checks whether the workbook instance is in the in-memory cache. |
| [clearAllJsonCache()](#clearAllJsonCache--) | \\u5a13\\u5474\\u6ace\\u93b5\\u20ac\\u93c8? |
| [clearJsonCacheForUid(String uid)](#clearJsonCacheForUid-java.lang.String-) | \\u93cd\\u89c4\\u5d41 uid \\u5a13\\u5474\\u6ace JSON \\u7f02\\u64b3\\u74e8\\u951b\\u5822\\u6564\\u6d5c? |
| [copyImageOrShape(String uid, String p)](#copyImageOrShape-java.lang.String-java.lang.String-) | Copys image or shape. |
| [decodeUidFromCacheKey(String key)](#decodeUidFromCacheKey-java.lang.String-) | Decodes a cache key produced by [encodeUidForCacheKey(String)](../../com.aspose.gridjs/gridjsworkbook\#encodeUidForCacheKey-String-) back to the original workbook uid. |
| [dispose()](#dispose--) | Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources. |
| [encodeUidForCacheKey(String uid)](#encodeUidForCacheKey-java.lang.String-) | Encodes a workbook uid into a URL and file-system safe cache key. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [errorJson(String msg)](#errorJson-java.lang.String-) | Gets the error message string in JSON format. |
| [exportToJson()](#exportToJson--) | Gets JSON string from memory data, the default filename in the JSON is: book1. |
| [exportToJson(String filename)](#exportToJson-java.lang.String-) | Gets JSON string from memory data,set the output filename in the JSON. |
| [exportToJsonStringBuilder(String filename)](#exportToJsonStringBuilder-java.lang.String-) | Gets JSON string from memory data, sets the output filename in the JSON. |
| [exportToJsonStringBuilder(String filename, String uid)](#exportToJsonStringBuilder-java.lang.String-java.lang.String-) | Gets JSON string from memory data, sets the output filename in the JSON. |
| [getCacheDirectory()](#getCacheDirectory--) | Gets the cache directory for storing spreadsheet file. |
| [getClass()](#getClass--) |  |
| [getGridLoadFormat(String extension)](#getGridLoadFormat-java.lang.String-) | Gets the load format by file extension |
| [getImageStream(String uid, String picid, String cachedir)](#getImageStream-java.lang.String-java.lang.String-java.lang.String-) | Get Stream of image. |
| [getImageUrl(String uid, String picid, String delimiter)](#getImageUrl-java.lang.String-java.lang.String-java.lang.String-) | Gets the image URL. |
| [getJsonByUid(String uid, String filename)](#getJsonByUid-java.lang.String-java.lang.String-) | Gets the JSON string of the file from the cache using the specified unique id,set the output filename in the JSON. |
| [getOle(String uid, String sheetname, int oleid, String label)](#getOle-java.lang.String-java.lang.String-int-java.lang.String-) | Gets the byte array data of the embedded ole object . |
| [getSettings()](#getSettings--) | Represents the workbook settings. |
| [getSheetJsonWithCache(String uid, String sheetName, String fileName)](#getSheetJsonWithCache-java.lang.String-java.lang.String-java.lang.String-) | \\u947e\\u5cf0\\u5f47\\u93b8\\u56e7\\u757e sheet \\u9428? |
| [getUidForFile(String fileName)](#getUidForFile-java.lang.String-) | Generates a new unique id for the file cache using the given file name. |
| [getWorkbookJsonWithCache(String uid, String fileName)](#getWorkbookJsonWithCache-java.lang.String-java.lang.String-) | \\u947e\\u5cf0\\u5f47\\u93c1\\u7fe0\\u91dc\\u5bb8\\u30e4\\u7d94\\u7ee8\\u8de8\\u6b91 JSON\\u951b\\u581d\\u752b\\u7f02\\u64b3\\u74e8\\u951b? |
| [hashCode()](#hashCode--) |  |
| [importExcelFile(InputStream filestream, int format)](#importExcelFile-java.io.InputStream-int-) | Imports the excel file from file stream with load format. |
| [importExcelFile(InputStream filestream, int format, String password)](#importExcelFile-java.io.InputStream-int-java.lang.String-) | Imports the excel file from file stream with load format and open password. |
| [importExcelFile(String fileName)](#importExcelFile-java.lang.String-) | Imports the excel file from the file path. |
| [importExcelFile(String uid, InputStream filestream, int format)](#importExcelFile-java.lang.String-java.io.InputStream-int-) | Imports the excel file from file stream. |
| [importExcelFile(String uid, InputStream filestream, int format, String password)](#importExcelFile-java.lang.String-java.io.InputStream-int-java.lang.String-) | Imports the excel file from file stream with load format and open password. |
| [importExcelFile(String uid, String fileName)](#importExcelFile-java.lang.String-java.lang.String-) | Imports the excel file from the file path. |
| [importExcelFile(String uid, String fileName, String password)](#importExcelFile-java.lang.String-java.lang.String-java.lang.String-) | Imports the excel file from file path and open password. |
| [importExcelFileFromJson(String json)](#importExcelFileFromJson-java.lang.String-) | Imports the excel file from JSON format string. |
| [insertImage(String uid, String p, InputStream s, String imageUrl)](#insertImage-java.lang.String-java.lang.String-java.io.InputStream-java.lang.String-) | Inserts image in the worksheet from file stream or the URL,(either the file stream or the URL shall be provided) or Inserts shape ,when the p.type is one of AutoShapeType |
| [jsonToStream(OutputStream stream, String filename)](#jsonToStream-java.io.OutputStream-java.lang.String-) | Retrieves the JSON string from memory data, sets the output filename in the JSON, and writes it to the stream. |
| [jsonToStream(OutputStream stream, String filename, String uid)](#jsonToStream-java.io.OutputStream-java.lang.String-java.lang.String-) | Generate JSON from the in-memory Workbook and write it to the specified stream. |
| [jsonToStreamByUid(OutputStream stream, String uid, String filename)](#jsonToStreamByUid-java.io.OutputStream-java.lang.String-java.lang.String-) | Retrieve the JSON string of the file from the cache using the specified unique id,set the output filename in the JSON,and write it to the stream. |
| [lazyLoadingJson(String uid, String sheetName)](#lazyLoadingJson-java.lang.String-java.lang.String-) | Gets the JSON string of the specified sheet in the file from the cache using the specified unique id. |
| [lazyLoadingStream(OutputStream stream, String uid, String sheetName)](#lazyLoadingStream-java.io.OutputStream-java.lang.String-java.lang.String-) | Retrieve the JSON string of the specified sheet in the file from the cache using the specified unique id, and write it to the stream. |
| [mergeExcelFileFromJson(String uid, String json)](#mergeExcelFileFromJson-java.lang.String-java.lang.String-) | Applies a batch update to the memory data. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [purgeExpiredJsonCache()](#purgeExpiredJsonCache--) | \\u6d93\\u8bf2\\u59e9\\u5a13\\u546e\\u58c2\\u5bb8\\u8336\\u79f4\\u6769\\u56e9\\ue5c6\\u9429? |
| [redactFile(String excelFilePath, String uid, String[] arrayOfRedactionOpr)](#redactFile-java.lang.String-java.lang.String-java.lang.String---) | Performs redaction on an Excel file based on an array of JSON operations. |
| [saveToCacheWithFileName(String uid, String filename, String password)](#saveToCacheWithFileName-java.lang.String-java.lang.String-java.lang.String-) | Saves the memory data to the cache file with the specified filename and also set the open password, the save format is baseed on the file extension of the filename . |
| [saveToExcelFile(OutputStream stream)](#saveToExcelFile-java.io.OutputStream-) | Saves the memory data to the sream, baseed on the origin file format. |
| [saveToExcelFile(String path)](#saveToExcelFile-java.lang.String-) | Saves the memory data to the file path,if the file has extension ,save format is baseed on the file extension . |
| [saveToHtml(OutputStream stream)](#saveToHtml-java.io.OutputStream-) | Saves the memory data to the sream,the save format is html |
| [saveToHtml(String path)](#saveToHtml-java.lang.String-) | Saves the memory data to the file path,the save format is html. |
| [saveToPdf(OutputStream stream)](#saveToPdf-java.io.OutputStream-) | Saves the memory data to the sream,the save format is pdf. |
| [saveToPdf(String path)](#saveToPdf-java.lang.String-) | Saves the memory data to the file path,the save format is pdf. |
| [saveToXlsx(OutputStream stream)](#saveToXlsx-java.io.OutputStream-) | Saves the memory data to the sream,the save format is xlsx. |
| [saveToXlsx(String path)](#saveToXlsx-java.lang.String-) | Saves the memory data to the file path,the save format is xlsx. |
| [setCacheDirectory(String value)](#setCacheDirectory-java.lang.String-) | Sets the cache directory for storing spreadsheet file. |
| [setImageUrlBase(String baseImageURL)](#setImageUrlBase-java.lang.String-) | Set the base image get action URL from controller . |
| [setInterruptMonitorForLoad(GridInterruptMonitor monitor, int calculateTimeoutMilliseconds)](#setInterruptMonitorForLoad-com.aspose.gridjs.GridInterruptMonitor-int-) | Sets InterruptMonitor for load operation. |
| [setInterruptMonitorForSave(GridInterruptMonitor monitor)](#setInterruptMonitorForSave-com.aspose.gridjs.GridInterruptMonitor-) | Sets InterruptMonitor for save operation. |
| [setSettings(GridWorkbookSettings value)](#setSettings-com.aspose.gridjs.GridWorkbookSettings-) | Represents the workbook settings. |
| [setTransParentView(String excelFilePath, String uid, boolean isTransparent)](#setTransParentView-java.lang.String-java.lang.String-boolean-) | Sets the transparency of redaction shapes in the workbook. |
| [toString()](#toString--) |  |
| [translateSheetAsync(String uid, String sheetName, ITextTranslator translator, String targetLanguage)](#translateSheetAsync-java.lang.String-java.lang.String-com.aspose.gridjs.ITextTranslator-java.lang.String-) | Translate all the string value to the target language in the worksheet |
| [updateCell(String p, String uid)](#updateCell-java.lang.String-java.lang.String-) | Applies the update operation. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### GridJsWorkbook() {#GridJsWorkbook--}
```
public GridJsWorkbook()
```


Creates a new instance of GridJsWorkbook.

### CacheImp {#CacheImp}
```
public static GridCacheForStream CacheImp
```


Custom implemention for cache storage,If you want to store cache in stream way ,you need to set and implement it.

### CalculateEngine {#CalculateEngine}
```
public static GridAbstractCalculationEngine CalculateEngine
```


Custom implemention for calculation engine ,If you want to do custom calculation, you need to set and implement it.

### PICTURE_TYPE {#PICTURE-TYPE}
```
public static final String PICTURE_TYPE
```


const value for the type of the image

### UpdateMonitor {#UpdateMonitor}
```
public static GridUpdateMonitor UpdateMonitor
```


Gets/Sets the update monitor to track update operation

### burnRedactionFile(String excelFilePath, String uid) {#burnRedactionFile-java.lang.String-java.lang.String-}
```
public void burnRedactionFile(String excelFilePath, String uid)
```


Burns (applies) all redaction operations in the workbook by removing redaction shapes and their target shapes or clearing target cell range contents.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| excelFilePath | java.lang.String | The file path of the Excel file. |
| uid | java.lang.String | The unique identifier for the workbook. If null or empty, a new uid will be generated based on the file path. |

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


\\u5a13\\u5474\\u6ace\\u93b5\\u20ac\\u93c8?JSON \\u7f02\\u64b3\\u74e8

### clearJsonCacheForUid(String uid) {#clearJsonCacheForUid-java.lang.String-}
```
public void clearJsonCacheForUid(String uid)
```


\\u93cd\\u89c4\\u5d41 uid \\u5a13\\u5474\\u6ace JSON \\u7f02\\u64b3\\u74e8\\u951b\\u5822\\u6564\\u6d5c?UpdateCell \\u7edb\\u590a\\u5f67\\u93c8?uid \\u9428\\u52eb\\u6e80\\u93c5\\ue224\\u7d1a

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| uid | java.lang.String | \\u93c2\\u56e6\\u6b22\\u9428\\u52eb\\u656e\\u6d93\\u20ac\\u93cd\\u56ea\\u7611 |

### copyImageOrShape(String uid, String p) {#copyImageOrShape-java.lang.String-java.lang.String-}
```
public String copyImageOrShape(String uid, String p)
```


Copys image or shape.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| uid | java.lang.String | The unique id for the file cache. |
| p | java.lang.String | The JSON string for the operation which specify the cell location ,it contains the worksheet name,upper left row,upper left column for the image or shape\\u951b\\u5b94tc \{name:'sheet1',ri:1,ci:1,srcid:2,srcname:'sheet2',isshape:true\} |

**Returns:**
java.lang.String - The JSON string of the new copied image
### decodeUidFromCacheKey(String key) {#decodeUidFromCacheKey-java.lang.String-}
```
public static String decodeUidFromCacheKey(String key)
```


Decodes a cache key produced by [encodeUidForCacheKey(String)](../../com.aspose.gridjs/gridjsworkbook\#encodeUidForCacheKey-String-) back to the original workbook uid.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| key | java.lang.String | The encoded cache key. |

**Returns:**
java.lang.String - The original workbook uid.
### dispose() {#dispose--}
```
public void dispose()
```


Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources.

### encodeUidForCacheKey(String uid) {#encodeUidForCacheKey-java.lang.String-}
```
public static String encodeUidForCacheKey(String uid)
```


Encodes a workbook uid into a URL and file-system safe cache key. The encoding is injective and reversible, use [decodeUidFromCacheKey(String)](../../com.aspose.gridjs/gridjsworkbook\#decodeUidFromCacheKey-String-) to restore the original uid.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| uid | java.lang.String | The workbook unique id. |

**Returns:**
java.lang.String - The encoded cache key.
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
### errorJson(String msg) {#errorJson-java.lang.String-}
```
public String errorJson(String msg)
```


Gets the error message string in JSON format.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| msg | java.lang.String | The error message. |

**Returns:**
java.lang.String - The JSON string.
### exportToJson() {#exportToJson--}
```
public String exportToJson()
```


Gets JSON string from memory data, the default filename in the JSON is: book1.

**Returns:**
java.lang.String - The JSON string.
### exportToJson(String filename) {#exportToJson-java.lang.String-}
```
public String exportToJson(String filename)
```


Gets JSON string from memory data,set the output filename in the JSON.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| filename | java.lang.String | Specifies the file name in the JSON. If set to null,the default filename is: book1.. |

**Returns:**
java.lang.String - The JSON string.
### exportToJsonStringBuilder(String filename) {#exportToJsonStringBuilder-java.lang.String-}
```
public StringBuilder exportToJsonStringBuilder(String filename)
```


Gets JSON string from memory data, sets the output filename in the JSON.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| filename | java.lang.String | Specifies the file name in the JSON. If set to null, the default filename is book1. |

**Returns:**
java.lang.StringBuilder - The JSON StringBuilder.
### exportToJsonStringBuilder(String filename, String uid) {#exportToJsonStringBuilder-java.lang.String-java.lang.String-}
```
public StringBuilder exportToJsonStringBuilder(String filename, String uid)
```


Gets JSON string from memory data, sets the output filename in the JSON. If a unique id is provided and caching is enabled, the JSON cache is checked and updated.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| filename | java.lang.String | Specifies the file name in the JSON. If set to null, the default filename is book1. |
| uid | java.lang.String | Optional unique id for JSON cache. If provided and cache is enabled, will check/Update cache. |

**Returns:**
java.lang.StringBuilder - The JSON StringBuilder.
### getCacheDirectory() {#getCacheDirectory--}
```
public String getCacheDirectory()
```


Gets the cache directory for storing spreadsheet file. if this is not set ,we will use the static propertie from [Config.getFileCacheDirectory()](../../com.aspose.gridjs/config\#getFileCacheDirectory--) or [CacheImp](../../com.aspose.gridjs/gridjsworkbook\#CacheImp) .

**Returns:**
java.lang.String
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getGridLoadFormat(String extension) {#getGridLoadFormat-java.lang.String-}
```
public static int getGridLoadFormat(String extension)
```


Gets the load format by file extension

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| extension | java.lang.String | The file extention ,usually start with '.' . |

**Returns:**
int - [GridLoadFormat](../../com.aspose.gridjs/gridloadformat). The load format that corresponds to the given file extension; [GridLoadFormat.UNKNOWN](../../com.aspose.gridjs/gridloadformat\#UNKNOWN) if the extension is not recognized.
### getImageStream(String uid, String picid, String cachedir) {#getImageStream-java.lang.String-java.lang.String-java.lang.String-}
```
public static InputStream getImageStream(String uid, String picid, String cachedir)
```


Get Stream of image.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| uid | java.lang.String | The unique id for the file cache. |
| picid | java.lang.String | The image id. |
| cachedir | java.lang.String | The cache directory. |

**Returns:**
java.io.InputStream - The image stream
### getImageUrl(String uid, String picid, String delimiter) {#getImageUrl-java.lang.String-java.lang.String-java.lang.String-}
```
public static String getImageUrl(String uid, String picid, String delimiter)
```


Gets the image URL.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| uid | java.lang.String | The unique id for the file cache. |
| picid | java.lang.String | The image id. |
| delimiter | java.lang.String | The string delimiter. |

**Returns:**
java.lang.String - The URL of the image.
### getJsonByUid(String uid, String filename) {#getJsonByUid-java.lang.String-java.lang.String-}
```
public StringBuilder getJsonByUid(String uid, String filename)
```


Gets the JSON string of the file from the cache using the specified unique id,set the output filename in the JSON.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| uid | java.lang.String | The unique id for the file cache. |
| filename | java.lang.String | Specifies the file name in the JSON. If set to null,the default filename is: book1. |

**Returns:**
java.lang.StringBuilder - The JSON string StringBuilder
### getOle(String uid, String sheetname, int oleid, String label) {#getOle-java.lang.String-java.lang.String-int-java.lang.String-}
```
public byte[] getOle(String uid, String sheetname, int oleid, String label)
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
### getSettings() {#getSettings--}
```
public GridWorkbookSettings getSettings()
```


Represents the workbook settings.

**Returns:**
[GridWorkbookSettings](../../com.aspose.gridjs/gridworkbooksettings)
### getSheetJsonWithCache(String uid, String sheetName, String fileName) {#getSheetJsonWithCache-java.lang.String-java.lang.String-java.lang.String-}
```
public String getSheetJsonWithCache(String uid, String sheetName, String fileName)
```


\\u947e\\u5cf0\\u5f47\\u93b8\\u56e7\\u757e sheet \\u9428?JSON\\u951b\\u581d\\u752b\\u7f02\\u64b3\\u74e8\\u951b?\*

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| uid | java.lang.String | \\u93c2\\u56e6\\u6b22\\u9428\\u52eb\\u656e\\u6d93\\u20ac\\u93cd\\u56ea\\u7611 |
| sheetName | java.lang.String | \\u5bb8\\u30e4\\u7d94\\u741b\\u3125\\u6095\\u7ec9?\* @param fileName \\u9358\\u71b7\\ue750\\u93c2\\u56e6\\u6b22\\u935a?\* @return JSON \\u701b\\u6943\\ue0c1\\u6d93? |
| fileName | java.lang.String |  |

**Returns:**
java.lang.String
### getUidForFile(String fileName) {#getUidForFile-java.lang.String-}
```
public static String getUidForFile(String fileName)
```


Generates a new unique id for the file cache using the given file name.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| fileName | java.lang.String | The file name. |

**Returns:**
java.lang.String - The generated unique id for the file cache.
### getWorkbookJsonWithCache(String uid, String fileName) {#getWorkbookJsonWithCache-java.lang.String-java.lang.String-}
```
public String getWorkbookJsonWithCache(String uid, String fileName)
```


\\u947e\\u5cf0\\u5f47\\u93c1\\u7fe0\\u91dc\\u5bb8\\u30e4\\u7d94\\u7ee8\\u8de8\\u6b91 JSON\\u951b\\u581d\\u752b\\u7f02\\u64b3\\u74e8\\u951b?\*

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| uid | java.lang.String | \\u93c2\\u56e6\\u6b22\\u9428\\u52eb\\u656e\\u6d93\\u20ac\\u93cd\\u56ea\\u7611 |
| fileName | java.lang.String | \\u9358\\u71b7\\ue750\\u93c2\\u56e6\\u6b22\\u935a?\* @return JSON \\u701b\\u6943\\ue0c1\\u6d93? |

**Returns:**
java.lang.String
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### importExcelFile(InputStream filestream, int format) {#importExcelFile-java.io.InputStream-int-}
```
public void importExcelFile(InputStream filestream, int format)
```


Imports the excel file from file stream with load format.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| filestream | java.io.InputStream | The stream of the excel file . |
| format | int | [GridLoadFormat](../../com.aspose.gridjs/gridloadformat). The LoadFormat of the excel file. |

### importExcelFile(InputStream filestream, int format, String password) {#importExcelFile-java.io.InputStream-int-java.lang.String-}
```
public void importExcelFile(InputStream filestream, int format, String password)
```


Imports the excel file from file stream with load format and open password.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| filestream | java.io.InputStream | The stream of the excel file . |
| format | int | [GridLoadFormat](../../com.aspose.gridjs/gridloadformat). The LoadFormat of the excel file. |
| password | java.lang.String | The open password of the excel file.The value can be null If no passowrd is set. |

### importExcelFile(String fileName) {#importExcelFile-java.lang.String-}
```
public void importExcelFile(String fileName)
```


Imports the excel file from the file path.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| fileName | java.lang.String | The full path of the file. |

### importExcelFile(String uid, InputStream filestream, int format) {#importExcelFile-java.lang.String-java.io.InputStream-int-}
```
public void importExcelFile(String uid, InputStream filestream, int format)
```


Imports the excel file from file stream.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| uid | java.lang.String | The unique id for the file cache, if set to null,it will be generated automatically. |
| filestream | java.io.InputStream | The stream of the excel file . |
| format | int | [GridLoadFormat](../../com.aspose.gridjs/gridloadformat). The LoadFormat of the excel file. |

### importExcelFile(String uid, InputStream filestream, int format, String password) {#importExcelFile-java.lang.String-java.io.InputStream-int-java.lang.String-}
```
public void importExcelFile(String uid, InputStream filestream, int format, String password)
```


Imports the excel file from file stream with load format and open password.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| uid | java.lang.String | The unique id for the file cache, if set to null,it will be generated automatically. |
| filestream | java.io.InputStream | The stream of the excel file . |
| format | int | [GridLoadFormat](../../com.aspose.gridjs/gridloadformat). The LoadFormat of the excel file. |
| password | java.lang.String | The open password of the excel file.The value can be null If no passowrd is set |

### importExcelFile(String uid, String fileName) {#importExcelFile-java.lang.String-java.lang.String-}
```
public void importExcelFile(String uid, String fileName)
```


Imports the excel file from the file path.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| uid | java.lang.String | The unique id for the file cache, if set to null,it will be generated automatically. |
| fileName | java.lang.String | The full path of the file. |

### importExcelFile(String uid, String fileName, String password) {#importExcelFile-java.lang.String-java.lang.String-java.lang.String-}
```
public void importExcelFile(String uid, String fileName, String password)
```


Imports the excel file from file path and open password.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| uid | java.lang.String | The unique id for the file cache, if set to null,it will be generated automatically. |
| fileName | java.lang.String | The full path of the file. |
| password | java.lang.String | The open password of the excel file.The value can be null If no passowrd is set. |

### importExcelFileFromJson(String json) {#importExcelFileFromJson-java.lang.String-}
```
public void importExcelFileFromJson(String json)
```


Imports the excel file from JSON format string.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| json | java.lang.String | The JSON format string. |

### insertImage(String uid, String p, InputStream s, String imageUrl) {#insertImage-java.lang.String-java.lang.String-java.io.InputStream-java.lang.String-}
```
public String insertImage(String uid, String p, InputStream s, String imageUrl)
```


Inserts image in the worksheet from file stream or the URL,(either the file stream or the URL shall be provided) or Inserts shape ,when the p.type is one of AutoShapeType

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| uid | java.lang.String | The unique id for the file cache |
| p | java.lang.String | The JSON format string for the operation which specify the cell location ,the worksheet name,upper left row,upper left column for the image\\u951b\\u5b94tc \{name:'sheet1',ri:1,ci:1\} |
| s | java.io.InputStream | The file stream of the image file |
| imageUrl | java.lang.String | The URL of the image file |

**Returns:**
java.lang.String - The JSON format string of the inserted image
### jsonToStream(OutputStream stream, String filename) {#jsonToStream-java.io.OutputStream-java.lang.String-}
```
public void jsonToStream(OutputStream stream, String filename)
```


Retrieves the JSON string from memory data, sets the output filename in the JSON, and writes it to the stream.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| stream | java.io.OutputStream | The stream that will be written. |
| filename | java.lang.String | Specifies the file name in the JSON. If set to null, the default filename is book1. |

### jsonToStream(OutputStream stream, String filename, String uid) {#jsonToStream-java.io.OutputStream-java.lang.String-java.lang.String-}
```
public void jsonToStream(OutputStream stream, String filename, String uid)
```


Generate JSON from the in-memory Workbook and write it to the specified stream. Optionally caches the generated JSON for faster subsequent retrieval. Key differences from JsonToStreamByUid: - This method uses the current in-memory Workbook state (wb field) - JsonToStreamByUid reloads the Workbook from .cells cache files on disk - Use this method when you want to export the current workbook state after modifications - Use JsonToStreamByUid when you need to regenerate JSON from a previously cached file state Caching behavior (when uid is provided): - Checks JSON cache before generating (L1 memory + L2 disk) - If cache miss, generates JSON from in-memory workbook - Stores generated JSON in cache for future requests

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| stream | java.io.OutputStream | The output stream to write JSON data to |
| filename | java.lang.String | Specifies the file name in the JSON. If set to null,the default filename is: book1. |
| uid | java.lang.String | Optional unique identifier for JSON caching. When provided, enables cache lookup and storage. |

### jsonToStreamByUid(OutputStream stream, String uid, String filename) {#jsonToStreamByUid-java.io.OutputStream-java.lang.String-java.lang.String-}
```
public boolean jsonToStreamByUid(OutputStream stream, String uid, String filename)
```


Retrieve the JSON string of the file from the cache using the specified unique id,set the output filename in the JSON,and write it to the stream.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| stream | java.io.OutputStream | The stream that will be written |
| uid | java.lang.String | The unique id for the file cache. |
| filename | java.lang.String | Specifies the file name in the JSON. If set to null,the default filename is: book1. |

**Returns:**
boolean - `true` if the JSON was written to the stream successfully; otherwise, `false`.
### lazyLoadingJson(String uid, String sheetName) {#lazyLoadingJson-java.lang.String-java.lang.String-}
```
public StringBuilder lazyLoadingJson(String uid, String sheetName)
```


Gets the JSON string of the specified sheet in the file from the cache using the specified unique id.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| uid | java.lang.String | The unique id for the file cache. |
| sheetName | java.lang.String | the sheet name. |

**Returns:**
java.lang.StringBuilder - The JSON string StringBuilder
### lazyLoadingStream(OutputStream stream, String uid, String sheetName) {#lazyLoadingStream-java.io.OutputStream-java.lang.String-java.lang.String-}
```
public void lazyLoadingStream(OutputStream stream, String uid, String sheetName)
```


Retrieve the JSON string of the specified sheet in the file from the cache using the specified unique id, and write it to the stream.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| stream | java.io.OutputStream | The stream that will be written |
| uid | java.lang.String | The unique id for the file cache. |
| sheetName | java.lang.String | the sheet name. |

### mergeExcelFileFromJson(String uid, String json) {#mergeExcelFileFromJson-java.lang.String-java.lang.String-}
```
public void mergeExcelFileFromJson(String uid, String json)
```


Applies a batch update to the memory data.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| uid | java.lang.String | The unique id for the file cache. |
| json | java.lang.String | The update JSON format string. |

### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### purgeExpiredJsonCache() {#purgeExpiredJsonCache--}
```
public int purgeExpiredJsonCache()
```


\\u6d93\\u8bf2\\u59e9\\u5a13\\u546e\\u58c2\\u5bb8\\u8336\\u79f4\\u6769\\u56e9\\ue5c6\\u9429?TTL \\u9428?JSON \\u7f02\\u64b3\\u74e8\\u93c2\\u56e6\\u6b22\\u951b\\u5c7d\\u82df\\u5a13\\u546f\\u608a\\u701b\\u3085\\u52b9\\u934f\\u51a9\\u669f\\u93b9\\ue1bb\\u7b0c\\u5a08\\u5b2c\\u6680\\u6d93\\u5b58\\u6902\\u93c2\\u56e6\\u6b22\\u9286?\* \\u6d60\\u5474\\u7caf\\u7481\\u3087\\u7d26\\u701b\\u6a3a\\u7584\\u941c\\u7248\\u656e\\u93b8\\u4f8a\\u7d31\\u9477\\ue044\\u757e\\u6d94?IGridJsJsonCache \\u7039\\u70b5\\u5e47\\u95c7\\u20ac\\u9477\\ue047\\ue511\\u7ee0\\uff04\\u608a\\u5a13\\u546f\\u608a\\u951b\\u581f\\ue11d\\u93c2\\u89c4\\u7876\\u6769\\u65bf\\u6d16 0\\u951b\\u5908\\u20ac?\*

**Returns:**
int - \\u9352\\u72bb\\u6ace\\u9428\\u52ec\\u6783\\u6d60\\u8235\\u669f
### redactFile(String excelFilePath, String uid, String[] arrayOfRedactionOpr) {#redactFile-java.lang.String-java.lang.String-java.lang.String---}
```
public void redactFile(String excelFilePath, String uid, String[] arrayOfRedactionOpr)
```


Performs redaction on an Excel file based on an array of JSON operations.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| excelFilePath | java.lang.String | The file path of the Excel file to be redacted. |
| uid | java.lang.String | The unique identifier for the workbook. If null or empty, a new uid will be generated based on the file path. |
| arrayOfRedactionOpr | java.lang.String[] | An array of JSON strings representing the redaction operations to be applied. |

### saveToCacheWithFileName(String uid, String filename, String password) {#saveToCacheWithFileName-java.lang.String-java.lang.String-java.lang.String-}
```
public void saveToCacheWithFileName(String uid, String filename, String password)
```


Saves the memory data to the cache file with the specified filename and also set the open password, the save format is baseed on the file extension of the filename .

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| uid | java.lang.String | The unique id for the file cache. |
| filename | java.lang.String | The filename to save. |
| password | java.lang.String | The excel file's open password. The value can be null If no passowrd is set. |

### saveToExcelFile(OutputStream stream) {#saveToExcelFile-java.io.OutputStream-}
```
public void saveToExcelFile(OutputStream stream)
```


Saves the memory data to the sream, baseed on the origin file format.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| stream | java.io.OutputStream | The stream to save. |

### saveToExcelFile(String path) {#saveToExcelFile-java.lang.String-}
```
public void saveToExcelFile(String path)
```


Saves the memory data to the file path,if the file has extension ,save format is baseed on the file extension .

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| path | java.lang.String | The file path to save. |

### saveToHtml(OutputStream stream) {#saveToHtml-java.io.OutputStream-}
```
public void saveToHtml(OutputStream stream)
```


Saves the memory data to the sream,the save format is html

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| stream | java.io.OutputStream | The stream to save. |

### saveToHtml(String path) {#saveToHtml-java.lang.String-}
```
public void saveToHtml(String path)
```


Saves the memory data to the file path,the save format is html.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| path | java.lang.String | The file path to save. |

### saveToPdf(OutputStream stream) {#saveToPdf-java.io.OutputStream-}
```
public void saveToPdf(OutputStream stream)
```


Saves the memory data to the sream,the save format is pdf.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| stream | java.io.OutputStream | The stream to save. |

### saveToPdf(String path) {#saveToPdf-java.lang.String-}
```
public void saveToPdf(String path)
```


Saves the memory data to the file path,the save format is pdf.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| path | java.lang.String | The file path to save. |

### saveToXlsx(OutputStream stream) {#saveToXlsx-java.io.OutputStream-}
```
public void saveToXlsx(OutputStream stream)
```


Saves the memory data to the sream,the save format is xlsx.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| stream | java.io.OutputStream | The stream to save. |

### saveToXlsx(String path) {#saveToXlsx-java.lang.String-}
```
public void saveToXlsx(String path)
```


Saves the memory data to the file path,the save format is xlsx.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| path | java.lang.String | The file path to save. |

### setCacheDirectory(String value) {#setCacheDirectory-java.lang.String-}
```
public void setCacheDirectory(String value)
```


Sets the cache directory for storing spreadsheet file. if this is not set ,we will use the static propertie from [Config.getFileCacheDirectory()](../../com.aspose.gridjs/config\#getFileCacheDirectory--) or [CacheImp](../../com.aspose.gridjs/gridjsworkbook\#CacheImp) .

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String |  |

### setImageUrlBase(String baseImageURL) {#setImageUrlBase-java.lang.String-}
```
public static void setImageUrlBase(String baseImageURL)
```


Set the base image get action URL from controller .

**Remarks**

when CacheImp is null,we need to set this .

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| baseImageURL | java.lang.String | the base image get action URL. |

### setInterruptMonitorForLoad(GridInterruptMonitor monitor, int calculateTimeoutMilliseconds) {#setInterruptMonitorForLoad-com.aspose.gridjs.GridInterruptMonitor-int-}
```
public void setInterruptMonitorForLoad(GridInterruptMonitor monitor, int calculateTimeoutMilliseconds)
```


Sets InterruptMonitor for load operation.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| monitor | [GridInterruptMonitor](../../com.aspose.gridjs/gridinterruptmonitor) | The InterruptMonitor instance. |
| calculateTimeoutMilliseconds | int | The time out in millisecond for load file. |

### setInterruptMonitorForSave(GridInterruptMonitor monitor) {#setInterruptMonitorForSave-com.aspose.gridjs.GridInterruptMonitor-}
```
public void setInterruptMonitorForSave(GridInterruptMonitor monitor)
```


Sets InterruptMonitor for save operation.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| monitor | [GridInterruptMonitor](../../com.aspose.gridjs/gridinterruptmonitor) | The InterruptMonitor instance. |

### setSettings(GridWorkbookSettings value) {#setSettings-com.aspose.gridjs.GridWorkbookSettings-}
```
public void setSettings(GridWorkbookSettings value)
```


Represents the workbook settings.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [GridWorkbookSettings](../../com.aspose.gridjs/gridworkbooksettings) |  |

### setTransParentView(String excelFilePath, String uid, boolean isTransparent) {#setTransParentView-java.lang.String-java.lang.String-boolean-}
```
public void setTransParentView(String excelFilePath, String uid, boolean isTransparent)
```


Sets the transparency of redaction shapes in the workbook.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| excelFilePath | java.lang.String | The file path of the Excel file. |
| uid | java.lang.String | The unique identifier for the workbook. If null or empty, a new uid will be generated based on the file path. |
| isTransparent | boolean | If true, sets transparency to 0.89 (semi-transparent); if false, sets transparency to 1 (fully opaque/invisible). |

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
java.lang.String - The JSON format string of the update result.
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

