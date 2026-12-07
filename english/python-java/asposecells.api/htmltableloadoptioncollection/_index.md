---
title: "HtmlTableLoadOptionCollection Class"
linktitle: "HtmlTableLoadOptionCollection"
articleTitle: "HtmlTableLoadOptionCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.HtmlTableLoadOptionCollection class. Represents the table options when importing HTML."
type: docs
weight: 3230
url: "/python-java/asposecells.api/htmltableloadoptioncollection/"
keywords: "HtmlTableLoadOptionCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## HtmlTableLoadOptionCollection class

Represents the table options when importing HTML.

```python
class HtmlTableLoadOptionCollection : CollectionBase
```

## Constructors

| Name | Description |
| --- | --- |
| [HtmlTableLoadOptionCollection](#constructor)() | Initializes a new instance of the HtmlTableLoadOptionCollection class. |

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(HtmlTableLoadOption) | :deprecated: Use HtmlTableLoadOptionCollection.AddTableLoadOption(HtmlTableLoadOption) method instead. |
| [add](#add_1)(int) | Add a HtmlTableLoadOption to the list. |
| [add](#add_2)(str) | Add a HtmlTableLoadOption to the list. |
| [add](#add_3)(int, int) | Add a HtmlTableLoadOption to the list. |
| [add](#add_4)(str, int) | Add a HtmlTableLoadOption to the list. |
| [add](#add_5)(int, int, int) | Add a HtmlTableLoadOption to the list. |
| [add](#add_6)(str, int, int) | Add a HtmlTableLoadOption to the list. |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [addTableLoadOption](#addtableloadoption)(HtmlTableLoadOption) | Adds one HtmlTableLoadOption into this collection. |
| [clear](../../asposecells.api/collectionbase/#clear)() | Removes all objects from the CollectionBase instance. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [get](#get)(int) | Gets the HtmlTableLoadOption element at the specified index. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [getTableToListObject](#gettabletolistobject)() | Indicates whether generate list objects from imported tables. The default value is false. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [removeAt](../../asposecells.api/collectionbase/#removeat)(int) | Removes the item at the specified index. |
| [setTableToListObject](#settabletolistobject)(bool) | Indicates whether generate list objects from imported tables. The default value is false. |

### HtmlTableLoadOptionCollection() {#constructor}

Initializes a new instance of the HtmlTableLoadOptionCollection class.

### add(HtmlTableLoadOption) {#add}

:deprecated: Use HtmlTableLoadOptionCollection.AddTableLoadOption(HtmlTableLoadOption) method instead.

```python
def add(self, item : HtmlTableLoadOption) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | HtmlTableLoadOption |  |

**Returns:** int

### add(int) {#add_1}

Add a HtmlTableLoadOption to the list.

```python
def add(self, tableIndex : int) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| tableIndex | int | Table index |

**Returns:** int

### add(str) {#add_2}

Add a HtmlTableLoadOption to the list.

```python
def add(self, tableId : str) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| tableId | str | Table ID |

**Returns:** int

### add(int, int) {#add_3}

Add a HtmlTableLoadOption to the list.

```python
def add(self, tableIndex : int, targetSheetIndex : int) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| tableIndex | int | Table index |
| targetSheetIndex | int | The target index of worksheet in Excel |

**Returns:** int

### add(str, int) {#add_4}

Add a HtmlTableLoadOption to the list.

```python
def add(self, tableId : str, targetSheetIndex : int) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| tableId | str | Table ID |
| targetSheetIndex | int | The target index of worksheet in Excel |

**Returns:** int

### add(int, int, int) {#add_5}

Add a HtmlTableLoadOption to the list.

```python
def add(self, tableIndex : int, targetSheetIndex : int, originalSheetIndex : int) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| tableIndex | int | Table index |
| targetSheetIndex | int | The target index of worksheet in Excel |
| originalSheetIndex | int | The original index of worksheet in the html |

**Returns:** int

### add(str, int, int) {#add_6}

Add a HtmlTableLoadOption to the list.

```python
def add(self, tableId : str, targetSheetIndex : int, originalSheetIndex : int) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| tableId | str | Table ID |
| targetSheetIndex | int | The target index of worksheet in Excel |
| originalSheetIndex | int | The original index of worksheet in the html |

**Returns:** int

### addTableLoadOption(HtmlTableLoadOption) {#addtableloadoption}

Adds one HtmlTableLoadOption into this collection.

```python
def addTableLoadOption(self, item : HtmlTableLoadOption) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | HtmlTableLoadOption | one HtmlTableLoadOption |

**Returns:** the index of the added item

### get(int) {#get}

Gets the HtmlTableLoadOption element at the specified index.

```python
def get(self, index : int) -> HtmlTableLoadOption
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The zero based index of the element. |

**Returns:** The element at the specified index.

### getTableToListObject() {#gettabletolistobject}

Indicates whether generate list objects from imported tables. The default value is false.

```python
def getTableToListObject(self) -> bool
```

**Returns:** bool

### setTableToListObject(bool) {#settabletolistobject}

Indicates whether generate list objects from imported tables. The default value is false.

```python
def setTableToListObject(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

