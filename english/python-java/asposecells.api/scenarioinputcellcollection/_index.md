---
title: "ScenarioInputCellCollection Class"
linktitle: "ScenarioInputCellCollection"
articleTitle: "ScenarioInputCellCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.ScenarioInputCellCollection class. Represents the list of the scenario's input cells."
type: docs
weight: 6240
url: "/python-java/asposecells.api/scenarioinputcellcollection/"
keywords: "ScenarioInputCellCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## ScenarioInputCellCollection class

Represents the list of the scenario's input cells.

```python
class ScenarioInputCellCollection : CollectionBase
```

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(int, int, str) | Adds an input cell. |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [clear](../../asposecells.api/collectionbase/#clear)() | Removes all objects from the CollectionBase instance. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [get](#get)(int) | Gets ScenarioInputCell by index in the list. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [removeAt](../../asposecells.api/collectionbase/#removeat)(int) | Removes the item at the specified index. |

### add(int, int, str) {#add}

Adds an input cell.

```python
def add(self, row : int, column : int, value : str) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| row | int | The row index of input cell. |
| column | int | The column index of input cell. |
| value | str | The value of input cell. |

**Returns:** int

### get(int) {#get}

Gets ScenarioInputCell by index in the list.

```python
def get(self, index : int) -> ScenarioInputCell
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The specific index in the list |

**Returns:** The ScenarioInputCell object

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

