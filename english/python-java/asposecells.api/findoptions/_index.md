---
title: "FindOptions Class"
linktitle: "FindOptions"
articleTitle: "FindOptions"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.FindOptions class. Represents find options."
type: docs
weight: 2630
url: "/python-java/asposecells.api/findoptions/"
keywords: "FindOptions, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## FindOptions class

Represents find options.

```python
class FindOptions
```

## Constructors

| Name | Description |
| --- | --- |
| [FindOptions](#constructor)() | Initializes a new instance of the FindOptions class. |

## Methods

| Name | Description |
| --- | --- |
| [getCaseSensitive](#getcasesensitive)() | Indicates if the searched string is case sensitive. |
| [getConvertNumericData](#getconvertnumericdata)() | Gets a value that indicates whether converting the searched string value to numeric data. |
| [getLookAtType](#getlookattype)() | Look at type. See LookAtType |
| [getLookInType](#getlookintype)() | Look in type. See LookInType |
| [getRange](#getrange)() | Gets and sets the searched range. |
| [getRegexKey](#getregexkey)() | Indicates whether the searched key is regex. If true the searched key will be taken as regex and parsed. Otherwise the key will be parsed according to the rules in MS Excel. |
| [getSearchBackward](#getsearchbackward)() | Whether search backward for cells. |
| [getSearchNext](#getsearchnext)() | :deprecated: Use FindOptions.SearchBackward property instead. |
| [getSearchOrderByRows](#getsearchorderbyrows)() | Indicates whether search order by rows or columns. |
| [getStyle](#getstyle)() | The format to search for. |
| [getValueTypeSensitive](#getvaluetypesensitive)() | Indicates whether searched cell value type should be same with the searched key. |
| [isRangeSet](#israngeset)() | Indicates whether the searched range is set. |
| [setCaseSensitive](#setcasesensitive)(bool) | Indicates if the searched string is case sensitive. |
| [setConvertNumericData](#setconvertnumericdata)(bool) | Sets a value that indicates whether converting the searched string value to numeric data. |
| [setLookAtType](#setlookattype)(int) | Look at type. See LookAtType |
| [setLookInType](#setlookintype)(int) | Look in type. See LookInType |
| [setRange](#setrange)(CellArea) | Sets the searched range. |
| [setRegexKey](#setregexkey)(bool) | Indicates whether the searched key is regex. If true the searched key will be taken as regex and parsed. Otherwise the key will be parsed according to the rules in MS Excel. |
| [setSearchBackward](#setsearchbackward)(bool) | Whether search backward for cells. |
| [setSearchNext](#setsearchnext)(bool) | :deprecated: Use FindOptions.SearchBackward property instead. |
| [setSearchOrderByRows](#setsearchorderbyrows)(bool) | Indicates whether search order by rows or columns. |
| [setStyle](#setstyle)(Style) | The format to search for. |
| [setValueTypeSensitive](#setvaluetypesensitive)(bool) | Indicates whether searched cell value type should be same with the searched key. |

### FindOptions() {#constructor}

Initializes a new instance of the FindOptions class.

### getCaseSensitive() {#getcasesensitive}

Indicates if the searched string is case sensitive.

```python
def getCaseSensitive(self) -> bool
```

**Returns:** bool

### getConvertNumericData() {#getconvertnumericdata}

Gets a value that indicates whether converting the searched string value to numeric data.

```python
def getConvertNumericData(self) -> bool
```

**Returns:** bool

### getLookAtType() {#getlookattype}

Look at type. See LookAtType

```python
def getLookAtType(self) -> int
```

**Returns:** int

### getLookInType() {#getlookintype}

Look in type. See LookInType

```python
def getLookInType(self) -> int
```

**Returns:** int

### getRange() {#getrange}

Gets and sets the searched range.

```python
def getRange(self) -> CellArea
```

**Returns:** [CellArea](../../../asposecells.api/cellarea/)

### getRegexKey() {#getregexkey}

Indicates whether the searched key is regex. If true the searched key will be taken as regex and parsed. Otherwise the key will be parsed according to the rules in MS Excel.

```python
def getRegexKey(self) -> bool
```

**Returns:** bool

### getSearchBackward() {#getsearchbackward}

Whether search backward for cells.

```python
def getSearchBackward(self) -> bool
```

**Returns:** bool

### getSearchNext() {#getsearchnext}

:deprecated: Use FindOptions.SearchBackward property instead.

```python
def getSearchNext(self) -> bool
```

**Returns:** bool

### getSearchOrderByRows() {#getsearchorderbyrows}

Indicates whether search order by rows or columns.

```python
def getSearchOrderByRows(self) -> bool
```

**Returns:** bool

### getStyle() {#getstyle}

The format to search for.

```python
def getStyle(self) -> Style
```

**Returns:** [Style](../../../asposecells.api/style/)

### getValueTypeSensitive() {#getvaluetypesensitive}

Indicates whether searched cell value type should be same with the searched key.

```python
def getValueTypeSensitive(self) -> bool
```

**Returns:** bool

### isRangeSet() {#israngeset}

Indicates whether the searched range is set.

```python
def isRangeSet(self) -> bool
```

**Returns:** bool

### setCaseSensitive(bool) {#setcasesensitive}

Indicates if the searched string is case sensitive.

```python
def setCaseSensitive(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setConvertNumericData(bool) {#setconvertnumericdata}

Sets a value that indicates whether converting the searched string value to numeric data.

```python
def setConvertNumericData(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setLookAtType(int) {#setlookattype}

Look at type. See LookAtType

```python
def setLookAtType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setLookInType(int) {#setlookintype}

Look in type. See LookInType

```python
def setLookInType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setRange(CellArea) {#setrange}

Sets the searched range.

```python
def setRange(self, ca : CellArea) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| ca | CellArea | the searched range. |

**Returns:** None

### setRegexKey(bool) {#setregexkey}

Indicates whether the searched key is regex. If true the searched key will be taken as regex and parsed. Otherwise the key will be parsed according to the rules in MS Excel.

```python
def setRegexKey(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setSearchBackward(bool) {#setsearchbackward}

Whether search backward for cells.

```python
def setSearchBackward(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setSearchNext(bool) {#setsearchnext}

:deprecated: Use FindOptions.SearchBackward property instead.

```python
def setSearchNext(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setSearchOrderByRows(bool) {#setsearchorderbyrows}

Indicates whether search order by rows or columns.

```python
def setSearchOrderByRows(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setStyle(Style) {#setstyle}

The format to search for.

```python
def setStyle(self, value : Style) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Style |  |

**Returns:** None

### setValueTypeSensitive(bool) {#setvaluetypesensitive}

Indicates whether searched cell value type should be same with the searched key.

```python
def setValueTypeSensitive(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

