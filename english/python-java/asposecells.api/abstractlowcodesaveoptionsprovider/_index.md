---
title: "AbstractLowCodeSaveOptionsProvider Class"
linktitle: "AbstractLowCodeSaveOptionsProvider"
articleTitle: "AbstractLowCodeSaveOptionsProvider"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.AbstractLowCodeSaveOptionsProvider class. Implementation to provide multiple save options for processes that require multiple outputs. For ex..."
type: docs
weight: 100
url: "/python-java/asposecells.api/abstractlowcodesaveoptionsprovider/"
keywords: "AbstractLowCodeSaveOptionsProvider, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## AbstractLowCodeSaveOptionsProvider class

Implementation to provide multiple save options for processes that require multiple outputs. For example, [SpreadsheetSplitter](../spreadsheetsplitter/) feature requires multiple destinations to save the split files.

```python
class AbstractLowCodeSaveOptionsProvider
```

## Constructors

| Name | Description |
| --- | --- |
| [AbstractLowCodeSaveOptionsProvider](#constructor)() | Initializes a new instance of the AbstractLowCodeSaveOptionsProvider class. |

## Methods

| Name | Description |
| --- | --- |
| [finish](#finish)(LowCodeSaveOptions) | Releases resources after processing currently split part. |
| [getSaveOptions](#getsaveoptions)(SplitPartInfo) | Gets the save options from which to get the output settings for currently split part. Returning null denotes to skip given part. |

### AbstractLowCodeSaveOptionsProvider() {#constructor}

Initializes a new instance of the AbstractLowCodeSaveOptionsProvider class.

### finish(LowCodeSaveOptions) {#finish}

Releases resources after processing currently split part.

```python
def finish(self, part : LowCodeSaveOptions) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| part | LowCodeSaveOptions | the save options used for currently split part. |

**Returns:** None

### getSaveOptions(SplitPartInfo) {#getsaveoptions}

Gets the save options from which to get the output settings for currently split part. Returning null denotes to skip given part.

```python
def getSaveOptions(self, part : SplitPartInfo) -> LowCodeSaveOptions
```

| Parameter | Type | Description |
| --- | --- | --- |
| part | SplitPartInfo |  |

**Returns:** [LowCodeSaveOptions](../../../asposecells.api/lowcodesaveoptions/)

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

