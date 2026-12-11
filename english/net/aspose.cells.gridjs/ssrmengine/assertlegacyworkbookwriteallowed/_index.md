---
title: SsrmEngine.AssertLegacyWorkbookWriteAllowed
second_title: Aspose.Cells for .NET API Reference
description: SsrmEngine method. Guards legacy wholeworkbook mutation APIs throws SsrmReadOnlyException when the workbook is SSRMowned and the call does not originate from the SSRM edit path. SSRM workbooks must be modified through ApplyOperationsAsync
type: docs
url: /net/aspose.cells.gridjs/ssrmengine/assertlegacyworkbookwriteallowed/
---
## SsrmEngine.AssertLegacyWorkbookWriteAllowed method

Guards legacy whole-workbook mutation APIs: throws [`SsrmReadOnlyException`](../../ssrmreadonlyexception/) when the workbook is SSRM-owned and the call does not originate from the SSRM edit path. SSRM workbooks must be modified through [`ApplyOperationsAsync`](../applyoperationsasync/).

```csharp
public static void AssertLegacyWorkbookWriteAllowed(string uid)
```

| Parameter | Type | Description |
| --- | --- | --- |
| uid | String | The workbook uid being mutated. |

### See Also

* class [SsrmEngine](../)
* namespace [Aspose.Cells.GridJs](../../../aspose.cells.gridjs/)
* assembly [Aspose.Cells.GridJs](../../../)


