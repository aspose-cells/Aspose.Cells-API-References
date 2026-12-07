---
title: "SmartTagPropertyCollection Class"
linktitle: "SmartTagPropertyCollection"
articleTitle: "SmartTagPropertyCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.SmartTagPropertyCollection class. Represents all properties of cell smart tag."
type: docs
weight: 6800
url: "/python-java/asposecells.api/smarttagpropertycollection/"
keywords: "SmartTagPropertyCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## SmartTagPropertyCollection class

Represents all properties of cell smart tag.

```python
class SmartTagPropertyCollection : CollectionBase
```

## Constructors

| Name | Description |
| --- | --- |
| [SmartTagPropertyCollection](#constructor)() | Initializes a new instance of the SmartTagPropertyCollection class. |

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(str, str) | Adds a property of cell's smart tag. |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [clear](../../asposecells.api/collectionbase/#clear)() | Removes all objects from the CollectionBase instance. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [get](#get)(int) | Gets a SmartTagProperty object. |
| [get](#get_1)(str) | Gets a SmartTagProperty object by the name of the property. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [removeAt](../../asposecells.api/collectionbase/#removeat)(int) | Removes the item at the specified index. |

### SmartTagPropertyCollection() {#constructor}

Initializes a new instance of the SmartTagPropertyCollection class.

### add(str, str) {#add}

Adds a property of cell's smart tag.

```python
def add(self, name : str, value : str) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str | The name of the property |
| value | str | The value of the property. |

**Returns:** return SmartTagProperty

### get(int) {#get}

Gets a SmartTagProperty object.

```python
def get(self, index : int) -> SmartTagProperty
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The index |

**Returns:** Returns a SmartTagProperty object.

### get(str) {#get_1}

Gets a SmartTagProperty object by the name of the property.

```python
def get(self, name : str) -> SmartTagProperty
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str | The name of the property. |

**Returns:** Returns a SmartTagProperty object.

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

