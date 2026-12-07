---
title: "OleObjectCollection Class"
linktitle: "OleObjectCollection"
articleTitle: "OleObjectCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.OleObjectCollection class. Represents embedded OLE objects."
type: docs
weight: 4540
url: "/python-java/asposecells.api/oleobjectcollection/"
keywords: "OleObjectCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## OleObjectCollection class

Represents embedded OLE objects.

```python
class OleObjectCollection : CollectionBase
```

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(int, int, int, int, list[int]) | Adds an OleObject to the collection. |
| [add](#add_1)(int, int, int, int, list[int], str) | Adds a linked OleObject to the collection. |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [clear](#clear)() | Remove all embedded OLE objects. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [get](#get)(int) | Gets the OleObject element at the specified index. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [removeAt](#removeat)(int) | Removes the element at the specified index. |

### add(int, int, int, int, list[int]) {#add}

Adds an OleObject to the collection.

```python
def add(self, topRow : int, leftColumn : int, height : int, width : int, imageData : list[int]) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| topRow | int | Upper left row index. |
| leftColumn | int | Upper left column index. |
| height | int | Height of oleObject, in unit of pixel. |
| width | int | Width of oleObject, in unit of pixel. |
| imageData | list[int] | Image of ole object as byte array. |

**Returns:** OleObject object index.

### add(int, int, int, int, list[int], str) {#add_1}

Adds a linked OleObject to the collection.

```python
def add(self, topRow : int, leftColumn : int, height : int, width : int, imageData : list[int], linkedFile : str) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| topRow | int | Upper left row index. |
| leftColumn | int | Upper left column index. |
| height | int | Height of oleObject, in unit of pixel. |
| width | int | Width of oleObject, in unit of pixel. |
| imageData | list[int] | Image of ole object as byte array. |
| linkedFile | str |  |

**Returns:** OleObject object index.

### clear() {#clear}

Remove all embedded OLE objects.

```python
def clear(self) -> None
```

**Returns:** None

### get(int) {#get}

Gets the OleObject element at the specified index.

```python
def get(self, index : int) -> OleObject
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The zero based index of the element. |

**Returns:** The element at the specified index.

### removeAt(int) {#removeat}

Removes the element at the specified index.

```python
def removeAt(self, index : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The specified index. |

**Returns:** None

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

