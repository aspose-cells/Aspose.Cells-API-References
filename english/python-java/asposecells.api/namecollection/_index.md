---
title: "NameCollection Class"
linktitle: "NameCollection"
articleTitle: "NameCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.NameCollection class. Represents a collection of all the Name objects in the spreadsheet."
type: docs
weight: 4330
url: "/python-java/asposecells.api/namecollection/"
keywords: "NameCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## NameCollection class

Represents a collection of all the [Name](../name/) objects in the spreadsheet.

```python
class NameCollection : CollectionBase
```

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(str) | Defines a new name. |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [clear](#clear)() | Remove all defined names which are not referenced by the formulas and data source. If the defined name is referred, we only set Name.ReferTo as null and hide them. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [filter](#filter)(int, int) | Gets all defined name by scope. |
| [get](#get)(int) | Gets the Name element at the specified index. |
| [get](#get_1)(str) | Gets the Name element with the specified name. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [remove](#remove)(list[str]) | Remove an array of name |
| [remove](#remove_1)(str) | Remove the name. |
| [removeAt](#removeat)(int) | Remove the name at the specific index. |
| [removeDuplicateNames](#removeduplicatenames)() | Remove the duplicate defined names |
| [sort](#sort)() | Sorts defined names. |

### add(str) {#add}

Defines a new name.

```python
def add(self, text : str) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| text | str | The text to use as the name. |

**Returns:** Name object index.

### clear() {#clear}

Remove all defined names which are not referenced by the formulas and data source. If the defined name is referred, we only set Name.ReferTo as null and hide them.

```python
def clear(self) -> None
```

**Returns:** None

### filter(int, int) {#filter}

Gets all defined name by scope.

```python
def filter(self, type : int, sheetIndex : int) -> list[Name]
```

| Parameter | Type | Description |
| --- | --- | --- |
| type | int | NameScopeType. The scope type. |
| sheetIndex | int |  |

**Returns:** list[Name]

### get(int) {#get}

Gets the Name element at the specified index.

```python
def get(self, index : int) -> Name
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The zero based index of the element. |

**Returns:** The element at the specified index.

### get(str) {#get_1}

Gets the Name element with the specified name.

```python
def get(self, text : str) -> Name
```

| Parameter | Type | Description |
| --- | --- | --- |
| text | str | Name text. |

**Returns:** The element with the specified name.

### remove(list[str]) {#remove}

Remove an array of name

```python
def remove(self, names : list[str]) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| names | list[str] | The names' text. |

**Returns:** None

### remove(str) {#remove_1}

Remove the name.

```python
def remove(self, text : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| text | str | The name text. |

**Returns:** None

### removeAt(int) {#removeat}

Remove the name at the specific index.

```python
def removeAt(self, index : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | index of the Name to be removed. |

**Returns:** None

### removeDuplicateNames() {#removeduplicatenames}

Remove the duplicate defined names

```python
def removeDuplicateNames(self) -> None
```

**Returns:** None

### sort() {#sort}

Sorts defined names.

```python
def sort(self) -> None
```

**Returns:** None

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

