---
title: "ListObjectCollection Class"
linktitle: "ListObjectCollection"
articleTitle: "ListObjectCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.ListObjectCollection class. Represents a collection of ListObject objects in the worksheet."
type: docs
weight: 3830
url: "/python-java/asposecells.api/listobjectcollection/"
keywords: "ListObjectCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## ListObjectCollection class

Represents a collection of [ListObject](../listobject/) objects in the worksheet.

```python
class ListObjectCollection : CollectionBase
```

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(int, int, int, int, bool) | Adds a ListObject to the worksheet. |
| [add](#add_1)(str, str, bool) | Adds a ListObject to the worksheet. |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [clear](../../asposecells.api/collectionbase/#clear)() | Removes all objects from the CollectionBase instance. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [get](#get)(int) | Gets the ListObject by index. |
| [get](#get_1)(str) | Gets the ListObject by specified name. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [removeAt](#removeat)(int) | Remove ListObject by index. |
| [updateColumnName](#updatecolumnname)() | Update all column name of the tables. |

### add(int, int, int, int, bool) {#add}

Adds a ListObject to the worksheet.

```python
def add(self, startRow : int, startColumn : int, endRow : int, endColumn : int, hasHeaders : bool) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| startRow | int | The start row of the list range. |
| startColumn | int | The start row of the list range. |
| endRow | int | The start row of the list range. |
| endColumn | int | The start row of the list range. |
| hasHeaders | bool | Whether the range has headers. |

**Returns:** The index of the new ListObject

### add(str, str, bool) {#add_1}

Adds a ListObject to the worksheet.

```python
def add(self, startCell : str, endCell : str, hasHeaders : bool) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| startCell | str | The start cell of the list range. |
| endCell | str | The end cell of the list range. |
| hasHeaders | bool | Whether the range has headers. |

**Returns:** The index of the new ListObject

### get(int) {#get}

Gets the ListObject by index.

```python
def get(self, index : int) -> ListObject
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The index. |

**Returns:** The ListObject

### get(str) {#get_1}

Gets the ListObject by specified name.

```python
def get(self, tableName : str) -> ListObject
```

| Parameter | Type | Description |
| --- | --- | --- |
| tableName | str | ListObject name. |

**Returns:** The ListObject

### removeAt(int) {#removeat}

Remove ListObject by index.

```python
def removeAt(self, index : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The index. |

**Returns:** None

### updateColumnName() {#updatecolumnname}

Update all column name of the tables.

```python
def updateColumnName(self) -> None
```

**Returns:** None

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

