---
title: "UnionRange Class"
linktitle: "UnionRange"
articleTitle: "UnionRange"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.UnionRange class. Represents union range."
type: docs
weight: 7840
url: "/python-java/asposecells.api/unionrange/"
keywords: "UnionRange, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## UnionRange class

Represents union range.

```python
class UnionRange
```

## Methods

| Name | Description |
| --- | --- |
| [applyStyle](#applystyle)(Style, StyleFlag) | Applies formats for a whole range. |
| [copy](#copy)(UnionRange, PasteOptions) | Copying the range with paste special options. |
| [getCellCount](#getcellcount)() | Gets all cell count in the range. |
| [getColumnCount](#getcolumncount)() | Gets the count of rows in the range. |
| [getFirstColumn](#getfirstcolumn)() | Gets the index of the first column of the range. |
| [getFirstRow](#getfirstrow)() | Gets the index of the first row of the range. |
| [getHyperlinks](#gethyperlinks)() | Gets all hyperlink in the range. |
| [getName](#getname)() | Gets the name of the range. |
| [getRangeCount](#getrangecount)() | Gets the count of the ranges. |
| [getRanges](#getranges)() | Gets all union ranges. |
| [getRefersTo](#getrefersto)() | Gets the range's refers to. |
| [getRowCount](#getrowcount)() | Gets the count of rows in the range. |
| [getValue](#getvalue)() | Gets the values of the range. |
| [hasRange](#hasrange)() | Indicates whether this has range. |
| [intersect](#intersect)(str) | Intersects another range. |
| [intersect](#intersect_1)(UnionRange) | Intersects another range. |
| [intersect](#intersect_2)(list[Range]) | Intersects another range. |
| [iterator](#iterator)() | Gets the enumerator for cells in this Range. |
| [merge](#merge)() | Combines a range of cells into a single cell. |
| [putValue](#putvalue)(str, bool, bool) | Puts a value into the range, if appropriate the value will be converted to other data type and cell's number format will be reset. |
| [setName](#setname)(str) | Sets the name of the range. |
| [setOutlineBorders](#setoutlineborders)(list[int], list[Color]) | Sets out line borders around a range of cells. |
| [setOutlineBorders](#setoutlineborders_1)(int, Color) | Sets the outline borders around a range of cells with same border style and color. |
| [setStyle](#setstyle)(Style) | Sets the style of the range. |
| [setValue](#setvalue)(Any) | Sets the values of the range. |
| [unMerge](#unmerge)() | Unmerges merged cells of this range. |
| [union](#union)(str) | Union another range. |
| [union](#union_1)(UnionRange) | Union another range. |
| [union](#union_2)(list[Range]) | Union the ranges. |

### applyStyle(Style, StyleFlag) {#applystyle}

Applies formats for a whole range.

```python
def applyStyle(self, style : Style, flag : StyleFlag) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| style | Style | The style object which will be applied. |
| flag | StyleFlag | Flags which indicates applied formatting properties. |

**Returns:** None

### copy(UnionRange, PasteOptions) {#copy}

Copying the range with paste special options.

```python
def copy(self, range : UnionRange, options : PasteOptions) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| range | UnionRange | The source range. |
| options | PasteOptions | The paste special options. |

**Returns:** None

### getCellCount() {#getcellcount}

Gets all cell count in the range.

```python
def getCellCount(self) -> int
```

**Returns:** int

### getColumnCount() {#getcolumncount}

Gets the count of rows in the range.

```python
def getColumnCount(self) -> int
```

**Returns:** int

### getFirstColumn() {#getfirstcolumn}

Gets the index of the first column of the range.

```python
def getFirstColumn(self) -> int
```

**Returns:** int

### getFirstRow() {#getfirstrow}

Gets the index of the first row of the range.

```python
def getFirstRow(self) -> int
```

**Returns:** int

### getHyperlinks() {#gethyperlinks}

Gets all hyperlink in the range.

```python
def getHyperlinks(self) -> list[Hyperlink]
```

**Returns:** list[Hyperlink]

### getName() {#getname}

Gets the name of the range.

```python
def getName(self) -> str
```

**Returns:** str

### getRangeCount() {#getrangecount}

Gets the count of the ranges.

```python
def getRangeCount(self) -> int
```

**Returns:** int

### getRanges() {#getranges}

Gets all union ranges.

```python
def getRanges(self) -> list[Range]
```

**Returns:** list[Range]

### getRefersTo() {#getrefersto}

Gets the range's refers to.

```python
def getRefersTo(self) -> str
```

**Returns:** str

### getRowCount() {#getrowcount}

Gets the count of rows in the range.

```python
def getRowCount(self) -> int
```

**Returns:** int

### getValue() {#getvalue}

Gets the values of the range.

```python
def getValue(self) -> Any
```

**Returns:** Any

### hasRange() {#hasrange}

Indicates whether this has range.

```python
def hasRange(self) -> bool
```

**Returns:** bool

### intersect(str) {#intersect}

Intersects another range.

```python
def intersect(self, range : str) -> UnionRange
```

| Parameter | Type | Description |
| --- | --- | --- |
| range | str | The range. |

**Returns:** [UnionRange](../../../asposecells.api/unionrange/)

### intersect(UnionRange) {#intersect_1}

Intersects another range.

```python
def intersect(self, unionRange : UnionRange) -> UnionRange
```

| Parameter | Type | Description |
| --- | --- | --- |
| unionRange | UnionRange | The range. |

**Returns:** [UnionRange](../../../asposecells.api/unionrange/)

### intersect(list[Range]) {#intersect_2}

Intersects another range.

```python
def intersect(self, ranges : list[Range]) -> UnionRange
```

| Parameter | Type | Description |
| --- | --- | --- |
| ranges | list[Range] | The range. |

**Returns:** [UnionRange](../../../asposecells.api/unionrange/)

### iterator() {#iterator}

Gets the enumerator for cells in this Range.

```python
def iterator(self) -> Iterator
```

**Returns:** [Iterator](https://docs.oracle.com/javase/8/docs/api/java/util/Iterator.html)

### merge() {#merge}

Combines a range of cells into a single cell.

```python
def merge(self) -> None
```

**Returns:** None

### putValue(str, bool, bool) {#putvalue}

Puts a value into the range, if appropriate the value will be converted to other data type and cell's number format will be reset.

```python
def putValue(self, stringValue : str, isConverted : bool, setStyle : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| stringValue | str | Input value |
| isConverted | bool | True: converted to other data type if appropriate. |
| setStyle | bool | True: set the number format to cell's style when converting to other data type |

**Returns:** None

### setName(str) {#setname}

Sets the name of the range.

```python
def setName(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setOutlineBorders(list[int], list[Color]) {#setoutlineborders}

Sets out line borders around a range of cells.

```python
def setOutlineBorders(self, borderStyles : list[int], borderColors : list[Color]) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| borderStyles | list[int] | CellBorderType. Border styles. |
| borderColors | list[Color] | Border colors. |

**Returns:** None

### setOutlineBorders(int, Color) {#setoutlineborders_1}

Sets the outline borders around a range of cells with same border style and color.

```python
def setOutlineBorders(self, borderStyle : int, borderColor : Color) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| borderStyle | int | CellBorderType. Border style. |
| borderColor | Color | Border color. |

**Returns:** None

### setStyle(Style) {#setstyle}

Sets the style of the range.

```python
def setStyle(self, style : Style) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| style | Style | The Style object. |

**Returns:** None

### setValue(Any) {#setvalue}

Sets the values of the range.

```python
def setValue(self, value : Any) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Any |  |

**Returns:** None

### unMerge() {#unmerge}

Unmerges merged cells of this range.

```python
def unMerge(self) -> None
```

**Returns:** None

### union(str) {#union}

Union another range.

```python
def union(self, range : str) -> UnionRange
```

| Parameter | Type | Description |
| --- | --- | --- |
| range | str | The range. |

**Returns:** [UnionRange](../../../asposecells.api/unionrange/)

### union(UnionRange) {#union_1}

Union another range.

```python
def union(self, unionRange : UnionRange) -> UnionRange
```

| Parameter | Type | Description |
| --- | --- | --- |
| unionRange | UnionRange | The range. |

**Returns:** [UnionRange](../../../asposecells.api/unionrange/)

### union(list[Range]) {#union_2}

Union the ranges.

```python
def union(self, ranges : list[Range]) -> UnionRange
```

| Parameter | Type | Description |
| --- | --- | --- |
| ranges | list[Range] | The ranges. |

**Returns:** [UnionRange](../../../asposecells.api/unionrange/)

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

