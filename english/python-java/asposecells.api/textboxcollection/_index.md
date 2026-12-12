---
title: "TextBoxCollection Class"
linktitle: "TextBoxCollection"
articleTitle: "TextBoxCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.TextBoxCollection class. Encapsulates a collection of TextBox objects."
type: docs
weight: 7280
url: "/python-java/asposecells.api/textboxcollection/"
keywords: "TextBoxCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## TextBoxCollection class

Encapsulates a collection of [TextBox](../textbox/) objects.

```python
class TextBoxCollection : CollectionBase
```

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(int, int, int, int) | Adds a textbox to the collection. |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [clear](#clear)() | Clear all text boxes. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [get](#get)(int) | Gets the TextBox element at the specified index. |
| [get](#get_1)(str) | Gets the TextBox element by the name. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [removeAt](#removeat)(int) | Remove a text box from the file. |

### add(int, int, int, int) {#add}

Adds a textbox to the collection.

```python
def add(self, topRow : int, leftColumn : int, height : int, width : int) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| topRow | int | Upper left row index. |
| leftColumn | int | Upper left column index. |
| height | int | Height of textbox, in unit of pixel. |
| width | int | Width of textbox, in unit of pixel. |

**Returns:** TextBox object index.

### clear() {#clear}

Clear all text boxes.

```python
def clear(self) -> None
```

**Returns:** None

### get(int) {#get}

Gets the TextBox element at the specified index.

```python
def get(self, index : int) -> TextBox
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The zero based index of the element. |

**Returns:** The element at the specified index.

### get(str) {#get_1}

Gets the TextBox element by the name.

```python
def get(self, name : str) -> TextBox
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str | The name of the text box. |

**Returns:** [TextBox](../../../asposecells.api/textbox/)

### removeAt(int) {#removeat}

Remove a text box from the file.

```python
def removeAt(self, index : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The text box index. |

**Returns:** None

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

