---
title: SsrmBlockResult
second_title: Aspose.Cells for Java API Reference
description: One SSRM row block returned by  carrying the gzip-compressed block payload together with the generation and version information the client needs to validate and place the block.
type: docs
url: /java/com.aspose.gridjs/ssrmblockresult/
---

**Inheritance:**
java.lang.Object
```
public final class SsrmBlockResult
```

One SSRM row block returned by [IGridJsService.ssrmBlockAsync(String,String,String,int)](../../com.aspose.gridjs/igridjsservice\#ssrmBlockAsync-String-String-String-int-), carrying the gzip-compressed block payload together with the generation and version information the client needs to validate and place the block.
## Constructors

| Constructor | Description |
| --- | --- |
| [SsrmBlockResult()](#SsrmBlockResult--) |  |
## Methods

| Method | Description |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getCurrentGenerationId()](#getCurrentGenerationId--) | Gets or sets the engine's current generation id, so a caller can detect that the requested generation is no longer current and retry against it. |
| [getDataVersion()](#getDataVersion--) | Gets or sets the data version of the generation this block belongs to. |
| [getGenerationId()](#getGenerationId--) | Gets or sets the generation id the block was read from. |
| [getGzipBytes()](#getGzipBytes--) | Gets or sets the gzip-compressed JSON payload of the requested block. |
| [getMetadataVersion()](#getMetadataVersion--) | Gets or sets the metadata version of the generation this block belongs to. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setCurrentGenerationId(String value)](#setCurrentGenerationId-java.lang.String-) | Gets or sets the engine's current generation id, so a caller can detect that the requested generation is no longer current and retry against it. |
| [setDataVersion(int value)](#setDataVersion-int-) | Gets or sets the data version of the generation this block belongs to. |
| [setGenerationId(String value)](#setGenerationId-java.lang.String-) | Gets or sets the generation id the block was read from. |
| [setGzipBytes(byte[] value)](#setGzipBytes-byte---) | Gets or sets the gzip-compressed JSON payload of the requested block. |
| [setMetadataVersion(int value)](#setMetadataVersion-int-) | Gets or sets the metadata version of the generation this block belongs to. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### SsrmBlockResult() {#SsrmBlockResult--}
```
public SsrmBlockResult()
```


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
### getCurrentGenerationId() {#getCurrentGenerationId--}
```
public String getCurrentGenerationId()
```


Gets or sets the engine's current generation id, so a caller can detect that the requested generation is no longer current and retry against it.

**Returns:**
java.lang.String
### getDataVersion() {#getDataVersion--}
```
public int getDataVersion()
```


Gets or sets the data version of the generation this block belongs to.

**Returns:**
int
### getGenerationId() {#getGenerationId--}
```
public String getGenerationId()
```


Gets or sets the generation id the block was read from.

**Returns:**
java.lang.String
### getGzipBytes() {#getGzipBytes--}
```
public byte[] getGzipBytes()
```


Gets or sets the gzip-compressed JSON payload of the requested block.

**Returns:**
byte[]
### getMetadataVersion() {#getMetadataVersion--}
```
public int getMetadataVersion()
```


Gets or sets the metadata version of the generation this block belongs to.

**Returns:**
int
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### setCurrentGenerationId(String value) {#setCurrentGenerationId-java.lang.String-}
```
public void setCurrentGenerationId(String value)
```


Gets or sets the engine's current generation id, so a caller can detect that the requested generation is no longer current and retry against it.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String |  |

### setDataVersion(int value) {#setDataVersion-int-}
```
public void setDataVersion(int value)
```


Gets or sets the data version of the generation this block belongs to.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### setGenerationId(String value) {#setGenerationId-java.lang.String-}
```
public void setGenerationId(String value)
```


Gets or sets the generation id the block was read from.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String |  |

### setGzipBytes(byte[] value) {#setGzipBytes-byte---}
```
public void setGzipBytes(byte[] value)
```


Gets or sets the gzip-compressed JSON payload of the requested block.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | byte[] |  |

### setMetadataVersion(int value) {#setMetadataVersion-int-}
```
public void setMetadataVersion(int value)
```


Gets or sets the metadata version of the generation this block belongs to.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### toString() {#toString--}
```
public String toString()
```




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

