---
title: "CustomFilterCollection Class"
linktitle: "CustomFilterCollection"
articleTitle: "CustomFilterCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.CustomFilterCollection class. Represents the custom filters."
type: docs
weight: 1480
url: "/python-java/asposecells.api/customfiltercollection/"
keywords: "CustomFilterCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## CustomFilterCollection class

Represents the custom filters.

```python
class CustomFilterCollection : CollectionBase
```

## Constructors

| Name | Description |
| --- | --- |
| [CustomFilterCollection](#constructor)() | Initializes a new instance of the CustomFilterCollection class. |

## Methods

| Name | Description |
| --- | --- |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [clear](../../asposecells.api/collectionbase/#clear)() | Removes all objects from the CollectionBase instance. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [custom](#custom)(int, Any, bool, int, Any) | Filters a list with custom criteria. |
| [get](#get)(int) | Gets the custom filter in the specific index. |
| [getAnd](#getand)() | Indicates whether the two criteria have an "and" relationship. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [removeAt](../../asposecells.api/collectionbase/#removeat)(int) | Removes the item at the specified index. |
| [setAnd](#setand)(bool) | Indicates whether the two criteria have an "and" relationship. |

### CustomFilterCollection() {#constructor}

Initializes a new instance of the CustomFilterCollection class.

### custom(int, Any, bool, int, Any) {#custom}

Filters a list with custom criteria.

```python
def custom(self, operatorType1 : int, criteria1 : Any, isAnd : bool, operatorType2 : int, criteria2 : Any) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| operatorType1 | int | FilterOperatorType. The filter operator type |
| criteria1 | Any | The custom criteria |
| isAnd | bool |  |
| operatorType2 | int | FilterOperatorType. The filter operator type |
| criteria2 | Any | The custom criteria |

**Returns:** None

### get(int) {#get}

Gets the custom filter in the specific index.

```python
def get(self, index : int) -> CustomFilter
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The index. |

**Returns:** [CustomFilter](../../../asposecells.api/customfilter/)

### getAnd() {#getand}

Indicates whether the two criteria have an "and" relationship.

```python
def getAnd(self) -> bool
```

**Returns:** bool

### setAnd(bool) {#setand}

Indicates whether the two criteria have an "and" relationship.

```python
def setAnd(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

