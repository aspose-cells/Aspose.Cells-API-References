---
title: "TextTabStopCollection Class"
linktitle: "TextTabStopCollection"
articleTitle: "TextTabStopCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.TextTabStopCollection class. Represents the list of all tab stops."
type: docs
weight: 7460
url: "/python-java/asposecells.api/texttabstopcollection/"
keywords: "TextTabStopCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## TextTabStopCollection class

Represents the list of all tab stops.

```python
class TextTabStopCollection : CollectionBase
```

## Constructors

| Name | Description |
| --- | --- |
| [TextTabStopCollection](#constructor)() | Initializes a new instance of the TextTabStopCollection class. |

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(int, float) | Adds a tab stop. |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [clear](../../asposecells.api/collectionbase/#clear)() | Removes all objects from the CollectionBase instance. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [get](#get)(int) | Gets TextTabStop by the index. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [removeAt](../../asposecells.api/collectionbase/#removeat)(int) | Removes the item at the specified index. |

### TextTabStopCollection() {#constructor}

Initializes a new instance of the TextTabStopCollection class.

### add(int, float) {#add}

Adds a tab stop.

```python
def add(self, tabAlignment : int, tabPosition : float) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| tabAlignment | int | TextTabAlignmentType. |
| tabPosition | float |  |

**Returns:** int

### get(int) {#get}

Gets TextTabStop by the index.

```python
def get(self, index : int) -> TextTabStop
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The index. |

**Returns:** [TextTabStop](../../../asposecells.api/texttabstop/)

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

