---
title: "LowCodeSplitOptions Class"
linktitle: "LowCodeSplitOptions"
articleTitle: "LowCodeSplitOptions"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.LowCodeSplitOptions class. Options for splitting spreadsheet."
type: docs
weight: 3990
url: "/python-java/asposecells.api/lowcodesplitoptions/"
keywords: "LowCodeSplitOptions, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## LowCodeSplitOptions class

Options for splitting spreadsheet.

```python
class LowCodeSplitOptions
```

## Constructors

| Name | Description |
| --- | --- |
| [LowCodeSplitOptions](#constructor)() | Initializes a new instance of the LowCodeSplitOptions class. |

## Methods

| Name | Description |
| --- | --- |
| [getLoadOptions](#getloadoptions)() | Load options for loading the spreadsheet that will be split. |
| [getSaveOptions](#getsaveoptions)() | Save options for saving the split parts. |
| [getSaveOptionsProvider](#getsaveoptionsprovider)() | Provider of save options for saving the split parts. |
| [setLoadOptions](#setloadoptions)(LowCodeLoadOptions) | Load options for loading the spreadsheet that will be split. |
| [setSaveOptions](#setsaveoptions)(LowCodeSaveOptions) | Save options for saving the split parts. |
| [setSaveOptionsProvider](#setsaveoptionsprovider)(AbstractLowCodeSaveOptionsProvider) | Provider of save options for saving the split parts. |

### LowCodeSplitOptions() {#constructor}

Initializes a new instance of the LowCodeSplitOptions class.

### getLoadOptions() {#getloadoptions}

Load options for loading the spreadsheet that will be split.

```python
def getLoadOptions(self) -> LowCodeLoadOptions
```

**Returns:** [LowCodeLoadOptions](../../../asposecells.api/lowcodeloadoptions/)

### getSaveOptions() {#getsaveoptions}

Save options for saving the split parts.

```python
def getSaveOptions(self) -> LowCodeSaveOptions
```

**Returns:** [LowCodeSaveOptions](../../../asposecells.api/lowcodesaveoptions/)

### getSaveOptionsProvider() {#getsaveoptionsprovider}

Provider of save options for saving the split parts.

```python
def getSaveOptionsProvider(self) -> AbstractLowCodeSaveOptionsProvider
```

**Returns:** [AbstractLowCodeSaveOptionsProvider](../../../asposecells.api/abstractlowcodesaveoptionsprovider/)

### setLoadOptions(LowCodeLoadOptions) {#setloadoptions}

Load options for loading the spreadsheet that will be split.

```python
def setLoadOptions(self, value : LowCodeLoadOptions) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | LowCodeLoadOptions |  |

**Returns:** None

### setSaveOptions(LowCodeSaveOptions) {#setsaveoptions}

Save options for saving the split parts.

```python
def setSaveOptions(self, value : LowCodeSaveOptions) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | LowCodeSaveOptions |  |

**Returns:** None

### setSaveOptionsProvider(AbstractLowCodeSaveOptionsProvider) {#setsaveoptionsprovider}

Provider of save options for saving the split parts.

```python
def setSaveOptionsProvider(self, value : AbstractLowCodeSaveOptionsProvider) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | AbstractLowCodeSaveOptionsProvider |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

