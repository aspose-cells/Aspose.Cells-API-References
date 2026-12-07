---
title: "PowerQueryFormulaCollection Class"
linktitle: "PowerQueryFormulaCollection"
articleTitle: "PowerQueryFormulaCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.PowerQueryFormulaCollection class. Represents all power query formulas in the mashup data."
type: docs
weight: 5520
url: "/python-java/asposecells.api/powerqueryformulacollection/"
keywords: "PowerQueryFormulaCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## PowerQueryFormulaCollection class

Represents all power query formulas in the mashup data.

```python
class PowerQueryFormulaCollection : CollectionBase
```

## Methods

| Name | Description |
| --- | --- |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [clear](../../asposecells.api/collectionbase/#clear)() | Removes all objects from the CollectionBase instance. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [get](#get)(int) | Gets PowerQueryFormula by the index in the list. |
| [get](#get_1)(str) | Gets PowerQueryFormula by the name of the power query formula. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [removeAt](../../asposecells.api/collectionbase/#removeat)(int) | Removes the item at the specified index. |
| [removeBy](#removeby)(str) | Remove power query formula by name. |

### get(int) {#get}

Gets PowerQueryFormula by the index in the list.

```python
def get(self, index : int) -> PowerQueryFormula
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The index. |

**Returns:** [PowerQueryFormula](../../../asposecells.api/powerqueryformula/)

### get(str) {#get_1}

Gets PowerQueryFormula by the name of the power query formula.

```python
def get(self, name : str) -> PowerQueryFormula
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str | The name of the item. |

**Returns:** [PowerQueryFormula](../../../asposecells.api/powerqueryformula/)

### removeBy(str) {#removeby}

Remove power query formula by name.

```python
def removeBy(self, name : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str | The name of power query formula. |

**Returns:** None

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

