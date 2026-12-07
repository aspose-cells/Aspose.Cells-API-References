---
title: "RowCollection Class"
linktitle: "RowCollection"
articleTitle: "RowCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.RowCollection class. Collects the Row objects that represent the individual rows in a worksheet."
type: docs
weight: 6170
url: "/python-java/asposecells.api/rowcollection/"
keywords: "RowCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## RowCollection class

Collects the [Row](../row/) objects that represent the individual rows in a worksheet.

```python
class RowCollection
```

## Methods

| Name | Description |
| --- | --- |
| [clear](#clear)() | Clear all rows and cells. |
| [get](#get)(int) | Gets a Row object by given row index. The Row object of given row index will be instantiated if it does not exist before. |
| [getCount](#getcount)() | Gets the number of rows in this collection. |
| [getRowByIndex](#getrowbyindex)(int) | Gets the row object by the position in the list. |
| [iterator](#iterator)() | Gets an enumerator that iterates rows through this collection |
| [iterator](#iterator_1)(bool, bool) | Gets an enumerator that iterates rows through this collection |
| [removeAt](#removeat)(int) | Remove the row item at the specified index(position) in this collection. |

### clear() {#clear}

Clear all rows and cells.

```python
def clear(self) -> None
```

**Returns:** None

### get(int) {#get}

Gets a Row object by given row index. The Row object of given row index will be instantiated if it does not exist before.

```python
def get(self, rowIndex : int) -> Row
```

| Parameter | Type | Description |
| --- | --- | --- |
| rowIndex | int |  |

**Returns:** [Row](../../../asposecells.api/row/)

### getCount() {#getcount}

Gets the number of rows in this collection.

```python
def getCount(self) -> int
```

**Returns:** int

### getRowByIndex(int) {#getrowbyindex}

Gets the row object by the position in the list.

```python
def getRowByIndex(self, index : int) -> Row
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The position. |

**Returns:** The Row object at given position.

### iterator() {#iterator}

Gets an enumerator that iterates rows through this collection

```python
def iterator(self) -> Iterator
```

**Returns:** [Iterator](https://docs.oracle.com/javase/8/docs/api/java/util/Iterator.html)

### iterator(bool, bool) {#iterator_1}

Gets an enumerator that iterates rows through this collection

```python
def iterator(self, reversed : bool, sync : bool) -> Iterator
```

| Parameter | Type | Description |
| --- | --- | --- |
| reversed | bool | whether enumerate rows in reversed order |
| sync | bool | whether the returned enumerator should check the modification of row collection |

**Returns:** The row enumerator which will traverse all existing rows in this collection.

### removeAt(int) {#removeat}

Remove the row item at the specified index(position) in this collection.

```python
def removeAt(self, index : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | zero-based index(position, not Row.getIndex()) of the existing row item in this collection. |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

