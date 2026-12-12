---
title: SsrmOptions
second_title: Aspose.Cells for Java API Reference
description: Configures server-side row model behavior.
type: docs
url: /java/com.aspose.gridjs/ssrmoptions/
---

**Inheritance:**
java.lang.Object
```
public class SsrmOptions
```

Configures server-side row model behavior. SSRM is disabled when @CREF15\_ is below @CREF16\_ or @CREF22\_ is enabled.
## Constructors

| Constructor | Description |
| --- | --- |
| [SsrmOptions()](#SsrmOptions--) |  |
## Fields

| Field | Description |
| --- | --- |
| [MIN_BLOCK_ROW_SIZE](#MIN-BLOCK-ROW-SIZE) | Gets the minimum effective block row size. |
## Methods

| Method | Description |
| --- | --- |
| [copyTo(SsrmOptions o)](#copyTo-com.aspose.gridjs.SsrmOptions-) | Copies each option value to the specified target instance without replacing the target reference. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAntiStarvationSlice()](#getAntiStarvationSlice--) | Gets or sets the number of demand slices processed per anti-starvation round. |
| [getBlockRowSize()](#getBlockRowSize--) | Gets or sets the number of rows per block. |
| [getBuilderIdleTimeoutSeconds()](#getBuilderIdleTimeoutSeconds--) | Gets or sets the idle linger window, in seconds, during which a builder can be reused. |
| [getClass()](#getClass--) |  |
| [getCopyParallelism()](#getCopyParallelism--) | Gets or sets the parallelism used when copying generations. |
| [getDiskTtl()](#getDiskTtl--) | Gets or sets the disk block expiration time in minutes. |
| [getKeepGenerations()](#getKeepGenerations--) | Gets or sets the number of historical generations retained after a commit. |
| [getMaxActiveBuilders()](#getMaxActiveBuilders--) | Gets or sets the maximum number of active builders, including lingering builders. |
| [getMaxDiskSizeMB()](#getMaxDiskSizeMB--) | Gets or sets the disk budget, in megabytes, for each sheet. |
| [getMaxQueuedTasksPerBuilder()](#getMaxQueuedTasksPerBuilder--) | Gets or sets the maximum number of queued demands per builder before @CREF23\_ is thrown and the request maps to HTTP 429. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setAntiStarvationSlice(int value)](#setAntiStarvationSlice-int-) | Gets or sets the number of demand slices processed per anti-starvation round. |
| [setBlockRowSize(int value)](#setBlockRowSize-int-) | Gets or sets the number of rows per block. |
| [setBuilderIdleTimeoutSeconds(int value)](#setBuilderIdleTimeoutSeconds-int-) | Gets or sets the idle linger window, in seconds, during which a builder can be reused. |
| [setCopyParallelism(int value)](#setCopyParallelism-int-) | Gets or sets the parallelism used when copying generations. |
| [setDiskTtl(long value)](#setDiskTtl-long-) | Gets or sets the disk block expiration time in minutes. |
| [setKeepGenerations(int value)](#setKeepGenerations-int-) | Gets or sets the number of historical generations retained after a commit. |
| [setMaxActiveBuilders(int value)](#setMaxActiveBuilders-int-) | Gets or sets the maximum number of active builders, including lingering builders. |
| [setMaxDiskSizeMB(long value)](#setMaxDiskSizeMB-long-) | Gets or sets the disk budget, in megabytes, for each sheet. |
| [setMaxQueuedTasksPerBuilder(int value)](#setMaxQueuedTasksPerBuilder-int-) | Gets or sets the maximum number of queued demands per builder before @CREF23\_ is thrown and the request maps to HTTP 429. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### SsrmOptions() {#SsrmOptions--}
```
public SsrmOptions()
```


### MIN_BLOCK_ROW_SIZE {#MIN-BLOCK-ROW-SIZE}
```
public static final int MIN_BLOCK_ROW_SIZE
```


Gets the minimum effective block row size. Values from 1 to MinBlockRowSize-1 disable SSRM, matching zero.

### copyTo(SsrmOptions o) {#copyTo-com.aspose.gridjs.SsrmOptions-}
```
public void copyTo(SsrmOptions o)
```


Copies each option value to the specified target instance without replacing the target reference.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| o | [SsrmOptions](../../com.aspose.gridjs/ssrmoptions) | The target instance to copy the option values into. |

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
### getAntiStarvationSlice() {#getAntiStarvationSlice--}
```
public int getAntiStarvationSlice()
```


Gets or sets the number of demand slices processed per anti-starvation round.

**Returns:**
int
### getBlockRowSize() {#getBlockRowSize--}
```
public int getBlockRowSize()
```


Gets or sets the number of rows per block. A value below @CREF16\_ disables SSRM.

**Returns:**
int
### getBuilderIdleTimeoutSeconds() {#getBuilderIdleTimeoutSeconds--}
```
public int getBuilderIdleTimeoutSeconds()
```


Gets or sets the idle linger window, in seconds, during which a builder can be reused.

**Returns:**
int
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getCopyParallelism() {#getCopyParallelism--}
```
public int getCopyParallelism()
```


Gets or sets the parallelism used when copying generations.

**Returns:**
int
### getDiskTtl() {#getDiskTtl--}
```
public long getDiskTtl()
```


Gets or sets the disk block expiration time in minutes. Zero means no expiration; expiration scanning is not enabled in this phase.

**Returns:**
long
### getKeepGenerations() {#getKeepGenerations--}
```
public int getKeepGenerations()
```


Gets or sets the number of historical generations retained after a commit.

**Returns:**
int
### getMaxActiveBuilders() {#getMaxActiveBuilders--}
```
public int getMaxActiveBuilders()
```


Gets or sets the maximum number of active builders, including lingering builders.

**Returns:**
int
### getMaxDiskSizeMB() {#getMaxDiskSizeMB--}
```
public long getMaxDiskSizeMB()
```


Gets or sets the disk budget, in megabytes, for each sheet. Zero means unlimited.

**Returns:**
long
### getMaxQueuedTasksPerBuilder() {#getMaxQueuedTasksPerBuilder--}
```
public int getMaxQueuedTasksPerBuilder()
```


Gets or sets the maximum number of queued demands per builder before @CREF23\_ is thrown and the request maps to HTTP 429.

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




### setAntiStarvationSlice(int value) {#setAntiStarvationSlice-int-}
```
public void setAntiStarvationSlice(int value)
```


Gets or sets the number of demand slices processed per anti-starvation round.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### setBlockRowSize(int value) {#setBlockRowSize-int-}
```
public void setBlockRowSize(int value)
```


Gets or sets the number of rows per block. A value below @CREF16\_ disables SSRM.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### setBuilderIdleTimeoutSeconds(int value) {#setBuilderIdleTimeoutSeconds-int-}
```
public void setBuilderIdleTimeoutSeconds(int value)
```


Gets or sets the idle linger window, in seconds, during which a builder can be reused.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### setCopyParallelism(int value) {#setCopyParallelism-int-}
```
public void setCopyParallelism(int value)
```


Gets or sets the parallelism used when copying generations.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### setDiskTtl(long value) {#setDiskTtl-long-}
```
public void setDiskTtl(long value)
```


Gets or sets the disk block expiration time in minutes. Zero means no expiration; expiration scanning is not enabled in this phase.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | long |  |

### setKeepGenerations(int value) {#setKeepGenerations-int-}
```
public void setKeepGenerations(int value)
```


Gets or sets the number of historical generations retained after a commit.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### setMaxActiveBuilders(int value) {#setMaxActiveBuilders-int-}
```
public void setMaxActiveBuilders(int value)
```


Gets or sets the maximum number of active builders, including lingering builders.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### setMaxDiskSizeMB(long value) {#setMaxDiskSizeMB-long-}
```
public void setMaxDiskSizeMB(long value)
```


Gets or sets the disk budget, in megabytes, for each sheet. Zero means unlimited.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | long |  |

### setMaxQueuedTasksPerBuilder(int value) {#setMaxQueuedTasksPerBuilder-int-}
```
public void setMaxQueuedTasksPerBuilder(int value)
```


Gets or sets the maximum number of queued demands per builder before @CREF23\_ is thrown and the request maps to HTTP 429.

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

