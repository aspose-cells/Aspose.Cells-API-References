---
title: "FilterColumnCollection Class"
linktitle: "FilterColumnCollection"
articleTitle: "FilterColumnCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.FilterColumnCollection class. A collection of Filter objects that represents all the filters in an autofiltered range."
type: docs
weight: 2570
url: "/python-java/asposecells.api/filtercolumncollection/"
keywords: "FilterColumnCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## FilterColumnCollection class

A collection of Filter objects that represents all the filters in an autofiltered range.

```python
class FilterColumnCollection : CollectionBase
```

## Methods

| Name | Description |
| --- | --- |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [clear](../../asposecells.api/collectionbase/#clear)() | Removes all objects from the CollectionBase instance. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [get](#get)(int) | Gets FilterColumn object at the special field. |
| [getByIndex](#getbyindex)(int) | Returns a single Filter object from a collection. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [removeAt](#removeat)(int) |  |

### get(int) {#get}

Gets FilterColumn object at the special field.

```python
def get(self, fieldIndex : int) -> FilterColumn
```

| Parameter | Type | Description |
| --- | --- | --- |
| fieldIndex | int | The integer offset of the field on which you want to base the filter |

**Returns:** Returns FilterColumn object.

### getByIndex(int) {#getbyindex}

Returns a single Filter object from a collection.

```python
def getByIndex(self, index : int) -> FilterColumn
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |

**Returns:** [FilterColumn](../../../asposecells.api/filtercolumn/)

### removeAt(int) {#removeat}

```python
def removeAt(self, index : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |

**Returns:** None

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

