---
title: DefaultGridJsJsonCache.TryGetJson
second_title: Aspose.Cells for .NET API Reference
description: DefaultGridJsJsonCache method. Attempts to retrieve cached JSON checking the L1 memory cache first and the L2 disk cache when disk caching is enabled. Expired entries are removed and disk hits are decompressed if needed promoted to L1 and returned
type: docs
url: /net/aspose.cells.gridjs/defaultgridjsjsoncache/trygetjson/
---
## DefaultGridJsJsonCache.TryGetJson method

Attempts to retrieve cached JSON, checking the L1 memory cache first and the L2 disk cache when disk caching is enabled. Expired entries are removed, and disk hits are decompressed if needed, promoted to L1, and returned.

```csharp
public string TryGetJson(string cacheKey)
```

| Parameter | Type | Description |
| --- | --- | --- |
| cacheKey | String | Cache key to look up. |

### Return Value

The cached JSON string, or null on a miss or read failure.

### See Also

* class [DefaultGridJsJsonCache](../)
* namespace [Aspose.Cells.GridJs](../../../aspose.cells.gridjs/)
* assembly [Aspose.Cells.GridJs](../../../)


