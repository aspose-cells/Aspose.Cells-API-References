---
title: "TableStyle Class"
linktitle: "TableStyle"
articleTitle: "TableStyle"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.TableStyle class. Represents the style of the table."
type: docs
weight: 7160
url: "/python-java/asposecells.api/tablestyle/"
keywords: "TableStyle, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## TableStyle class

Represents the style of the table.

```python
class TableStyle
```

## Methods

| Name | Description |
| --- | --- |
| [create](#create)(str, WorksheetCollection) | Creates an empty table/pivot table style. |
| [getName](#getname)() | Gets the name of table style. |
| [getTableStyleElements](#gettablestyleelements)() | Gets all elements of the table style. |

### create(str, WorksheetCollection) {#create}

Creates an empty table/pivot table style.

```python
def create(self, name : str, sheets : WorksheetCollection) -> TableStyle
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str | The name of table. |
| sheets | WorksheetCollection | The WorksheetCollection |

**Returns:** [TableStyle](../../../asposecells.api/tablestyle/)

### getName() {#getname}

Gets the name of table style.

```python
def getName(self) -> str
```

**Returns:** str

### getTableStyleElements() {#gettablestyleelements}

Gets all elements of the table style.

```python
def getTableStyleElements(self) -> TableStyleElementCollection
```

**Returns:** [TableStyleElementCollection](../../../asposecells.api/tablestyleelementcollection/)

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

