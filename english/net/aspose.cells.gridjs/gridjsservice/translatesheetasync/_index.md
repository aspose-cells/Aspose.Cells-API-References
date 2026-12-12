---
title: GridJsService.TranslateSheetAsync
second_title: Aspose.Cells for .NET API Reference
description: GridJsService method. Translate all the string value to the target language in the worksheet
type: docs
url: /net/aspose.cells.gridjs/gridjsservice/translatesheetasync/
---
## GridJsService.TranslateSheetAsync method

Translate all the string value to the target language in the worksheet

```csharp
public Task<string> TranslateSheetAsync(string uid, string sheetName, ITextTranslator translator, 
    string targetLanguage)
```

| Parameter | Type | Description |
| --- | --- | --- |
| uid | String | The unique id for the file cache. |
| sheetName | String | The sheet name |
| translator | ITextTranslator | The translator which implement translate function |
| targetLanguage  | String | The target language |

### Return Value

The translated sheet content.

### Exceptions

| exception | condition |
| --- | --- |
| InvalidOperationException |  |

### See Also

* interface [ITextTranslator](../../itexttranslator/)
* class [GridJsService](../)
* namespace [Aspose.Cells.GridJs](../../../aspose.cells.gridjs/)
* assembly [Aspose.Cells.GridJs](../../../)


