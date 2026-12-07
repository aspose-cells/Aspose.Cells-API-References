---
title: "ContentTypePropertyCollection Class"
linktitle: "ContentTypePropertyCollection"
articleTitle: "ContentTypePropertyCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.ContentTypePropertyCollection class. A collection of ContentTypeProperty objects that represent additional information."
type: docs
weight: 1270
url: "/python-java/asposecells.api/contenttypepropertycollection/"
keywords: "ContentTypePropertyCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## ContentTypePropertyCollection class

A collection of [ContentTypeProperty](../contenttypeproperty/) objects that represent additional information.

```python
class ContentTypePropertyCollection : CollectionBase
```

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(str, str) | Adds content type property information. |
| [add](#add_1)(str, str, str) | Adds content type property information. |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [clear](../../asposecells.api/collectionbase/#clear)() | Removes all objects from the CollectionBase instance. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [get](#get)(int) | Gets the content type property by the specific index. |
| [get](#get_1)(str) | Gets the content type property by the property name. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [removeAt](../../asposecells.api/collectionbase/#removeat)(int) | Removes the item at the specified index. |

### add(str, str) {#add}

Adds content type property information.

```python
def add(self, name : str, value : str) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str | The name of the content type property. |
| value | str | The value of the content type property. |

**Returns:** int

### add(str, str, str) {#add_1}

Adds content type property information.

```python
def add(self, name : str, value : str, type : str) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str | The name of the content type property. |
| value | str | The value of the content type property. |
| type | str | The type of the content type property. |

**Returns:** int

### get(int) {#get}

Gets the content type property by the specific index.

```python
def get(self, index : int) -> ContentTypeProperty
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The index. |

**Returns:** The content type property

### get(str) {#get_1}

Gets the content type property by the property name.

```python
def get(self, name : str) -> ContentTypeProperty
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str | The property name. |

**Returns:** The content type property

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

