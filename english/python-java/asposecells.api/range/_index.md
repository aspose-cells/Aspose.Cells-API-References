---
title: "Range Class"
linktitle: "Range"
articleTitle: "Range"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.Range class. Encapsulates the object that represents a range of cells within a spreadsheet."
type: docs
weight: 5820
url: "/python-java/asposecells.api/range/"
keywords: "Range, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## Range class

Encapsulates the object that represents a range of cells within a spreadsheet.

```python
class Range
```

## Constructors

| Name | Description |
| --- | --- |
| [Range](#constructor)(CellArea, Cells) | Initializes a new instance of the Range class. |
| [Range](#constructor_1)(int, int, int, int, Cells) | Initializes a new instance of the Range class. |

## Methods

| Name | Description |
| --- | --- |
| [addHyperlink](#addhyperlink)(str, str, str) | Adds a hyperlink to a specified cell or a range of cells. |
| [applyStyle](#applystyle)(Style, StyleFlag) | Applies formats for a whole range. |
| [autoFill](#autofill)(Range) | Automaticall fill the target range. |
| [autoFill](#autofill_1)(Range, int) | Automaticall fill the target range. |
| [clear](#clear)() | Clears this range. |
| [clearComments](#clearcomments)() | Clears the comments of this range. |
| [clearContents](#clearcontents)() | Clears the contents of this range. |
| [clearFormats](#clearformats)() | Clears the formats of this range. |
| [clearHyperlinks](#clearhyperlinks)(bool) | Only removes hyperlinks. |
| [copy](#copy)(Range, PasteOptions) | Copying the range with paste special options. |
| [copy](#copy_1)(Range) | Copies data (including formulas), formatting, drawing objects etc. from a source range. |
| [copyData](#copydata)(Range) | Copies cell data (including formulas) from a source range. |
| [copyStyle](#copystyle)(Range) | Copies style settings from a source range. |
| [copyValue](#copyvalue)(Range) | Copies cell value from a source range. |
| [get](#get)(int, int) | Gets Cell object in this range. |
| [getAddress](#getaddress)() | Gets address of the range. |
| [getCellOrNull](#getcellornull)(int, int) | Gets Cell object or null in this range. |
| [getColumnCount](#getcolumncount)() | Gets the count of columns in the range. |
| [getColumnWidth](#getcolumnwidth)() | Sets or gets the column width of this range |
| [getCurrentRegion](#getcurrentregion)() | Returns a Range object that represents the current region. The current region is a range bounded by any combination of blank rows and blank columns. |
| [getEntireColumn](#getentirecolumn)() | Gets a Range object that represents the entire column (or columns) that contains the specified range. |
| [getEntireRow](#getentirerow)() | Gets a Range object that represents the entire row (or rows) that contains the specified range. |
| [getFirstColumn](#getfirstcolumn)() | Gets the index of the first column of the range. |
| [getFirstRow](#getfirstrow)() | Gets the index of the first row of the range. |
| [getHeight](#getheight)() | Gets the width of a range in points. |
| [getHyperlinks](#gethyperlinks)() | Gets all hyperlink in the range. |
| [getLeft](#getleft)() | Gets the distance, in points, from the left edge of column A to the left edge of the range. |
| [getName](#getname)() | Gets the name of the range. |
| [getOffset](#getoffset)(int, int) | Gets Range range by offset. |
| [getRefersTo](#getrefersto)() | Gets the range's refers to. |
| [getRowCount](#getrowcount)() | Gets the count of rows in the range. |
| [getRowHeight](#getrowheight)() | Sets or gets the height of rows in this range |
| [getTop](#gettop)() | Gets the distance, in points, from the top edge of row 1 to the top edge of the range. |
| [getValue](#getvalue)() | Gets the value of the range. |
| [getWidth](#getwidth)() | Gets the width of a range in points. |
| [getWorksheet](#getworksheet)() | Gets the Range.getWorksheet()object which contains this range. |
| [intersect](#intersect)(Range) | Returns a Range object that represents the rectangular intersection of two ranges. |
| [isBlank](#isblank)() | Indicates whether the range contains values. |
| [isIntersect](#isintersect)(Range) | Indicates whether the range is intersect. |
| [iterator](#iterator)() | Gets the enumerator for cells in this Range. |
| [merge](#merge)() | Combines a range of cells into a single cell. |
| [moveTo](#moveto)(int, int) | Move the current range to the dest range. |
| [putValue](#putvalue)(str, bool, bool) | Puts a value into the range, if appropriate the value will be converted to other data type and cell's number format will be reset. |
| [setColumnWidth](#setcolumnwidth)(float) | Sets or gets the column width of this range |
| [setInsideBorders](#setinsideborders)(int, int, CellsColor) | Set inside borders of the range. |
| [setName](#setname)(str) | Sets the name of the range. |
| [setOutlineBorder](#setoutlineborder)(int, int, CellsColor) | Sets outline border around a range of cells. |
| [setOutlineBorder](#setoutlineborder_1)(int, int, Color) | Sets outline border around a range of cells. |
| [setOutlineBorders](#setoutlineborders)(int, CellsColor) | Sets the outline borders around a range of cells with same border style and color. |
| [setOutlineBorders](#setoutlineborders_1)(int, Color) | Sets the outline borders around a range of cells with same border style and color. |
| [setOutlineBorders](#setoutlineborders_2)(list[int], list[Color]) | Sets out line borders around a range of cells. |
| [setRowHeight](#setrowheight)(float) | Sets or gets the height of rows in this range |
| [setStyle](#setstyle)(Style, bool) | Apply the cell style. |
| [setStyle](#setstyle_1)(Style) | Sets the style of the range. |
| [setValue](#setvalue)(Any) | Sets the value of the range. |
| [toHtml](#tohtml)(HtmlSaveOptions) | Convert the range to html . |
| [toImage](#toimage)(ImageOrPrintOptions) | Converts the range to image. |
| [toJson](#tojson)(JsonSaveOptions) | Convert the range to JSON value. |
| [toString](#tostring)() | Returns a string represents the current Range object. |
| [transpose](#transpose)() | Transpose (rotate) data from rows to columns or vice versa. |
| [unMerge](#unmerge)() | Unmerges merged cells of this range. |
| [union](#union)(Range) | :deprecated: Use Range.UnionRanges() instead. |
| [unionRang](#unionrang)(Range) | :deprecated: Use Range.UnionRanges() instead. |
| [unionRanges](#unionranges)(list[Range]) | Returns the union result of two ranges. |

### Range(CellArea, Cells) {#constructor}

Initializes a new instance of the Range class.

| Parameter | Type | Description |
| --- | --- | --- |
| cellArea | CellArea |  |
| cells | Cells |  |

### Range(int, int, int, int, Cells) {#constructor_1}

Initializes a new instance of the Range class.

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |
| value2 | int |  |
| value3 | int |  |
| value4 | int |  |
| cells | Cells |  |

### addHyperlink(str, str, str) {#addhyperlink}

Adds a hyperlink to a specified cell or a range of cells.

```python
def addHyperlink(self, address : str, textToDisplay : str, screenTip : str) -> Hyperlink
```

| Parameter | Type | Description |
| --- | --- | --- |
| address | str | Address of the hyperlink. |
| textToDisplay | str | The text to be displayed for the specified hyperlink. |
| screenTip | str | The screenTip text for the specified hyperlink. |

**Returns:** Hyperlink object.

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

### autoFill(Range) {#autofill}

Automaticall fill the target range.

```python
def autoFill(self, target : Range) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| target | Range | the target range. |

**Returns:** None

### autoFill(Range, int) {#autofill_1}

Automaticall fill the target range.

```python
def autoFill(self, target : Range, autoFillType : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| target | Range | The targed range. |
| autoFillType | int | AutoFillType. The auto fill type. |

**Returns:** None

### clear() {#clear}

Clears this range.

```python
def clear(self) -> None
```

**Returns:** None

### clearComments() {#clearcomments}

Clears the comments of this range.

```python
def clearComments(self) -> None
```

**Returns:** None

### clearContents() {#clearcontents}

Clears the contents of this range.

```python
def clearContents(self) -> None
```

**Returns:** None

### clearFormats() {#clearformats}

Clears the formats of this range.

```python
def clearFormats(self) -> None
```

**Returns:** None

### clearHyperlinks(bool) {#clearhyperlinks}

Only removes hyperlinks.

```python
def clearHyperlinks(self, clearFormat : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| clearFormat | bool |  |

**Returns:** None

### copy(Range, PasteOptions) {#copy}

Copying the range with paste special options.

```python
def copy(self, range : Range, options : PasteOptions) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| range | Range | The source range. |
| options | PasteOptions | The paste special options. |

**Returns:** None

### copy(Range) {#copy_1}

Copies data (including formulas), formatting, drawing objects etc. from a source range.

```python
def copy(self, range : Range) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| range | Range | Source Range object. |

**Returns:** None

### copyData(Range) {#copydata}

Copies cell data (including formulas) from a source range.

```python
def copyData(self, range : Range) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| range | Range | Source Range object. |

**Returns:** None

### copyStyle(Range) {#copystyle}

Copies style settings from a source range.

```python
def copyStyle(self, range : Range) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| range | Range | Source Range object. |

**Returns:** None

### copyValue(Range) {#copyvalue}

Copies cell value from a source range.

```python
def copyValue(self, range : Range) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| range | Range | Source Range object. |

**Returns:** None

### get(int, int) {#get}

Gets Cell object in this range.

```python
def get(self, rowOffset : int, columnOffset : int) -> Cell
```

| Parameter | Type | Description |
| --- | --- | --- |
| rowOffset | int | Row offset in this range, zero based. |
| columnOffset | int | Column offset in this range, zero based. |

**Returns:** Cell object.

### getAddress() {#getaddress}

Gets address of the range.

```python
def getAddress(self) -> str
```

**Returns:** str

### getCellOrNull(int, int) {#getcellornull}

Gets Cell object or null in this range.

```python
def getCellOrNull(self, rowOffset : int, columnOffset : int) -> Cell
```

| Parameter | Type | Description |
| --- | --- | --- |
| rowOffset | int | Row offset in this range, zero based. |
| columnOffset | int | Column offset in this range, zero based. |

**Returns:** Cell object.

### getColumnCount() {#getcolumncount}

Gets the count of columns in the range.

```python
def getColumnCount(self) -> int
```

**Returns:** int

### getColumnWidth() {#getcolumnwidth}

Sets or gets the column width of this range

```python
def getColumnWidth(self) -> float
```

**Returns:** float

### getCurrentRegion() {#getcurrentregion}

Returns a Range object that represents the current region. The current region is a range bounded by any combination of blank rows and blank columns.

```python
def getCurrentRegion(self) -> Range
```

**Returns:** [Range](../../../asposecells.api/range/)

### getEntireColumn() {#getentirecolumn}

Gets a Range object that represents the entire column (or columns) that contains the specified range.

```python
def getEntireColumn(self) -> Range
```

**Returns:** [Range](../../../asposecells.api/range/)

### getEntireRow() {#getentirerow}

Gets a Range object that represents the entire row (or rows) that contains the specified range.

```python
def getEntireRow(self) -> Range
```

**Returns:** [Range](../../../asposecells.api/range/)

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

### getHeight() {#getheight}

Gets the width of a range in points.

```python
def getHeight(self) -> float
```

**Returns:** float

### getHyperlinks() {#gethyperlinks}

Gets all hyperlink in the range.

```python
def getHyperlinks(self) -> list[Hyperlink]
```

**Returns:** list[Hyperlink]

### getLeft() {#getleft}

Gets the distance, in points, from the left edge of column A to the left edge of the range.

```python
def getLeft(self) -> float
```

**Returns:** float

### getName() {#getname}

Gets the name of the range.

```python
def getName(self) -> str
```

**Returns:** str

### getOffset(int, int) {#getoffset}

Gets Range range by offset.

```python
def getOffset(self, rowOffset : int, columnOffset : int) -> Range
```

| Parameter | Type | Description |
| --- | --- | --- |
| rowOffset | int | Row offset in this range, zero based. |
| columnOffset | int | Column offset in this range, zero based. |

**Returns:** [Range](../../../asposecells.api/range/)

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

### getRowHeight() {#getrowheight}

Sets or gets the height of rows in this range

```python
def getRowHeight(self) -> float
```

**Returns:** float

### getTop() {#gettop}

Gets the distance, in points, from the top edge of row 1 to the top edge of the range.

```python
def getTop(self) -> float
```

**Returns:** float

### getValue() {#getvalue}

Gets the value of the range.

```python
def getValue(self) -> Any
```

**Returns:** Any

### getWidth() {#getwidth}

Gets the width of a range in points.

```python
def getWidth(self) -> float
```

**Returns:** float

### getWorksheet() {#getworksheet}

Gets the Range.getWorksheet()object which contains this range.

```python
def getWorksheet(self) -> Worksheet
```

**Returns:** [Worksheet](../../../asposecells.api/worksheet/)

### intersect(Range) {#intersect}

Returns a Range object that represents the rectangular intersection of two ranges.

```python
def intersect(self, range : Range) -> Range
```

| Parameter | Type | Description |
| --- | --- | --- |
| range | Range | The intersecting range. |

**Returns:** Returns a Range object

### isBlank() {#isblank}

Indicates whether the range contains values.

```python
def isBlank(self) -> bool
```

**Returns:** bool

### isIntersect(Range) {#isintersect}

Indicates whether the range is intersect.

```python
def isIntersect(self, range : Range) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| range | Range | The range. |

**Returns:** Whether the range is intersect.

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

### moveTo(int, int) {#moveto}

Move the current range to the dest range.

```python
def moveTo(self, destRow : int, destColumn : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| destRow | int | The start row of the dest range. |
| destColumn | int | The start column of the dest range. |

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

### setColumnWidth(float) {#setcolumnwidth}

Sets or gets the column width of this range

```python
def setColumnWidth(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setInsideBorders(int, int, CellsColor) {#setinsideborders}

Set inside borders of the range.

```python
def setInsideBorders(self, borderEdge : int, lineStyle : int, borderColor : CellsColor) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| borderEdge | int | BorderType. Inside borde type, only can be BorderType.VERTICAL and BorderType.HORIZONTAL. |
| lineStyle | int | CellBorderType. The border style. |
| borderColor | CellsColor | The color of the border. |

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

### setOutlineBorder(int, int, CellsColor) {#setoutlineborder}

Sets outline border around a range of cells.

```python
def setOutlineBorder(self, borderEdge : int, borderStyle : int, borderColor : CellsColor) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| borderEdge | int | BorderType. Border edge. |
| borderStyle | int | CellBorderType. Border style. |
| borderColor | CellsColor | Border color. |

**Returns:** None

### setOutlineBorder(int, int, Color) {#setoutlineborder_1}

Sets outline border around a range of cells.

```python
def setOutlineBorder(self, borderEdge : int, borderStyle : int, borderColor : Color) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| borderEdge | int | BorderType. Border edge. |
| borderStyle | int | CellBorderType. Border style. |
| borderColor | Color | Border color. |

**Returns:** None

### setOutlineBorders(int, CellsColor) {#setoutlineborders}

Sets the outline borders around a range of cells with same border style and color.

```python
def setOutlineBorders(self, borderStyle : int, borderColor : CellsColor) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| borderStyle | int | CellBorderType. Border style. |
| borderColor | CellsColor | Border color. |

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

### setOutlineBorders(list[int], list[Color]) {#setoutlineborders_2}

Sets out line borders around a range of cells.

```python
def setOutlineBorders(self, borderStyles : list[int], borderColors : list[Color]) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| borderStyles | list[int] | CellBorderType. Border styles. |
| borderColors | list[Color] | Border colors. |

**Returns:** None

### setRowHeight(float) {#setrowheight}

Sets or gets the height of rows in this range

```python
def setRowHeight(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setStyle(Style, bool) {#setstyle}

Apply the cell style.

```python
def setStyle(self, style : Style, explicitFlag : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| style | Style | The cell style. |
| explicitFlag | bool | True, only overwriting formatting which is explicitly set. |

**Returns:** None

### setStyle(Style) {#setstyle_1}

Sets the style of the range.

```python
def setStyle(self, style : Style) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| style | Style | The Style object. |

**Returns:** None

### setValue(Any) {#setvalue}

Sets the value of the range.

```python
def setValue(self, value : Any) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Any |  |

**Returns:** None

### toHtml(HtmlSaveOptions) {#tohtml}

Convert the range to html .

```python
def toHtml(self, saveOptions : HtmlSaveOptions) -> list[int]
```

| Parameter | Type | Description |
| --- | --- | --- |
| saveOptions | HtmlSaveOptions | Options for coverting range to html. |

**Returns:** list[int]

### toImage(ImageOrPrintOptions) {#toimage}

Converts the range to image.

```python
def toImage(self, options : ImageOrPrintOptions) -> list[int]
```

| Parameter | Type | Description |
| --- | --- | --- |
| options | ImageOrPrintOptions | The options for converting this range to image |

**Returns:** list[int]

### toJson(JsonSaveOptions) {#tojson}

Convert the range to JSON value.

```python
def toJson(self, options : JsonSaveOptions) -> str
```

| Parameter | Type | Description |
| --- | --- | --- |
| options | JsonSaveOptions | The options of converting |

**Returns:** str

### toString() {#tostring}

Returns a string represents the current Range object.

```python
def toString(self) -> str
```

**Returns:** str

### transpose() {#transpose}

Transpose (rotate) data from rows to columns or vice versa.

```python
def transpose(self) -> None
```

**Returns:** None

### unMerge() {#unmerge}

Unmerges merged cells of this range.

```python
def unMerge(self) -> None
```

**Returns:** None

### union(Range) {#union}

:deprecated: Use Range.UnionRanges() instead.

```python
def union(self, range : Range) -> list[Any]
```

| Parameter | Type | Description |
| --- | --- | --- |
| range | Range |  |

**Returns:** list[Any]

### unionRang(Range) {#unionrang}

:deprecated: Use Range.UnionRanges() instead.

```python
def unionRang(self, range : Range) -> list[Range]
```

| Parameter | Type | Description |
| --- | --- | --- |
| range | Range |  |

**Returns:** list[Range]

### unionRanges(list[Range]) {#unionranges}

Returns the union result of two ranges.

```python
def unionRanges(self, ranges : list[Range]) -> UnionRange
```

| Parameter | Type | Description |
| --- | --- | --- |
| ranges | list[Range] | The range |

**Returns:** The union of two ranges.

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

