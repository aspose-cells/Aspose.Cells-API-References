---
title: "SplitPartInfo Class"
linktitle: "SplitPartInfo"
articleTitle: "SplitPartInfo"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.SplitPartInfo class. Represents the information of one input/output for multiple inputs/outputs, such as current page to be rendered when con..."
type: docs
weight: 6950
url: "/python-java/asposecells.api/splitpartinfo/"
keywords: "SplitPartInfo, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## SplitPartInfo class

Represents the information of one input/output for multiple inputs/outputs, such as current page to be rendered when converting spreadsheet to image.

```python
class SplitPartInfo
```

## Methods

| Name | Description |
| --- | --- |
| [getPartIndex](#getpartindex)() | Index of current part in sequence(0 based). -1 means there are no multiple parts so the result is single. |
| [getSheetIndex](#getsheetindex)() | Index of the sheet where current part is in. -1 denotes there is only one sheet. |
| [getSheetName](#getsheetname)() | Name of the sheet where current part is in. |

### getPartIndex() {#getpartindex}

Index of current part in sequence(0 based). -1 means there are no multiple parts so the result is single.

```python
def getPartIndex(self) -> int
```

**Returns:** int

### getSheetIndex() {#getsheetindex}

Index of the sheet where current part is in. -1 denotes there is only one sheet.

```python
def getSheetIndex(self) -> int
```

**Returns:** int

### getSheetName() {#getsheetname}

Name of the sheet where current part is in.

```python
def getSheetName(self) -> str
```

**Returns:** str

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

