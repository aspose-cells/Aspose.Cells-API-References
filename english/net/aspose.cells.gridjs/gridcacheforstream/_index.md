---
title: Class GridCacheForStream
second_title: Aspose.Cells for .NET API Reference
description: Aspose.Cells.GridJs.GridCacheForStream class. This class contains the cache operations for GridJs. User shall implement his own business logic for storage based on it
type: docs
url: /net/aspose.cells.gridjs/gridcacheforstream/
---
## GridCacheForStream class

This class contains the cache operations for GridJs. User shall implement his own business logic for storage based on it..

```csharp
public abstract class GridCacheForStream
```

## Methods

| Name | Description |
| --- | --- |
| virtual [GetCurrentRevision](../../aspose.cells.gridjs/gridcacheforstream/getcurrentrevision/)(string) | SSRM sourceRevision: returns the current revision of the workbook cached under uid; defaults to 0 (no revision semantics), and hosts may override it (spec §5.8). |
| abstract [GetFileUrl](../../aspose.cells.gridjs/gridcacheforstream/getfileurl/)(string) | Implements this method to get the file url from the cache. |
| abstract [IsExisted](../../aspose.cells.gridjs/gridcacheforstream/isexisted/)(string) | Checks whether the cache with uid is existed |
| abstract [LoadStream](../../aspose.cells.gridjs/gridcacheforstream/loadstream/)(string) | Implements this method to load cache with the key uid,return the stream from the cache. |
| abstract [SaveStream](../../aspose.cells.gridjs/gridcacheforstream/savestream/)(Stream, string) | Implements this method to save cache,save the stream to the cache with the key uid. |
| virtual [SaveStreamWithRevision](../../aspose.cells.gridjs/gridcacheforstream/savestreamwithrevision/)(Stream, string) | Saves the stream and returns the incremented revision; defaults to delegating to SaveStream (revision unchanged). |

### See Also

* namespace [Aspose.Cells.GridJs](../../aspose.cells.gridjs/)
* assembly [Aspose.Cells.GridJs](../../)


