---
title: SsrmEngine.GetStatus
second_title: Aspose.Cells for .NET API Reference
description: SsrmEngine method. Returns a diagnostic JSON document describing the SSRM state of one sheet current and historical generations block readiness and builder activity. Returns emptytrue when the sheet has no SSRM state
type: docs
url: /net/aspose.cells.gridjs/ssrmengine/getstatus/
---
## SsrmEngine.GetStatus method

Returns a diagnostic JSON document describing the SSRM state of one sheet: current and historical generations, block readiness and builder activity. Returns `{"empty":true}` when the sheet has no SSRM state.

```csharp
public string GetStatus(string uid, string sheetId)
```

| Parameter | Type | Description |
| --- | --- | --- |
| uid | String | The workbook uid. |
| sheetId | String | The sheet id, e.g. "s0". |

### Return Value

A diagnostic JSON document describing the SSRM state of the sheet, or `{"empty":true}` when the sheet has no SSRM state.

### See Also

* class [SsrmEngine](../)
* namespace [Aspose.Cells.GridJs](../../../aspose.cells.gridjs/)
* assembly [Aspose.Cells.GridJs](../../../)


