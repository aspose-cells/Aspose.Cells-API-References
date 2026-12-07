---
title: "DataSorter Class"
linktitle: "DataSorter"
articleTitle: "DataSorter"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.DataSorter class. Summary description for DataSorter."
type: docs
weight: 1760
url: "/python-java/asposecells.api/datasorter/"
keywords: "DataSorter, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## DataSorter class

Summary description for DataSorter.

```python
class DataSorter
```

## Methods

| Name | Description |
| --- | --- |
| [addColorKey](#addcolorkey)(int, int, int, Color) | Adds color sort key. |
| [addKey](#addkey)(int, int) | Adds sorted column index and sort order. |
| [addKey](#addkey_1)(int, int, str) | Adds sorted column index and sort order with custom sort list. |
| [addKey](#addkey_2)(int, int, int, Any) | Adds sorted column index and sort order with custom sort list. |
| [addKey](#addkey_3)(int, int, list[str]) | Adds sorted column index and sort order with custom sort list. |
| [clear](#clear)() | Clear all settings. |
| [getCaseSensitive](#getcasesensitive)() | Gets whether case sensitive when comparing string. |
| [getKey1](#getkey1)() | Represents first sorted column index(absolute position, column A is 0, B is 1, ...). |
| [getKey2](#getkey2)() | Represents second sorted column index(absolute position, column A is 0, B is 1, ...). |
| [getKey3](#getkey3)() | Represents third sorted column index(absolute position, column A is 0, B is 1, ...). |
| [getKeys](#getkeys)() | Gets the key list of data sorter. |
| [getOrder1](#getorder1)() | Represents sort order of the first key. See SortOrder |
| [getOrder2](#getorder2)() | Represents sort order of the second key. See SortOrder |
| [getOrder3](#getorder3)() | Represents sort order of the third key. See SortOrder |
| [getSortAsNumber](#getsortasnumber)() | Indicates whether sorting anything that looks like a number. |
| [getSortLeftToRight](#getsortlefttoright)() | True means that sorting orientation is from left to right. False means that sorting orientation is from top to bottom. The default value is false. |
| [hasHeaders](#hasheaders)() | Represents whether the range has headers. |
| [setCaseSensitive](#setcasesensitive)(bool) | Sets whether case sensitive when comparing string. |
| [setHasHeaders](#sethasheaders)(bool) | Represents whether the range has headers. |
| [setKey1](#setkey1)(int) | Represents first sorted column index(absolute position, column A is 0, B is 1, ...). |
| [setKey2](#setkey2)(int) | Represents second sorted column index(absolute position, column A is 0, B is 1, ...). |
| [setKey3](#setkey3)(int) | Represents third sorted column index(absolute position, column A is 0, B is 1, ...). |
| [setOrder1](#setorder1)(int) | Represents sort order of the first key. See SortOrder |
| [setOrder2](#setorder2)(int) | Represents sort order of the second key. See SortOrder |
| [setOrder3](#setorder3)(int) | Represents sort order of the third key. See SortOrder |
| [setSortAsNumber](#setsortasnumber)(bool) | Indicates whether sorting anything that looks like a number. |
| [setSortLeftToRight](#setsortlefttoright)(bool) | True means that sorting orientation is from left to right. False means that sorting orientation is from top to bottom. The default value is false. |
| [sort](#sort)(Cells, int, int, int, int) | Sorts the data of the area. |
| [sort](#sort_1)(Cells, CellArea) | Sort the data of the area. |
| [sort](#sort_2)() | Sort the data in the range. |

### addColorKey(int, int, int, Color) {#addcolorkey}

Adds color sort key.

```python
def addColorKey(self, key : int, type : int, order : int, color : Color) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| key | int | The sorted column index(absolute position, column A is 0, B is 1, ...) |
| type | int | SortOnType. The sorted color value type. |
| order | int | SortOrder. The sort order. |
| color | Color | The custom sort color. |

**Returns:** None

### addKey(int, int) {#addkey}

Adds sorted column index and sort order.

```python
def addKey(self, key : int, order : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| key | int | The sorted column index(absolute position, column A is 0, B is 1, ...) |
| order | int | SortOrder. The sort order |

**Returns:** None

### addKey(int, int, str) {#addkey_1}

Adds sorted column index and sort order with custom sort list.

```python
def addKey(self, key : int, order : int, customList : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| key | int | The sorted column index(absolute position, column A is 0, B is 1, ...) |
| order | int | SortOrder. The sort order. |
| customList | str | The custom sort list. |

**Returns:** None

### addKey(int, int, int, Any) {#addkey_2}

Adds sorted column index and sort order with custom sort list.

```python
def addKey(self, key : int, type : int, order : int, customList : Any) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| key | int | The sorted column index(absolute position, column A is 0, B is 1, ...) |
| type | int | SortOnType. The sorted value type. |
| order | int | SortOrder. The sort order. |
| customList | Any | The custom sort list. |

**Returns:** None

### addKey(int, int, list[str]) {#addkey_3}

Adds sorted column index and sort order with custom sort list.

```python
def addKey(self, key : int, order : int, customList : list[str]) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| key | int | The sorted column index(absolute position, column A is 0, B is 1, ...) |
| order | int | SortOrder. The sort order. |
| customList | list[str] | The custom sort list. |

**Returns:** None

### clear() {#clear}

Clear all settings.

```python
def clear(self) -> None
```

**Returns:** None

### getCaseSensitive() {#getcasesensitive}

Gets whether case sensitive when comparing string.

```python
def getCaseSensitive(self) -> bool
```

**Returns:** bool

### getKey1() {#getkey1}

Represents first sorted column index(absolute position, column A is 0, B is 1, ...).

```python
def getKey1(self) -> int
```

**Returns:** int

### getKey2() {#getkey2}

Represents second sorted column index(absolute position, column A is 0, B is 1, ...).

```python
def getKey2(self) -> int
```

**Returns:** int

### getKey3() {#getkey3}

Represents third sorted column index(absolute position, column A is 0, B is 1, ...).

```python
def getKey3(self) -> int
```

**Returns:** int

### getKeys() {#getkeys}

Gets the key list of data sorter.

```python
def getKeys(self) -> DataSorterKeyCollection
```

**Returns:** [DataSorterKeyCollection](../../../asposecells.api/datasorterkeycollection/)

### getOrder1() {#getorder1}

Represents sort order of the first key. See SortOrder

```python
def getOrder1(self) -> int
```

**Returns:** int

### getOrder2() {#getorder2}

Represents sort order of the second key. See SortOrder

```python
def getOrder2(self) -> int
```

**Returns:** int

### getOrder3() {#getorder3}

Represents sort order of the third key. See SortOrder

```python
def getOrder3(self) -> int
```

**Returns:** int

### getSortAsNumber() {#getsortasnumber}

Indicates whether sorting anything that looks like a number.

```python
def getSortAsNumber(self) -> bool
```

**Returns:** bool

### getSortLeftToRight() {#getsortlefttoright}

True means that sorting orientation is from left to right. False means that sorting orientation is from top to bottom. The default value is false.

```python
def getSortLeftToRight(self) -> bool
```

**Returns:** bool

### hasHeaders() {#hasheaders}

Represents whether the range has headers.

```python
def hasHeaders(self) -> bool
```

**Returns:** bool

### setCaseSensitive(bool) {#setcasesensitive}

Sets whether case sensitive when comparing string.

```python
def setCaseSensitive(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setHasHeaders(bool) {#sethasheaders}

Represents whether the range has headers.

```python
def setHasHeaders(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setKey1(int) {#setkey1}

Represents first sorted column index(absolute position, column A is 0, B is 1, ...).

```python
def setKey1(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setKey2(int) {#setkey2}

Represents second sorted column index(absolute position, column A is 0, B is 1, ...).

```python
def setKey2(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setKey3(int) {#setkey3}

Represents third sorted column index(absolute position, column A is 0, B is 1, ...).

```python
def setKey3(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setOrder1(int) {#setorder1}

Represents sort order of the first key. See SortOrder

```python
def setOrder1(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setOrder2(int) {#setorder2}

Represents sort order of the second key. See SortOrder

```python
def setOrder2(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setOrder3(int) {#setorder3}

Represents sort order of the third key. See SortOrder

```python
def setOrder3(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setSortAsNumber(bool) {#setsortasnumber}

Indicates whether sorting anything that looks like a number.

```python
def setSortAsNumber(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setSortLeftToRight(bool) {#setsortlefttoright}

True means that sorting orientation is from left to right. False means that sorting orientation is from top to bottom. The default value is false.

```python
def setSortLeftToRight(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### sort(Cells, int, int, int, int) {#sort}

Sorts the data of the area.

```python
def sort(self, cells : Cells, startRow : int, startColumn : int, endRow : int, endColumn : int) -> list[int]
```

| Parameter | Type | Description |
| --- | --- | --- |
| cells | Cells | The cells contains the data area. |
| startRow | int | The start row of the area. |
| startColumn | int | The start column of the area. |
| endRow | int | The end row of the area. |
| endColumn | int | The end column of the area. |

**Returns:** the original indices(absolute position, for example, column A is 0, B is 1, ...) of the sorted rows/columns. If no rows/columns needs to be moved by this sorting operation, null will be returned.

### sort(Cells, CellArea) {#sort_1}

Sort the data of the area.

```python
def sort(self, cells : Cells, area : CellArea) -> list[int]
```

| Parameter | Type | Description |
| --- | --- | --- |
| cells | Cells | The cells contains the data area. |
| area | CellArea | The area needed to sort |

**Returns:** the original indices(absolute position, for example, column A is 0, B is 1, ...) of the sorted rows/columns. If no rows/columns needs to be moved by this sorting operation, null will be returned.

### sort() {#sort_2}

Sort the data in the range.

```python
def sort(self) -> list[int]
```

**Returns:** list[int]

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

