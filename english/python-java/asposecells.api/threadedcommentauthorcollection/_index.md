---
title: "ThreadedCommentAuthorCollection Class"
linktitle: "ThreadedCommentAuthorCollection"
articleTitle: "ThreadedCommentAuthorCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.ThreadedCommentAuthorCollection class. Represents all persons."
type: docs
weight: 7540
url: "/python-java/asposecells.api/threadedcommentauthorcollection/"
keywords: "ThreadedCommentAuthorCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## ThreadedCommentAuthorCollection class

Represents all persons.

```python
class ThreadedCommentAuthorCollection : CollectionBase
```

## Constructors

| Name | Description |
| --- | --- |
| [ThreadedCommentAuthorCollection](#constructor)() | Initializes a new instance of the ThreadedCommentAuthorCollection class. |

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(str, str, str) | Adds one thread comment person. |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [clear](../../asposecells.api/collectionbase/#clear)() | Removes all objects from the CollectionBase instance. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [get](#get)(int) | Gets the person who create threaded comments. |
| [get](#get_1)(str) | Gets the person who create threaded comments. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [getCurrentPerson](#getcurrentperson)() | Gets the current user. |
| [indexOf](#indexof)(ThreadedCommentAuthor) | Gets the index of ThreadedCommentAuthor object |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [removeAt](../../asposecells.api/collectionbase/#removeat)(int) | Removes the item at the specified index. |
| [setCurrentPerson](#setcurrentperson)(ThreadedCommentAuthor) | Sets the current user. |

### ThreadedCommentAuthorCollection() {#constructor}

Initializes a new instance of the ThreadedCommentAuthorCollection class.

### add(str, str, str) {#add}

Adds one thread comment person.

```python
def add(self, name : str, userId : str, providerId : str) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str | The name of the person. |
| userId | str |  |
| providerId | str | The id of the provider |

**Returns:** int

### get(int) {#get}

Gets the person who create threaded comments.

```python
def get(self, index : int) -> ThreadedCommentAuthor
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The index |

**Returns:** [ThreadedCommentAuthor](../../../asposecells.api/threadedcommentauthor/)

### get(str) {#get_1}

Gets the person who create threaded comments.

```python
def get(self, name : str) -> ThreadedCommentAuthor
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str | The name of the author. |

**Returns:** [ThreadedCommentAuthor](../../../asposecells.api/threadedcommentauthor/)

### getCurrentPerson() {#getcurrentperson}

Gets the current user.

```python
def getCurrentPerson(self) -> ThreadedCommentAuthor
```

**Returns:** [ThreadedCommentAuthor](../../../asposecells.api/threadedcommentauthor/)

### indexOf(ThreadedCommentAuthor) {#indexof}

Gets the index of ThreadedCommentAuthor object

```python
def indexOf(self, author : ThreadedCommentAuthor) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| author | ThreadedCommentAuthor | The ThreadedCommentAuthor object |

**Returns:** The index in the ThreadedCommentAuthor collection

### setCurrentPerson(ThreadedCommentAuthor) {#setcurrentperson}

Sets the current user.

```python
def setCurrentPerson(self, value : ThreadedCommentAuthor) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | ThreadedCommentAuthor |  |

**Returns:** None

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

