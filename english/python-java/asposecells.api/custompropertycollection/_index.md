---
title: "CustomPropertyCollection Class"
linktitle: "CustomPropertyCollection"
articleTitle: "CustomPropertyCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.CustomPropertyCollection class. A collection of CustomProperty objects that represent additional information."
type: docs
weight: 1540
url: "/python-java/asposecells.api/custompropertycollection/"
keywords: "CustomPropertyCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## CustomPropertyCollection class

A collection of [CustomProperty](../customproperty/) objects that represent additional information.

```python
class CustomPropertyCollection : CollectionBase
```

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(str, str) | Adds custom property information. |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [clear](../../asposecells.api/collectionbase/#clear)() | Removes all objects from the CollectionBase instance. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [get](#get)(int) | Gets the custom property by the specific index. |
| [get](#get_1)(str) | Gets the custom property by the property name. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [removeAt](../../asposecells.api/collectionbase/#removeat)(int) | Removes the item at the specified index. |

### add(str, str) {#add}

Adds custom property information.

```python
def add(self, name : str, value : str) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str | The name of the custom property. |
| value | str | The value of the custom property. |

**Returns:** int

### get(int) {#get}

Gets the custom property by the specific index.

```python
def get(self, index : int) -> CustomProperty
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The index. |

**Returns:** The custom property

### get(str) {#get_1}

Gets the custom property by the property name.

```python
def get(self, name : str) -> CustomProperty
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str | The property name. |

**Returns:** The custom property

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

