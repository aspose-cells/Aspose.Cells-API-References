---
title: "PivotConditionalFormatCollection Class"
linktitle: "PivotConditionalFormatCollection"
articleTitle: "PivotConditionalFormatCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.PivotConditionalFormatCollection class. Represents all conditional formats of pivot table."
type: docs
weight: 5010
url: "/python-java/asposecells.api/pivotconditionalformatcollection/"
keywords: "PivotConditionalFormatCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## PivotConditionalFormatCollection class

Represents all conditional formats of pivot table.

```python
class PivotConditionalFormatCollection : CollectionBase
```

## Methods

| Name | Description |
| --- | --- |
| [add](#add)() | Adds a pivot FormatCondition to the collection. |
| [add](#add_1)(int, int, int) | Applies the conditional format to range which must in data region. |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [clear](../../asposecells.api/collectionbase/#clear)() | Removes all objects from the CollectionBase instance. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [get](#get)(int) | Gets the pivot FormatCondition object at the specific index. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [removeAt](../../asposecells.api/collectionbase/#removeat)(int) | Removes the item at the specified index. |

### add() {#add}

Adds a pivot FormatCondition to the collection.

```python
def add(self) -> int
```

**Returns:** int

### add(int, int, int) {#add_1}

Applies the conditional format to range which must in data region.

```python
def add(self, row : int, column : int, scope : int) -> PivotConditionalFormat
```

| Parameter | Type | Description |
| --- | --- | --- |
| row | int | The selected row. |
| column | int | The selected column. |
| scope | int | PivotConditionFormatScopeType. The scope |

**Returns:** Returens PivotConditionalFormat.

### get(int) {#get}

Gets the pivot FormatCondition object at the specific index.

```python
def get(self, index : int) -> PivotConditionalFormat
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |

**Returns:** [PivotConditionalFormat](../../../asposecells.api/pivotconditionalformat/)

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

