---
title: DefaultGridJsJsonCache.PurgeExpired
second_title: Aspose.Cells for .NET API Reference
description: DefaultGridJsJsonCache method. Proactively sweep the ondisk cache delete data files whose disk TTL has expired together with their paired metadata orphaned metadata files whose data file is missing and leftover temporary write files. The inlibrary TTL check is lazy and only happens on reads so workbooks that have not been reopened since a restart are never cleaned up automatically the host application can call this method periodically to fill that gap
type: docs
url: /net/aspose.cells.gridjs/defaultgridjsjsoncache/purgeexpired/
---
## DefaultGridJsJsonCache.PurgeExpired method

Proactively sweep the on-disk cache: delete data files whose disk TTL has expired together with their paired metadata, orphaned metadata files whose data file is missing, and leftover temporary write files. The in-library TTL check is lazy and only happens on reads, so workbooks that have not been reopened since a restart are never cleaned up automatically; the host application can call this method periodically to fill that gap.

```csharp
public int PurgeExpired(TimeSpan? minAge = default)
```

| Parameter | Type | Description |
| --- | --- | --- |
| minAge | Nullable`1 | Skip files written recently to avoid racing with asynchronous writes (default: 10 minutes) |

### Return Value

Number of files deleted

### See Also

* class [DefaultGridJsJsonCache](../)
* namespace [Aspose.Cells.GridJs](../../../aspose.cells.gridjs/)
* assembly [Aspose.Cells.GridJs](../../../)


