---
title: "ThreadedCommentCollection Class"
linktitle: "ThreadedCommentCollection"
articleTitle: "ThreadedCommentCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.ThreadedCommentCollection class. Represents the list of threaded comments."
type: docs
weight: 7550
url: "/python-java/asposecells.api/threadedcommentcollection/"
keywords: "ThreadedCommentCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## ThreadedCommentCollection class

Represents the list of threaded comments.

```python
class ThreadedCommentCollection : CollectionBase
```

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(str, ThreadedCommentAuthor) | Adds a threaded comment. |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [clear](../../asposecells.api/collectionbase/#clear)() | Removes all objects from the CollectionBase instance. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [get](#get)(int) | Gets the threaded comment by the specific index. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [removeAt](../../asposecells.api/collectionbase/#removeat)(int) | Removes the item at the specified index. |

### add(str, ThreadedCommentAuthor) {#add}

Adds a threaded comment.

```python
def add(self, text : str, author : ThreadedCommentAuthor) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| text | str | The text of the threaded comment. |
| author | ThreadedCommentAuthor | The author of the threaded comment |

**Returns:** int

### get(int) {#get}

Gets the threaded comment by the specific index.

```python
def get(self, index : int) -> ThreadedComment
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The index |

**Returns:** [ThreadedComment](../../../asposecells.api/threadedcomment/)

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

