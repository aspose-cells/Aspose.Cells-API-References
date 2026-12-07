---
title: "CollectionBase Class"
linktitle: "CollectionBase"
articleTitle: "CollectionBase"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.CollectionBase class. Provides the abstract base class for a strongly typed collection."
type: docs
weight: 990
url: "/python-java/asposecells.api/collectionbase/"
keywords: "CollectionBase, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## CollectionBase class

Provides the abstract base class for a strongly typed collection.

```python
class CollectionBase
```

## Constructors

| Name | Description |
| --- | --- |
| [CollectionBase](#constructor)() | Initializes a new instance of the CollectionBase class. |
| [CollectionBase](#constructor_1)(int) | Initializes a new instance of the CollectionBase class. |

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(Any) | Adds an item to the CollectionBase instance. |
| [clear](#clear)() | Removes all objects from the CollectionBase instance. |
| [contains](#contains)(Any) | Return whether instance contains this object |
| [get](#get)(int) | Get an item at specified position. |
| [getCount](#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [indexOf](#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [removeAt](#removeat)(int) | Removes the item at the specified index. |

### CollectionBase() {#constructor}

Initializes a new instance of the CollectionBase class.

### CollectionBase(int) {#constructor_1}

Initializes a new instance of the CollectionBase class.

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### add(Any) {#add}

Adds an item to the CollectionBase instance.

```python
def add(self, o : Any) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| o | Any | The Object to add to the CollectionBase instance. |

**Returns:** The position into which the new element was inserted.

### clear() {#clear}

Removes all objects from the CollectionBase instance.

```python
def clear(self) -> None
```

**Returns:** None

### contains(Any) {#contains}

Return whether instance contains this object

```python
def contains(self, o : Any) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| o | Any | test object |

**Returns:** Whether instance contains this object

### get(int) {#get}

Get an item at specified position.

```python
def get(self, index : int) -> Any
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | Specified position index. |

**Returns:** The item at specified position.

### getCount() {#getcount}

Gets the number of elements contained in the CollectionBase instance.

```python
def getCount(self) -> int
```

**Returns:** int

### indexOf(Any) {#indexof}

Determines the index of a specific item in the CollectionBase instance.

```python
def indexOf(self, o : Any) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| o | Any | Determines the index of a specific item in the CollectionBase instance. |

**Returns:** The index of value if found in the list; otherwise, -1.

### iterator() {#iterator}

Returns an enumerator that iterates through the CollectionBase instance.

```python
def iterator(self) -> Iterator
```

**Returns:** [Iterator](https://docs.oracle.com/javase/8/docs/api/java/util/Iterator.html)

### removeAt(int) {#removeat}

Removes the item at the specified index.

```python
def removeAt(self, index : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The zero-based index of the item to remove. |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

