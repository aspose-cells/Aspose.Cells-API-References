---
title: "SmartTagCollection Class"
linktitle: "SmartTagCollection"
articleTitle: "SmartTagCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.SmartTagCollection class. Represents all smart tags in the cell."
type: docs
weight: 6770
url: "/python-java/asposecells.api/smarttagcollection/"
keywords: "SmartTagCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## SmartTagCollection class

Represents all smart tags in the cell.

```python
class SmartTagCollection : CollectionBase
```

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(str, str) | Adds a smart tag. |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [clear](../../asposecells.api/collectionbase/#clear)() | Removes all objects from the CollectionBase instance. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [get](#get)(int) | Gets a SmartTag object at the specific index |
| [getColumn](#getcolumn)() | Gets the column of the cell smart tags. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [getRow](#getrow)() | Gets the row of the cell smart tags. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [removeAt](../../asposecells.api/collectionbase/#removeat)(int) | Removes the item at the specified index. |

### add(str, str) {#add}

Adds a smart tag.

```python
def add(self, uri : str, name : str) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| uri | str | Specifies the namespace URI of the smart tag |
| name | str | Specifies the name of the smart tag. |

**Returns:** The index of smart tag in the list.

### get(int) {#get}

Gets a SmartTag object at the specific index

```python
def get(self, index : int) -> SmartTag
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The index. |

**Returns:** returns a SmartTag object.

### getColumn() {#getcolumn}

Gets the column of the cell smart tags.

```python
def getColumn(self) -> int
```

**Returns:** int

### getRow() {#getrow}

Gets the row of the cell smart tags.

```python
def getRow(self) -> int
```

**Returns:** int

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

