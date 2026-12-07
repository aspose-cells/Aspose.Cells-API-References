---
title: "HyperlinkCollection Class"
linktitle: "HyperlinkCollection"
articleTitle: "HyperlinkCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.HyperlinkCollection class. Encapsulates a collection of Hyperlink objects."
type: docs
weight: 3260
url: "/python-java/asposecells.api/hyperlinkcollection/"
keywords: "HyperlinkCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## HyperlinkCollection class

Encapsulates a collection of [Hyperlink](../hyperlink/) objects.

```python
class HyperlinkCollection : CollectionBase
```

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(int, int, int, int, str) | Adds a hyperlink to a specified cell or a range of cells. |
| [add](#add_1)(str, int, int, str) | Adds a hyperlink to a specified cell or a range of cells. |
| [add](#add_2)(str, str, str, str, str) | Adds a hyperlink to a specified cell or a range of cells. |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [clear](#clear)() | Clears all hyperlinks. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [get](#get)(int) | Gets the Hyperlink element at the specified index. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [removeAt](#removeat)(int) | Remove the hyperlink at the specified index in this collection. |

### add(int, int, int, int, str) {#add}

Adds a hyperlink to a specified cell or a range of cells.

```python
def add(self, firstRow : int, firstColumn : int, totalRows : int, totalColumns : int, address : str) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| firstRow | int | First row of the hyperlink range. |
| firstColumn | int | First column of the hyperlink range. |
| totalRows | int | Number of rows in this hyperlink range. |
| totalColumns | int | Number of columns of this hyperlink range. |
| address | str | Address of the hyperlink. |

**Returns:** Hyperlink object index.

### add(str, int, int, str) {#add_1}

Adds a hyperlink to a specified cell or a range of cells.

```python
def add(self, cellName : str, totalRows : int, totalColumns : int, address : str) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| cellName | str | Cell name. |
| totalRows | int | Number of rows in this hyperlink range. |
| totalColumns | int | Number of columns of this hyperlink range. |
| address | str | Address of the hyperlink. |

**Returns:** Hyperlink object index.

### add(str, str, str, str, str) {#add_2}

Adds a hyperlink to a specified cell or a range of cells.

```python
def add(self, startCellName : str, endCellName : str, address : str, textToDisplay : str, screenTip : str) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| startCellName | str | The top-left cell of the range. |
| endCellName | str | The bottom-right cell of the range. |
| address | str | Address of the hyperlink. |
| textToDisplay | str | The text to be displayed for the specified hyperlink. |
| screenTip | str | The screenTip text for the specified hyperlink. |

**Returns:** Hyperlink object index.

### clear() {#clear}

Clears all hyperlinks.

```python
def clear(self) -> None
```

**Returns:** None

### get(int) {#get}

Gets the Hyperlink element at the specified index.

```python
def get(self, index : int) -> Hyperlink
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The zero based index of the element. |

**Returns:** The element at the specified index.

### removeAt(int) {#removeat}

Remove the hyperlink  at the specified index in this collection.

```python
def removeAt(self, index : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The zero based index of the element. |

**Returns:** None

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

