---
title: "ListColumnCollection Class"
linktitle: "ListColumnCollection"
articleTitle: "ListColumnCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.ListColumnCollection class. Represents a list of all the ListColumn objects in the table."
type: docs
weight: 3810
url: "/python-java/asposecells.api/listcolumncollection/"
keywords: "ListColumnCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## ListColumnCollection class

Represents a list of all the [ListColumn](../listcolumn/) objects in the table.

```python
class ListColumnCollection : CollectionBase
```

## Methods

| Name | Description |
| --- | --- |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [clear](../../asposecells.api/collectionbase/#clear)() | Removes all objects from the CollectionBase instance. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [get](#get)(int) | Gets the ListColumn by the index. |
| [get](#get_1)(str) | Gets the ListColumn by the name. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [removeAt](#removeat)(int) | Remove ListColumn by index. |

### get(int) {#get}

Gets the ListColumn by the index.

```python
def get(self, index : int) -> ListColumn
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The index. |

**Returns:** the ListColumn object.

### get(str) {#get_1}

Gets the ListColumn by the name.

```python
def get(self, name : str) -> ListColumn
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str | The name of the ListColumn |

**Returns:** The ListColumn object.

### removeAt(int) {#removeat}

Remove ListColumn by index.

```python
def removeAt(self, index : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The index. |

**Returns:** None

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

