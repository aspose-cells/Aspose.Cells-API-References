---
title: "MultipleFilterCollection Class"
linktitle: "MultipleFilterCollection"
articleTitle: "MultipleFilterCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.MultipleFilterCollection class. Represents the multiple filter collection."
type: docs
weight: 4310
url: "/python-java/asposecells.api/multiplefiltercollection/"
keywords: "MultipleFilterCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## MultipleFilterCollection class

Represents the multiple filter collection.

```python
class MultipleFilterCollection
```

## Constructors

| Name | Description |
| --- | --- |
| [MultipleFilterCollection](#constructor)() | Initializes a new instance of the MultipleFilterCollection class. |

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(str) | Adds a label filter criteria. |
| [add](#add_1)(int, int, int, int) | Adds a date filter criteria value. |
| [add](#add_2)(int, int, int, int, int, int, int) | Adds a date time filter criteria value. |
| [get](#get)(int) | Gets DateTimeGroupItem or a string value. |
| [getCount](#getcount)() | Gets the count of the filter values. |
| [getMatchBlank](#getmatchblank)() | Indicates whether to filter by blank. |
| [iterator](#iterator)() | Get the enumerator for filter value, |
| [setMatchBlank](#setmatchblank)(bool) | Indicates whether to filter by blank. |

### MultipleFilterCollection() {#constructor}

Initializes a new instance of the MultipleFilterCollection class.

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

Gets DateTimeGroupItem or a string value.

```python
def get(self, index : int) -> Any
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |

**Returns:** Any

### getCount() {#getcount}

Gets the count of the filter values.

```python
def getCount(self) -> int
```

**Returns:** int

### getMatchBlank() {#getmatchblank}

Indicates whether to filter by blank.

```python
def getMatchBlank(self) -> bool
```

**Returns:** bool

### iterator() {#iterator}

Get the enumerator for filter value,

```python
def iterator(self) -> Iterator
```

**Returns:** [Iterator](https://docs.oracle.com/javase/8/docs/api/java/util/Iterator.html)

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

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

