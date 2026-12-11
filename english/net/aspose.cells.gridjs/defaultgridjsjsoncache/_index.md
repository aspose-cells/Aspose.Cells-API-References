---
title: Class DefaultGridJsJsonCache
second_title: Aspose.Cells for .NET API Reference
description: Aspose.Cells.GridJs.DefaultGridJsJsonCache class. Default JSON cache implementation with two levels an inmemory L1 cache with LRU eviction and TTL and an optional ondisk L2 cache with gzip storage TTL and a size budget
type: docs
url: /net/aspose.cells.gridjs/defaultgridjsjsoncache/
---
## DefaultGridJsJsonCache class

Default JSON cache implementation with two levels: an in-memory L1 cache with LRU eviction and TTL, and an optional on-disk L2 cache with gzip storage, TTL, and a size budget.

```csharp
public class DefaultGridJsJsonCache : IGridJsJsonCache
```

## Constructors

| Name | Description |
| --- | --- |
| [DefaultGridJsJsonCache](defaultgridjsjsoncache/#constructor)() | Creates a cache instance configured from the global Config.JsonCache settings. |
| [DefaultGridJsJsonCache](defaultgridjsjsoncache/#constructor_1)(GridJsOptions) | Creates a cache instance configured from the given GridJsOptions. |

## Methods

| Name | Description |
| --- | --- |
| [ClearAll](../../aspose.cells.gridjs/defaultgridjsjsoncache/clearall/)() | Clears all in-memory entries and deletes all cached .gz data files and .meta sidecars from the disk cache directory. |
| [GetCacheKey](../../aspose.cells.gridjs/defaultgridjsjsoncache/getcachekey/)(string, string) | Generates the cache key for a workbook JSON payload. The key always starts with "gridjs_json_" and includes the uid and/or file name when available, so detail and sheet-level JSON entries remain independent. |
| [Invalidate](../../aspose.cells.gridjs/defaultgridjsjsoncache/invalidate/)(string) | Invalidates a single entry from both L1 and L2. Pending disk writes for the key are awaited for up to five seconds so a late write cannot recreate the entry after deletion. |
| [InvalidateAllForUid](../../aspose.cells.gridjs/defaultgridjsjsoncache/invalidateallforuid/)(string) | Invalidates all entries whose cache key contains the given uid. Besides in-memory keys, disk-only entries are discovered through the .meta sidecar files, so this also covers workbooks that have not been reopened since a server restart. |
| [PurgeExpired](../../aspose.cells.gridjs/defaultgridjsjsoncache/purgeexpired/)(TimeSpan?) | Proactively sweep the on-disk cache: delete data files whose disk TTL has expired together with their paired metadata, orphaned metadata files whose data file is missing, and leftover temporary write files. The in-library TTL check is lazy and only happens on reads, so workbooks that have not been reopened since a restart are never cleaned up automatically; the host application can call this method periodically to fill that gap. |
| [SetJson](../../aspose.cells.gridjs/defaultgridjsjsoncache/setjson/)(string, string) | Writes JSON to the L1 memory cache immediately and, when disk caching is enabled, schedules an asynchronous write to the L2 disk cache. |
| [TryGetJson](../../aspose.cells.gridjs/defaultgridjsjsoncache/trygetjson/)(string) | Attempts to retrieve cached JSON, checking the L1 memory cache first and the L2 disk cache when disk caching is enabled. Expired entries are removed, and disk hits are decompressed if needed, promoted to L1, and returned. |

### See Also

* interface [IGridJsJsonCache](../igridjsjsoncache/)
* namespace [Aspose.Cells.GridJs](../../aspose.cells.gridjs/)
* assembly [Aspose.Cells.GridJs](../../)


