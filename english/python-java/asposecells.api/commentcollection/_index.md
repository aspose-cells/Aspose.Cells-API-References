---
title: "CommentCollection Class"
linktitle: "CommentCollection"
articleTitle: "CommentCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.CommentCollection class. Encapsulates a collection of Comment objects."
type: docs
weight: 1120
url: "/python-java/asposecells.api/commentcollection/"
keywords: "CommentCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## CommentCollection class

Encapsulates a collection of [Comment](../comment/) objects.

```python
class CommentCollection : CollectionBase
```

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(int, int) | Adds a comment to the collection. |
| [add](#add_1)(str) | Adds a comment to the collection. |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [addThreadedComment](#addthreadedcomment)(int, int, str, ThreadedCommentAuthor) | Adds a threaded comment. |
| [addThreadedComment](#addthreadedcomment_1)(str, str, ThreadedCommentAuthor) | Adds a threaded comment. |
| [clear](#clear)() | Removes all comments; |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [get](#get)(int) | Gets the Comment element at the specified index. |
| [get](#get_1)(str) | Gets the Comment element at the specified cell. |
| [get](#get_2)(int, int) | Gets the Comment element at the specified row index and column index. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [getThreadedComments](#getthreadedcomments)(int, int) | Gets the threaded comments by row and column index. |
| [getThreadedComments](#getthreadedcomments_1)(str) | Gets the threaded comments by cell name. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [removeAt](#removeat)(str) | Removes the comment of the specific cell. |
| [removeAt](#removeat_1)(int, int) | Removes the comment of the specific cell. |
| [removeAt](../../asposecells.api/collectionbase/#removeat)(int) | Removes the item at the specified index. |

### add(int, int) {#add}

Adds a comment to the collection.

```python
def add(self, row : int, column : int) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| row | int | Cell row index. |
| column | int | Cell column index. |

**Returns:** Comment object index.

### add(str) {#add_1}

Adds a comment to the collection.

```python
def add(self, cellName : str) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| cellName | str | Cell name. |

**Returns:** Comment object index.

### addThreadedComment(int, int, str, ThreadedCommentAuthor) {#addthreadedcomment}

Adds a threaded comment.

```python
def addThreadedComment(self, row : int, column : int, text : str, author : ThreadedCommentAuthor) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| row | int | Cell row index. |
| column | int | Cell column index. |
| text | str | The text of the comment |
| author | ThreadedCommentAuthor | The user of this threaded comment. |

**Returns:** ThreadedComment object index.

### addThreadedComment(str, str, ThreadedCommentAuthor) {#addthreadedcomment_1}

Adds a threaded comment.

```python
def addThreadedComment(self, cellName : str, text : str, author : ThreadedCommentAuthor) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| cellName | str | The name of the cell. |
| text | str | The text of the comment |
| author | ThreadedCommentAuthor | The user of this threaded comment. |

**Returns:** ThreadedComment object index.

### clear() {#clear}

Removes all comments;

```python
def clear(self) -> None
```

**Returns:** None

### get(int) {#get}

Gets the Comment element at the specified index.

```python
def get(self, index : int) -> Comment
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The zero based index of the element. |

**Returns:** The element at the specified index.

### get(str) {#get_1}

Gets the Comment element at the specified cell.

```python
def get(self, cellName : str) -> Comment
```

| Parameter | Type | Description |
| --- | --- | --- |
| cellName | str | Cell name. |

**Returns:** The element at the specified cell.

### get(int, int) {#get_2}

Gets the Comment element at the specified row index and column index.

```python
def get(self, row : int, column : int) -> Comment
```

| Parameter | Type | Description |
| --- | --- | --- |
| row | int | Row index. |
| column | int | Column index. |

**Returns:** The element at the specified cell.

### getThreadedComments(int, int) {#getthreadedcomments}

Gets the threaded comments by row and column index.

```python
def getThreadedComments(self, row : int, column : int) -> ThreadedCommentCollection
```

| Parameter | Type | Description |
| --- | --- | --- |
| row | int | The row index. |
| column | int | The column index. |

**Returns:** [ThreadedCommentCollection](../../../asposecells.api/threadedcommentcollection/)

### getThreadedComments(str) {#getthreadedcomments_1}

Gets the threaded comments by cell name.

```python
def getThreadedComments(self, cellName : str) -> ThreadedCommentCollection
```

| Parameter | Type | Description |
| --- | --- | --- |
| cellName | str | The name of the cell. |

**Returns:** [ThreadedCommentCollection](../../../asposecells.api/threadedcommentcollection/)

### removeAt(str) {#removeat}

Removes the comment of the specific cell.

```python
def removeAt(self, cellName : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| cellName | str | The name of cell which contains a comment. |

**Returns:** None

### removeAt(int, int) {#removeat_1}

Removes the comment of the specific cell.

```python
def removeAt(self, row : int, column : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| row | int | The row index. |
| column | int | the column index. |

**Returns:** None

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

