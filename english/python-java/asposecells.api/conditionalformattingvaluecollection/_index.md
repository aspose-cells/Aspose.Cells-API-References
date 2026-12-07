---
title: "ConditionalFormattingValueCollection Class"
linktitle: "ConditionalFormattingValueCollection"
articleTitle: "ConditionalFormattingValueCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.ConditionalFormattingValueCollection class. Describes a collection of CFValueObject. Use only for icon sets."
type: docs
weight: 1200
url: "/python-java/asposecells.api/conditionalformattingvaluecollection/"
keywords: "ConditionalFormattingValueCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## ConditionalFormattingValueCollection class

Describes a collection of CFValueObject. Use only for icon sets.

```python
class ConditionalFormattingValueCollection : CollectionBase
```

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(int, str) | Adds ConditionalFormattingValue object. |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [clear](../../asposecells.api/collectionbase/#clear)() | Removes all objects from the CollectionBase instance. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [get](#get)(int) | Get the CFValueObject element at the specified index. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [removeAt](../../asposecells.api/collectionbase/#removeat)(int) | Removes the item at the specified index. |

### add(int, str) {#add}

Adds ConditionalFormattingValue object.

```python
def add(self, type : int, value : str) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| type | int | FormatConditionValueType. The value type. |
| value | str | The value. |

**Returns:** Returns the index of new object in the list.

### get(int) {#get}

Get the CFValueObject element at the specified index.

```python
def get(self, index : int) -> ConditionalFormattingValue
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The zero based index of the element. |

**Returns:** The element at the specified index.

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

