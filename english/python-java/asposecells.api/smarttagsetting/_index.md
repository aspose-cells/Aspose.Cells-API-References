---
title: "SmartTagSetting Class"
linktitle: "SmartTagSetting"
articleTitle: "SmartTagSetting"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.SmartTagSetting class. Represents all SmartTagCollection object in the worksheet."
type: docs
weight: 6810
url: "/python-java/asposecells.api/smarttagsetting/"
keywords: "SmartTagSetting, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## SmartTagSetting class

Represents all [SmartTagCollection](../smarttagcollection/) object in the worksheet.

```python
class SmartTagSetting : CollectionBase
```

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(int, int) | Adds a SmartTagCollection object to a cell. |
| [add](#add_1)(str) | Add a cell smart tags. |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [clear](../../asposecells.api/collectionbase/#clear)() | Removes all objects from the CollectionBase instance. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [get](#get)(int) | Gets a SmartTagCollection object by the index. |
| [get](#get_1)(int, int) | Gets the SmartTagCollection object of the cell. |
| [get](#get_2)(str) | Gets the SmartTagCollection object of the cell. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [removeAt](../../asposecells.api/collectionbase/#removeat)(int) | Removes the item at the specified index. |

### add(int, int) {#add}

Adds a SmartTagCollection object to a cell.

```python
def add(self, row : int, column : int) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| row | int | The row of the cell. |
| column | int | The column of the cell. |

**Returns:** Returns index of a SmartTagCollection object in the worksheet.

### add(str) {#add_1}

Add a cell smart tags.

```python
def add(self, cellName : str) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| cellName | str | The name of the cell. |

**Returns:** int

### get(int) {#get}

Gets a SmartTagCollection object by the index.

```python
def get(self, index : int) -> SmartTagCollection
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The index of the SmartTagCollection object in the list. |

**Returns:** [SmartTagCollection](../../../asposecells.api/smarttagcollection/)

### get(int, int) {#get_1}

Gets the SmartTagCollection object of the cell.

```python
def get(self, row : int, column : int) -> SmartTagCollection
```

| Parameter | Type | Description |
| --- | --- | --- |
| row | int | The row index of the cell. |
| column | int | The column index of the cell |

**Returns:** Returns the SmartTagCollection object of the cell. Returns null if there is no any smart tags on the cell.

### get(str) {#get_2}

Gets the SmartTagCollection object of the cell.

```python
def get(self, cellName : str) -> SmartTagCollection
```

| Parameter | Type | Description |
| --- | --- | --- |
| cellName | str | The name of the cell. |

**Returns:** Returns the SmartTagCollection object of the cell. Returns null if there is no any smart tags on the cell.

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

