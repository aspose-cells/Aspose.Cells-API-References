---
title: "ConditionalFormattingCollection Class"
linktitle: "ConditionalFormattingCollection"
articleTitle: "ConditionalFormattingCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.ConditionalFormattingCollection class. Encapsulates a collection of FormatCondition objects."
type: docs
weight: 1150
url: "/python-java/asposecells.api/conditionalformattingcollection/"
keywords: "ConditionalFormattingCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## ConditionalFormattingCollection class

Encapsulates a collection of [FormatCondition](../formatcondition/) objects.

```python
class ConditionalFormattingCollection : CollectionBase
```

## Methods

| Name | Description |
| --- | --- |
| [add](#add)() | Adds a FormatConditions to the collection. |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [clear](../../asposecells.api/collectionbase/#clear)() | Removes all objects from the CollectionBase instance. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [copy](#copy)(ConditionalFormattingCollection) | Copies conditional formatting. |
| [get](#get)(int) | Gets the FormatConditions element at the specified index. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [removeArea](#removearea)(int, int, int, int) | Remove all conditional formatting in the range. |
| [removeAt](../../asposecells.api/collectionbase/#removeat)(int) | Removes the item at the specified index. |

### add() {#add}

Adds a FormatConditions to the collection.

```python
def add(self) -> int
```

**Returns:** int

### copy(ConditionalFormattingCollection) {#copy}

Copies conditional formatting.

```python
def copy(self, cfs : ConditionalFormattingCollection) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| cfs | ConditionalFormattingCollection | The conditional formatting |

**Returns:** None

### get(int) {#get}

Gets the FormatConditions element at the specified index.

```python
def get(self, index : int) -> FormatConditionCollection
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The zero based index of the element. |

**Returns:** [FormatConditionCollection](../../../asposecells.api/formatconditioncollection/)

### removeArea(int, int, int, int) {#removearea}

Remove all conditional formatting in the range.

```python
def removeArea(self, startRow : int, startColumn : int, totalRows : int, totalColumns : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| startRow | int | The start row of the range. |
| startColumn | int | The start column of the range. |
| totalRows | int | The number of rows of the range. |
| totalColumns | int | The number of columns of the range. |

**Returns:** None

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

