---
title: IGridJsService.SsrmInitAsync
second_title: Aspose.Cells for .NET API Reference
description: IGridJsService method. Initializes a serverside row model sheet and returns its metadata and first blocks
type: docs
url: /net/aspose.cells.gridjs/igridjsservice/ssrminitasync/
---
## SsrmInitAsync(string, string, string) {#ssrminitasync}

Initializes a server-side row model sheet and returns its metadata and first blocks.

```csharp
public Task<string> SsrmInitAsync(string uid, string sheetId, string locale)
```

| Parameter | Type | Description |
| --- | --- | --- |
| uid | String | The workbook uid. |
| sheetId | String | The sheet id. |
| locale | String | The locale used by the initialization. |

### Return Value

A task that represents the asynchronous initialization operation and yields a status string.

### See Also

* interface [IGridJsService](../)
* namespace [Aspose.Cells.GridJs](../../../aspose.cells.gridjs/)
* assembly [Aspose.Cells.GridJs](../../../)

---

## SsrmInitAsync(string, string, string, CancellationToken) {#ssrminitasync_1}

Initializes a server-side row model sheet while observing caller cancellation.

```csharp
public Task<string> SsrmInitAsync(string uid, string sheetId, string locale, 
    CancellationToken cancellationToken)
```

### See Also

* interface [IGridJsService](../)
* namespace [Aspose.Cells.GridJs](../../../aspose.cells.gridjs/)
* assembly [Aspose.Cells.GridJs](../../../)


