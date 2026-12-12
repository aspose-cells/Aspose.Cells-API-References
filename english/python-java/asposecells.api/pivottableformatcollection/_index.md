---
title: "PivotTableFormatCollection Class"
linktitle: "PivotTableFormatCollection"
articleTitle: "PivotTableFormatCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.PivotTableFormatCollection class. Represents the collection of formats applied to PivotTable."
type: docs
weight: 5410
url: "/python-java/asposecells.api/pivottableformatcollection/"
keywords: "PivotTableFormatCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## PivotTableFormatCollection class

Represents the collection of formats applied to [PivotTable](../pivottable/).

```python
class PivotTableFormatCollection : CollectionBase
```

## Methods

| Name | Description |
| --- | --- |
| [add](#add)() | Add a PivotTableFormat. |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [clear](../../asposecells.api/collectionbase/#clear)() | Removes all objects from the CollectionBase instance. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [format](#format)(int, int, Style) | Formats the cell in the pivottable area |
| [format](#format_1)(PivotArea, Style) | Formats selected area of the PivotTable. |
| [format](#format_2)(CellArea, Style) | Formats selected area of the PivotTable. |
| [formatArea](#formatarea)(int, int, int, int, bool, bool, Style) | Formats selected area. |
| [get](#get)(int) | Gets the format by the index. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [removeAt](../../asposecells.api/collectionbase/#removeat)(int) | Removes the item at the specified index. |

### add() {#add}

Add a PivotTableFormat.

```python
def add(self) -> int
```

**Returns:** int

### format(int, int, Style) {#format}

Formats the cell in the pivottable area

```python
def format(self, row : int, column : int, style : Style) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| row | int | Row Index of the cell |
| column | int | Column index of the cell |
| style | Style | Style which is to format the cell |

**Returns:** None

### format(PivotArea, Style) {#format_1}

Formats selected area of the PivotTable.

```python
def format(self, pivotArea : PivotArea, style : Style) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| pivotArea | PivotArea | The selected pivot view area. |
| style | Style | The formatted setting. |

**Returns:** None

### format(CellArea, Style) {#format_2}

Formats selected area of the PivotTable.

```python
def format(self, ca : CellArea, style : Style) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| ca | CellArea | The range of the cells. |
| style | Style | The style |

**Returns:** None

### formatArea(int, int, int, int, bool, bool, Style) {#formatarea}

Formats selected area.

```python
def formatArea(self, axisType : int, fieldPosition : int, subtotalType : int, selectionType : int, isGrandRow : bool, isGrandColumn : bool, style : Style) -> PivotTableFormat
```

| Parameter | Type | Description |
| --- | --- | --- |
| axisType | int | PivotFieldType. The region of the PivotTable to which this rule applies. |
| fieldPosition | int | Position of the field within the axis to which this rule applies. |
| subtotalType | int | PivotFieldSubtotalType. The subtotal filter type of the pivot field |
| selectionType | int | PivotTableSelectionType. Indicates how to select data. |
| isGrandRow | bool | Indicates whether selecting grand total rows. |
| isGrandColumn | bool | Indicates whether selecting grand total columns. |
| style | Style | The style which appies to the area of the pivot table. |

**Returns:** [PivotTableFormat](../../../asposecells.api/pivottableformat/)

### get(int) {#get}

Gets the format by the index.

```python
def get(self, index : int) -> PivotTableFormat
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The index. |

**Returns:** [PivotTableFormat](../../../asposecells.api/pivottableformat/)

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

