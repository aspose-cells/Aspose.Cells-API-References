---
title: "CheckBoxCollection Class"
linktitle: "CheckBoxCollection"
articleTitle: "CheckBoxCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.CheckBoxCollection class. Represents a collection of CheckBox objects in a worksheet."
type: docs
weight: 970
url: "/python-java/asposecells.api/checkboxcollection/"
keywords: "CheckBoxCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## CheckBoxCollection class

Represents a collection of [CheckBox](../checkbox/) objects in a worksheet.

```python
class CheckBoxCollection : CollectionBase
```

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(int, int, int, int) | Adds a checkBox to the collection. |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [clear](../../asposecells.api/collectionbase/#clear)() | Removes all objects from the CollectionBase instance. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [get](#get)(int) | Gets the CheckBox element at the specified index. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [removeAt](../../asposecells.api/collectionbase/#removeat)(int) | Removes the item at the specified index. |

### add(int, int, int, int) {#add}

Adds a checkBox to the collection.

```python
def add(self, topRow : int, leftColumn : int, height : int, width : int) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| topRow | int | Upper left row index. |
| leftColumn | int | Upper left column index. |
| height | int | Height of checkBox, in unit of pixel. |
| width | int | Width of checkBox, in unit of pixel. |

**Returns:** CheckBox object index.

### get(int) {#get}

Gets the CheckBox element at the specified index.

```python
def get(self, index : int) -> CheckBox
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The zero based index of the element. |

**Returns:** The element at the specified index.

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

