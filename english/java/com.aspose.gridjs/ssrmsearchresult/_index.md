---
title: SsrmSearchResult
second_title: Aspose.Cells for Java API Reference
description: Result of a server-side SSRM search over the current generation.
type: docs
url: /java/com.aspose.gridjs/ssrmsearchresult/
---

**Inheritance:**
java.lang.Object
```
public final class SsrmSearchResult
```

Result of a server-side SSRM search over the current generation.
## Constructors

| Constructor | Description |
| --- | --- |
| [SsrmSearchResult()](#SsrmSearchResult--) |  |
## Methods

| Method | Description |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getCurrentGenerationId()](#getCurrentGenerationId--) | Gets or sets the engine's current generation id, so a stale request can retry against it. |
| [getGenerationId()](#getGenerationId--) | Gets or sets the generation id the matches were scanned from. |
| [getMatches()](#getMatches--) | Gets or sets the ordered match list. |
| [getReturned()](#getReturned--) | Gets or sets the number of matches returned in this response. |
| [getSheets()](#getSheets--) | Gets or sets the sheets that participated in the search. |
| [getStale()](#getStale--) | Gets or sets a value indicating the requested generation is no longer current and no scan was performed. |
| [getTotal()](#getTotal--) | Gets or sets the total number of matches found, capped at the hard scan limit (5000). |
| [getTruncated()](#getTruncated--) | Gets or sets a value indicating more matches exist than were returned. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setCurrentGenerationId(String value)](#setCurrentGenerationId-java.lang.String-) | Gets or sets the engine's current generation id, so a stale request can retry against it. |
| [setGenerationId(String value)](#setGenerationId-java.lang.String-) | Gets or sets the generation id the matches were scanned from. |
| [setMatches(ArrayList value)](#setMatches-java.util.ArrayList-) | Gets or sets the ordered match list. |
| [setReturned(int value)](#setReturned-int-) | Gets or sets the number of matches returned in this response. |
| [setSheets(ArrayList value)](#setSheets-java.util.ArrayList-) | Gets or sets the sheets that participated in the search. |
| [setStale(boolean value)](#setStale-boolean-) | Gets or sets a value indicating the requested generation is no longer current and no scan was performed. |
| [setTotal(int value)](#setTotal-int-) | Gets or sets the total number of matches found, capped at the hard scan limit (5000). |
| [setTruncated(boolean value)](#setTruncated-boolean-) | Gets or sets a value indicating more matches exist than were returned. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### SsrmSearchResult() {#SsrmSearchResult--}
```
public SsrmSearchResult()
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


Gets or sets the engine's current generation id, so a stale request can retry against it.

**Returns:**
java.lang.String
### getGenerationId() {#getGenerationId--}
```
public String getGenerationId()
```


Gets or sets the generation id the matches were scanned from.

**Returns:**
java.lang.String
### getMatches() {#getMatches--}
```
public ArrayList getMatches()
```


Gets or sets the ordered match list.

**Returns:**
java.util.ArrayList
### getReturned() {#getReturned--}
```
public int getReturned()
```


Gets or sets the number of matches returned in this response.

**Returns:**
int
### getSheets() {#getSheets--}
```
public ArrayList getSheets()
```


Gets or sets the sheets that participated in the search.

**Returns:**
java.util.ArrayList
### getStale() {#getStale--}
```
public boolean getStale()
```


Gets or sets a value indicating the requested generation is no longer current and no scan was performed.

**Returns:**
boolean
### getTotal() {#getTotal--}
```
public int getTotal()
```


Gets or sets the total number of matches found, capped at the hard scan limit (5000).

**Returns:**
int
### getTruncated() {#getTruncated--}
```
public boolean getTruncated()
```


Gets or sets a value indicating more matches exist than were returned.

**Returns:**
boolean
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


Gets or sets the engine's current generation id, so a stale request can retry against it.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String |  |

### setGenerationId(String value) {#setGenerationId-java.lang.String-}
```
public void setGenerationId(String value)
```


Gets or sets the generation id the matches were scanned from.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String |  |

### setMatches(ArrayList value) {#setMatches-java.util.ArrayList-}
```
public void setMatches(ArrayList value)
```


Gets or sets the ordered match list.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.util.ArrayList |  |

### setReturned(int value) {#setReturned-int-}
```
public void setReturned(int value)
```


Gets or sets the number of matches returned in this response.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### setSheets(ArrayList value) {#setSheets-java.util.ArrayList-}
```
public void setSheets(ArrayList value)
```


Gets or sets the sheets that participated in the search.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.util.ArrayList |  |

### setStale(boolean value) {#setStale-boolean-}
```
public void setStale(boolean value)
```


Gets or sets a value indicating the requested generation is no longer current and no scan was performed.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean |  |

### setTotal(int value) {#setTotal-int-}
```
public void setTotal(int value)
```


Gets or sets the total number of matches found, capped at the hard scan limit (5000).

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### setTruncated(boolean value) {#setTruncated-boolean-}
```
public void setTruncated(boolean value)
```


Gets or sets a value indicating more matches exist than were returned.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean |  |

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

