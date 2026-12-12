---
title: "ConditionalFormattingIconCollection Class"
linktitle: "ConditionalFormattingIconCollection"
articleTitle: "ConditionalFormattingIconCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.ConditionalFormattingIconCollection class. Represents a collection of ConditionalFormattingIcon objects."
type: docs
weight: 1170
url: "/python-java/asposecells.api/conditionalformattingiconcollection/"
keywords: "ConditionalFormattingIconCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## ConditionalFormattingIconCollection class

Represents  a collection of [ConditionalFormattingIcon](../conditionalformattingicon/) objects.

```python
class ConditionalFormattingIconCollection : CollectionBase
```

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(int, int) | Adds ConditionalFormattingIcon object. |
| [add](#add_1)(ConditionalFormattingIcon) | :deprecated: Use ConditionalFormattingIconCollection.Add(IconSetType, int) method instead. |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [clear](../../asposecells.api/collectionbase/#clear)() | Removes all objects from the CollectionBase instance. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [get](#get)(int) | Gets the ConditionalFormattingIcon element at the specified index. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [removeAt](../../asposecells.api/collectionbase/#removeat)(int) | Removes the item at the specified index. |

### add(int, int) {#add}

Adds ConditionalFormattingIcon object.

```python
def add(self, type : int, index : int) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| type | int | IconSetType. The value type. |
| index | int | The Index. |

**Returns:** Returns the index of new object in the list.

### add(ConditionalFormattingIcon) {#add_1}

:deprecated: Use ConditionalFormattingIconCollection.Add(IconSetType, int) method instead.

```python
def add(self, cficon : ConditionalFormattingIcon) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| cficon | ConditionalFormattingIcon |  |

**Returns:** int

### get(int) {#get}

Gets the ConditionalFormattingIcon element at the specified index.

```python
def get(self, index : int) -> ConditionalFormattingIcon
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The zero based index of the element. |

**Returns:** The element at the specified index.

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

