---
title: DefaultGridJsJsonCache
second_title: Aspose.Cells for Java API Reference
description: Default JSON cache implementation with two levels an in-memory L1 cache with LRU eviction and TTL and an optional on-disk L2 cache with gzip storage TTL and a size budget.
type: docs
url: /java/com.aspose.gridjs/defaultgridjsjsoncache/
---

**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
[com.aspose.gridjs.IGridJsJsonCache](../../com.aspose.gridjs/igridjsjsoncache)
```
public class DefaultGridJsJsonCache implements IGridJsJsonCache
```

Default JSON cache implementation with two levels: an in-memory L1 cache with LRU eviction and TTL, and an optional on-disk L2 cache with gzip storage, TTL, and a size budget.
## Constructors

| Constructor | Description |
| --- | --- |
| [DefaultGridJsJsonCache(GridJsOptions options)](#DefaultGridJsJsonCache-com.aspose.gridjs.GridJsOptions-) | Creates a cache instance configured from the given GridJsOptions. |
| [DefaultGridJsJsonCache()](#DefaultGridJsJsonCache--) | Creates a cache instance configured from the global Config.JsonCache settings. |
## Methods

| Method | Description |
| --- | --- |
| [clearAll()](#clearAll--) | Clears all in-memory entries and deletes all cached .gz data files and .meta sidecars from the disk cache directory. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getCacheKey(String uid, String fileName)](#getCacheKey-java.lang.String-java.lang.String-) | Generates the cache key for a workbook JSON payload. |
| [getClass()](#getClass--) |  |
| [hashCode()](#hashCode--) |  |
| [invalidate(String cacheKey)](#invalidate-java.lang.String-) | Invalidates a single entry from both L1 and L2. |
| [invalidateAllForUid(String uid)](#invalidateAllForUid-java.lang.String-) | Invalidates all entries whose cache key contains the given uid. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [purgeExpired()](#purgeExpired--) | Proactively sweep the on-disk cache: delete data files whose disk TTL has expired in 10 minutes together with their paired metadata, orphaned metadata files whose data file is missing, and leftover temporary write files. |
| [purgeExpired(long minAgeMs)](#purgeExpired-long-) | Proactively sweep the on-disk cache: delete data files whose disk TTL has expired together with their paired metadata, orphaned metadata files whose data file is missing, and leftover temporary write files. |
| [setJson(String cacheKey, String json)](#setJson-java.lang.String-java.lang.String-) | Writes JSON to the L1 memory cache immediately and, when disk caching is enabled, schedules an asynchronous write to the L2 disk cache. |
| [toString()](#toString--) |  |
| [tryGetJson(String cacheKey)](#tryGetJson-java.lang.String-) | Attempts to retrieve cached JSON, checking the L1 memory cache first and the L2 disk cache when disk caching is enabled. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### DefaultGridJsJsonCache(GridJsOptions options) {#DefaultGridJsJsonCache-com.aspose.gridjs.GridJsOptions-}
```
public DefaultGridJsJsonCache(GridJsOptions options)
```


Creates a cache instance configured from the given GridJsOptions.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| options | [GridJsOptions](../../com.aspose.gridjs/gridjsoptions) | Options whose JsonCache settings control L1 and L2 behavior. |

### DefaultGridJsJsonCache() {#DefaultGridJsJsonCache--}
```
public DefaultGridJsJsonCache()
```


Creates a cache instance configured from the global Config.JsonCache settings.

### clearAll() {#clearAll--}
```
public void clearAll()
```


Clears all in-memory entries and deletes all cached .gz data files and .meta sidecars from the disk cache directory.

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
### getCacheKey(String uid, String fileName) {#getCacheKey-java.lang.String-java.lang.String-}
```
public String getCacheKey(String uid, String fileName)
```


Generates the cache key for a workbook JSON payload. The key always starts with "gridjs\_json\_" and includes the uid and/or file name when available, so detail and sheet-level JSON entries remain independent.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| uid | java.lang.String | Unique identifier of the workbook; may differ per load. |
| fileName | java.lang.String | Original file name; sheet-level callers pass fileName plus "\_" plus the sheet name. |

**Returns:**
java.lang.String - The cache key, or "gridjs\_json\_default" when neither uid nor fileName is provided.
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### invalidate(String cacheKey) {#invalidate-java.lang.String-}
```
public void invalidate(String cacheKey)
```


Invalidates a single entry from both L1 and L2. Pending disk writes for the key are awaited for up to five seconds so a late write cannot recreate the entry after deletion.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| cacheKey | java.lang.String | Cache key to invalidate. |

### invalidateAllForUid(String uid) {#invalidateAllForUid-java.lang.String-}
```
public void invalidateAllForUid(String uid)
```


Invalidates all entries whose cache key contains the given uid. Besides in-memory keys, disk-only entries are discovered through the .meta sidecar files, so this also covers workbooks that have not been reopened since a server restart.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| uid | java.lang.String | Unique identifier to match in cache keys; does nothing when empty. |

### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### purgeExpired() {#purgeExpired--}
```
public int purgeExpired()
```


Proactively sweep the on-disk cache: delete data files whose disk TTL has expired in 10 minutes together with their paired metadata, orphaned metadata files whose data file is missing, and leftover temporary write files. The in-library TTL check is lazy and only happens on reads, so workbooks that have not been reopened since a restart are never cleaned up automatically; the host application can call this method periodically to fill that gap.

**Returns:**
int - Number of files deleted
### purgeExpired(long minAgeMs) {#purgeExpired-long-}
```
public int purgeExpired(long minAgeMs)
```


Proactively sweep the on-disk cache: delete data files whose disk TTL has expired together with their paired metadata, orphaned metadata files whose data file is missing, and leftover temporary write files. The in-library TTL check is lazy and only happens on reads, so workbooks that have not been reopened since a restart are never cleaned up automatically; the host application can call this method periodically to fill that gap.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| minAgeMs | long | Skip files written recently to avoid racing with asynchronous writes (the time is for milli second) |

**Returns:**
int - Number of files deleted
### setJson(String cacheKey, String json) {#setJson-java.lang.String-java.lang.String-}
```
public void setJson(String cacheKey, String json)
```


Writes JSON to the L1 memory cache immediately and, when disk caching is enabled, schedules an asynchronous write to the L2 disk cache.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| cacheKey | java.lang.String | Cache key to store the JSON under. |
| json | java.lang.String | JSON string to cache. |

### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### tryGetJson(String cacheKey) {#tryGetJson-java.lang.String-}
```
public String tryGetJson(String cacheKey)
```


Attempts to retrieve cached JSON, checking the L1 memory cache first and the L2 disk cache when disk caching is enabled. Expired entries are removed, and disk hits are decompressed if needed, promoted to L1, and returned.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| cacheKey | java.lang.String | Cache key to look up. |

**Returns:**
java.lang.String - The cached JSON string, or null on a miss or read failure.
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

