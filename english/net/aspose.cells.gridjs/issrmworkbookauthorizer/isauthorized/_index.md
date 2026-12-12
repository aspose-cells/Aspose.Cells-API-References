---
title: ISsrmWorkbookAuthorizer.IsAuthorized
second_title: Aspose.Cells for .NET API Reference
description: ISsrmWorkbookAuthorizer method. Returns true only when the current host principal may perform the operation on this workbook
type: docs
url: /net/aspose.cells.gridjs/issrmworkbookauthorizer/isauthorized/
---
## ISsrmWorkbookAuthorizer.IsAuthorized method

Returns true only when the current host principal may perform the operation on this workbook.

```csharp
public bool IsAuthorized(string uid, string sheetId, CoWorkOperationType operation)
```

| Parameter | Type | Description |
| --- | --- | --- |
| uid | String | The workbook uid. |
| sheetId | String | The sheet id, e.g. "s0". |
| operation | CoWorkOperationType | The operation being authorized. |

### Return Value

`true` if the current host principal may perform the operation; otherwise, `false`.

### See Also

* enum [CoWorkOperationType](../../coworkoperationtype/)
* interface [ISsrmWorkbookAuthorizer](../)
* namespace [Aspose.Cells.GridJs](../../../aspose.cells.gridjs/)
* assembly [Aspose.Cells.GridJs](../../../)


