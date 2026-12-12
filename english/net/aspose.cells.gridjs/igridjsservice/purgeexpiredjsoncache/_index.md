---
title: IGridJsService.PurgeExpiredJsonCache
second_title: Aspose.Cells for .NET API Reference
description: IGridJsService method. Purges JSON cache files on disk that exceeded the disk TTL together with orphan metadata and leftover temp files. The library enforces the TTL lazily on read only so files of workbooks that are never reopened would otherwise stay until the disk size limit evicts them call this periodically e.g. at startup or on a timer in the host application. Supported by the default cache implementation only
type: docs
url: /net/aspose.cells.gridjs/igridjsservice/purgeexpiredjsoncache/
---
## IGridJsService.PurgeExpiredJsonCache method

Purges JSON cache files on disk that exceeded the disk TTL, together with orphan metadata and leftover temp files. The library enforces the TTL lazily on read only, so files of workbooks that are never reopened would otherwise stay until the disk size limit evicts them; call this periodically (e.g. at startup or on a timer in the host application). Supported by the default cache implementation only.

```csharp
public int PurgeExpiredJsonCache()
```

### Return Value

The number of deleted files.

### See Also

* interface [IGridJsService](../)
* namespace [Aspose.Cells.GridJs](../../../aspose.cells.gridjs/)
* assembly [Aspose.Cells.GridJs](../../../)


