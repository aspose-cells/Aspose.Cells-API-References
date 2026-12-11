---
title: DefaultGridJsJsonCache.GetCacheKey
second_title: Aspose.Cells for .NET API Reference
description: DefaultGridJsJsonCache method. Generates the cache key for a workbook JSON payload. The key always starts with gridjs_json_ and includes the uid and/or file name when available so detail and sheetlevel JSON entries remain independent
type: docs
url: /net/aspose.cells.gridjs/defaultgridjsjsoncache/getcachekey/
---
## DefaultGridJsJsonCache.GetCacheKey method

Generates the cache key for a workbook JSON payload. The key always starts with "gridjs_json_" and includes the uid and/or file name when available, so detail and sheet-level JSON entries remain independent.

```csharp
public string GetCacheKey(string uid, string fileName)
```

| Parameter | Type | Description |
| --- | --- | --- |
| uid | String | Unique identifier of the workbook; may differ per load. |
| fileName | String | Original file name; sheet-level callers pass fileName plus "_" plus the sheet name. |

### Return Value

The cache key, or "gridjs_json_default" when neither uid nor fileName is provided.

### See Also

* class [DefaultGridJsJsonCache](../)
* namespace [Aspose.Cells.GridJs](../../../aspose.cells.gridjs/)
* assembly [Aspose.Cells.GridJs](../../../)


