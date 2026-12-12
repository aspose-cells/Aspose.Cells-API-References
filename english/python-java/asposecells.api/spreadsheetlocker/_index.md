---
title: "SpreadsheetLocker Class"
linktitle: "SpreadsheetLocker"
articleTitle: "SpreadsheetLocker"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.SpreadsheetLocker class. Low code api to lock spreadsheet file."
type: docs
weight: 6970
url: "/python-java/asposecells.api/spreadsheetlocker/"
keywords: "SpreadsheetLocker, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## SpreadsheetLocker class

Low code api to lock spreadsheet file.

```python
class SpreadsheetLocker
```

## Methods

| Name | Description |
| --- | --- |
| [process](#process)(str, str, str, str) | Locks spreadsheet file with specified settings. |
| [process](#process_1)(LowCodeLoadOptions, LowCodeSaveOptions, str, str) | Locks spreadsheet file with specified settings. |
| [process](#process_2)(LowCodeLoadOptions, LowCodeSaveOptions, str, str, str, int) | Locks spreadsheet file with specified settings. |
| [process](#process_3)(LowCodeLoadOptions, LowCodeSaveOptions, AbstractLowCodeProtectionProvider) | Locks spreadsheet file with specified settings. |

### process(str, str, str, str) {#process}

Locks spreadsheet file with specified settings.

```python
def process(self, templateFile : str, resultFile : str, openPassword : str, writePassword : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| templateFile | str | The template file to be locked |
| resultFile | str | The resultant file |
| openPassword | str | Password for file encryption |
| writePassword | str | Password for protection of modifying spreadsheet |

**Returns:** None

### process(LowCodeLoadOptions, LowCodeSaveOptions, str, str) {#process_1}

Locks spreadsheet file with specified settings.

```python
def process(self, loadOptions : LowCodeLoadOptions, saveOptions : LowCodeSaveOptions, openPassword : str, writePassword : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| loadOptions | LowCodeLoadOptions | Options for input and loading |
| saveOptions | LowCodeSaveOptions | Options for output and saving |
| openPassword | str | Password for file encryption |
| writePassword | str | Password for protection of modifying spreadsheet |

**Returns:** None

### process(LowCodeLoadOptions, LowCodeSaveOptions, str, str, str, int) {#process_2}

Locks spreadsheet file with specified settings.

```python
def process(self, loadOptions : LowCodeLoadOptions, saveOptions : LowCodeSaveOptions, openPassword : str, writePassword : str, workbookPassword : str, workbookType : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| loadOptions | LowCodeLoadOptions | Options for input and loading |
| saveOptions | LowCodeSaveOptions | Options for output and saving |
| openPassword | str | Password for file encryption |
| writePassword | str | Password for protection of modifying spreadsheet |
| workbookPassword | str | Password for protection of the workbook |
| workbookType | int | ProtectionType. Protection type to protect the workbook |

**Returns:** None

### process(LowCodeLoadOptions, LowCodeSaveOptions, AbstractLowCodeProtectionProvider) {#process_3}

Locks spreadsheet file with specified settings.

```python
def process(self, loadOptions : LowCodeLoadOptions, saveOptions : LowCodeSaveOptions, provider : AbstractLowCodeProtectionProvider) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| loadOptions | LowCodeLoadOptions | Options for input and loading |
| saveOptions | LowCodeSaveOptions | Options for output and saving |
| provider | AbstractLowCodeProtectionProvider | Implementation to provide protections settings |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

