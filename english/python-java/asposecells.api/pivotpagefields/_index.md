---
title: "PivotPageFields Class"
linktitle: "PivotPageFields"
articleTitle: "PivotPageFields"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.PivotPageFields class. Represents the pivot page items if the pivot table data source is consolidation ranges. It only can contain up to 4 it..."
type: docs
weight: 5310
url: "/python-java/asposecells.api/pivotpagefields/"
keywords: "PivotPageFields, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## PivotPageFields class

Represents the pivot page items if the pivot table data source is consolidation ranges. It only can contain up to 4 items.

```python
class PivotPageFields
```

## Constructors

| Name | Description |
| --- | --- |
| [PivotPageFields](#constructor)() | Initializes a new instance of the PivotPageFields class. |

## Methods

| Name | Description |
| --- | --- |
| [addIdentify](#addidentify)(int, list[int]) | Sets which item label in each page field to use to identify the data range. The pageItemIndex.Length must be equal to PageFieldCount, so please add the page field first. |
| [addPageField](#addpagefield)(list[str]) | Adds a page field. |
| [getPageFieldCount](#getpagefieldcount)() | Gets the number of page fields. |

### PivotPageFields() {#constructor}

Initializes a new instance of the PivotPageFields class.

### addIdentify(int, list[int]) {#addidentify}

Sets which item label in each page field to use to identify the data range. The pageItemIndex.Length must be equal to PageFieldCount, so please add the page field first.

```python
def addIdentify(self, rangeIndex : int, pageItemIndex : list[int]) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| rangeIndex | int | The consolidation data range index. |
| pageItemIndex | list[int] | The page item index in the each page field. |

**Returns:** None

### addPageField(list[str]) {#addpagefield}

Adds a page field.

```python
def addPageField(self, pageItems : list[str]) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| pageItems | list[str] | Page field item label |

**Returns:** None

### getPageFieldCount() {#getpagefieldcount}

Gets the number of page fields.

```python
def getPageFieldCount(self) -> int
```

**Returns:** int

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

