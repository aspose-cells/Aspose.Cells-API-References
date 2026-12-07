---
title: "FilterValueCollection Class"
linktitle: "FilterValueCollection"
articleTitle: "FilterValueCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.FilterValueCollection class. Represents the multiple filter collection."
type: docs
weight: 2610
url: "/python-java/asposecells.api/filtervaluecollection/"
keywords: "FilterValueCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## FilterValueCollection class

Represents the multiple filter collection.

```python
class FilterValueCollection : CollectionBase
```

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(str) | Adds a label filter criteria. |
| [add](#add_1)(int, int, int, int) | Adds a date filter criteria value. |
| [add](#add_2)(int, int, int, int, int, int, int) | Adds a date time filter criteria value. |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [clear](../../asposecells.api/collectionbase/#clear)() | Removes all objects from the CollectionBase instance. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [get](#get)(int) | Gets FilterValue by index. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [getMatchBlank](#getmatchblank)() | Indicates whether to filter by blank. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [removeAt](../../asposecells.api/collectionbase/#removeat)(int) | Removes the item at the specified index. |
| [setMatchBlank](#setmatchblank)(bool) | Indicates whether to filter by blank. |

### add(str) {#add}

Adds a label filter criteria.

```python
def add(self, filter : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| filter | str | The filter data. |

**Returns:** None

### add(int, int, int, int) {#add_1}

Adds a date filter criteria value.

```python
def add(self, type : int, year : int, month : int, day : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| type | int | DateTimeGroupingType. The type of date filter. |
| year | int | The year. |
| month | int | The month. |
| day | int | The day. |

**Returns:** None

### add(int, int, int, int, int, int, int) {#add_2}

Adds a date time filter criteria value.

```python
def add(self, type : int, year : int, month : int, day : int, hour : int, minute : int, second : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| type | int | DateTimeGroupingType. The type of date filter. |
| year | int | The year. |
| month | int | The month. |
| day | int | The day. |
| hour | int | The hour. |
| minute | int | The minute. |
| second | int | The second. |

**Returns:** None

### get(int) {#get}

Gets FilterValue by index.

```python
def get(self, index : int) -> FilterValue
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |

**Returns:** [FilterValue](../../../asposecells.api/filtervalue/)

### getMatchBlank() {#getmatchblank}

Indicates whether to filter by blank.

```python
def getMatchBlank(self) -> bool
```

**Returns:** bool

### setMatchBlank(bool) {#setmatchblank}

Indicates whether to filter by blank.

```python
def setMatchBlank(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

