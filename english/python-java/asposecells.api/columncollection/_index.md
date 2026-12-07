---
title: "ColumnCollection Class"
linktitle: "ColumnCollection"
articleTitle: "ColumnCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.ColumnCollection class. Collection of the Column objects that represent the individual column(setting)s in a worksheet. The Column object onl..."
type: docs
weight: 1070
url: "/python-java/asposecells.api/columncollection/"
keywords: "ColumnCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## ColumnCollection class

Collection of the [Column](../column/) objects that represent the individual column(setting)s in a worksheet. The [Column](../column/) object only represents the settings such as column width, styles, .etc. for the whole column, has nothing to do with the fact that there are non-empty cells(data) or not in corresponding column. And the "Count" of this collection only represents the count [Column](../column/) objects that have been instantiated in this collection, has nothing to do with the fact that there are non-empty cells(data) or not in the worksheet.

```python
class ColumnCollection : CollectionBase
```

## Methods

| Name | Description |
| --- | --- |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [clear](../../asposecells.api/collectionbase/#clear)() | Removes all objects from the CollectionBase instance. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [get](#get)(int) | Gets a Column object by column index. The Column object of given column index will be instantiated if it does not exist before. |
| [getByIndex](#getbyindex)(int) | :deprecated: Use Columns.GetColumnByIndex() method instead. |
| [getColumnByIndex](#getcolumnbyindex)(int) | Gets the Column object by the position in the list. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [removeAt](../../asposecells.api/collectionbase/#removeat)(int) | Removes the item at the specified index. |

### get(int) {#get}

Gets a Column object by column index. The Column object of given column index will be instantiated if it does not exist before.

```python
def get(self, columnIndex : int) -> Column
```

| Parameter | Type | Description |
| --- | --- | --- |
| columnIndex | int |  |

**Returns:** [Column](../../../asposecells.api/column/)

### getByIndex(int) {#getbyindex}

:deprecated: Use Columns.GetColumnByIndex() method instead.

```python
def getByIndex(self, index : int) -> Column
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |

**Returns:** [Column](../../../asposecells.api/column/)

### getColumnByIndex(int) {#getcolumnbyindex}

Gets the Column object by the position in the list.

```python
def getColumnByIndex(self, index : int) -> Column
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The position in the list. |

**Returns:** Returns the column object.

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

