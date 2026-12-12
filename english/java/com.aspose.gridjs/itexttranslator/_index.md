---
title: ITextTranslator
second_title: Aspose.Cells for Java API Reference
description: Defines a contract for text translation services used by GridJs.
type: docs
url: /java/com.aspose.gridjs/itexttranslator/
---
```
public interface ITextTranslator
```

Defines a contract for text translation services used by GridJs. Consumers implement this interface to provide translation of worksheet cell strings into a specified target language. The implementation is injected into GridJsWorkbook and GridJsService to enable language localization of sheet data.
## Methods

| Method | Description |
| --- | --- |
| [translateAsync(ArrayList texts, String targetLanguage)](#translateAsync-java.util.ArrayList-java.lang.String-) | Translates a collection of source strings into the specified target language. |
### translateAsync(ArrayList texts, String targetLanguage) {#translateAsync-java.util.ArrayList-java.lang.String-}
```
public abstract Future translateAsync(ArrayList texts, String targetLanguage)
```


Translates a collection of source strings into the specified target language. The order of the returned strings matches the order of the input list.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| texts | java.util.ArrayList | A list of source strings to be translated. |
| targetLanguage | java.lang.String | The language code (e.g., "en", "fr") indicating the desired target language. |

**Returns:**
java.util.concurrent.Future - a Task that resolves to a list of translated strings.
