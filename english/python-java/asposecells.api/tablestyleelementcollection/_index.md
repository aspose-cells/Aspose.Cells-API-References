---
title: "TableStyleElementCollection Class"
linktitle: "TableStyleElementCollection"
articleTitle: "TableStyleElementCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.TableStyleElementCollection class. Represents all elements of the table style."
type: docs
weight: 7190
url: "/python-java/asposecells.api/tablestyleelementcollection/"
keywords: "TableStyleElementCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## TableStyleElementCollection class

Represents all elements of the table style.

```python
class TableStyleElementCollection : CollectionBase
```

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(int) | Adds an element. |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [clear](../../asposecells.api/collectionbase/#clear)() | Removes all objects from the CollectionBase instance. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [get](#get)(int) | Gets an element of the table style by the index. |
| [getByTableStyleElementType](#getbytablestyleelementtype)(int) | Gets the element of the table style by the element type. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [getTableStyleElementWithIndex](#gettablestyleelementwithindex)(int) | :deprecated: Use Aspose.Cells.Tables.TableStyleElementCollection.this[int index] property instead. |
| [getTableStyleElementWithType](#gettablestyleelementwithtype)(int) | :deprecated: Use Aspose.Cells.Tables.TableStyleElementCollection.this[TableStyleElementType type] property instead. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [removeAt](../../asposecells.api/collectionbase/#removeat)(int) | Removes the item at the specified index. |

### add(int) {#add}

Adds an element.

```python
def add(self, type : int) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| type | int | TableStyleElementType. The type of the element |

**Returns:** Returns the index of the element in the list.

### get(int) {#get}

Gets an element of the table style by the index.

```python
def get(self, index : int) -> TableStyleElement
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The index. |

**Returns:** Returns TableStyleElement object

### getByTableStyleElementType(int) {#getbytablestyleelementtype}

Gets the element of the table style by the element type.

```python
def getByTableStyleElementType(self, type : int) -> TableStyleElement
```

| Parameter | Type | Description |
| --- | --- | --- |
| type | int | TableStyleElementType. The element type. |

**Returns:** Returns TableStyleElement object

### getTableStyleElementWithIndex(int) {#gettablestyleelementwithindex}

:deprecated: Use Aspose.Cells.Tables.TableStyleElementCollection.this[int index] property instead.

```python
def getTableStyleElementWithIndex(self, index : int) -> TableStyleElement
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |

**Returns:** [TableStyleElement](../../../asposecells.api/tablestyleelement/)

### getTableStyleElementWithType(int) {#gettablestyleelementwithtype}

:deprecated: Use Aspose.Cells.Tables.TableStyleElementCollection.this[TableStyleElementType type] property instead.

```python
def getTableStyleElementWithType(self, type : int) -> TableStyleElement
```

| Parameter | Type | Description |
| --- | --- | --- |
| type | int |  |

**Returns:** [TableStyleElement](../../../asposecells.api/tablestyleelement/)

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

