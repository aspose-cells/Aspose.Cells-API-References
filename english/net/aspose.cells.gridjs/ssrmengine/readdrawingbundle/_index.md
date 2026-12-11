---
title: SsrmEngine.ReadDrawingBundle
second_title: Aspose.Cells for .NET API Reference
description: SsrmEngine method. Reads the drawing bundle a zip archive of a sheet generation for the SsrmBundle endpoint. The generation must be current. An empty generation id is rejected a sheet without bundle bytes for example a chartonly sheet throws FileNotFoundException
type: docs
url: /net/aspose.cells.gridjs/ssrmengine/readdrawingbundle/
---
## SsrmEngine.ReadDrawingBundle method

Reads the drawing bundle (a zip archive) of a sheet generation for the SsrmBundle endpoint. The generation must be current. An empty generation id is rejected; a sheet without bundle bytes (for example a chart-only sheet) throws FileNotFoundException.

```csharp
public byte[] ReadDrawingBundle(string uid, string sheetId, string generationId)
```

| Parameter | Type | Description |
| --- | --- | --- |
| uid | String | The workbook uid. |
| sheetId | String | The sheet id, e.g. "s0". |
| generationId | String | The generation id the caller expects to be current. |

### Return Value

The bundle bytes (a zip archive).

### See Also

* class [SsrmEngine](../)
* namespace [Aspose.Cells.GridJs](../../../aspose.cells.gridjs/)
* assembly [Aspose.Cells.GridJs](../../../)


