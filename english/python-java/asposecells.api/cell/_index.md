---
title: "Cell Class"
linktitle: "Cell"
articleTitle: "Cell"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.Cell class. Encapsulates the object that represents a single Workbook cell."
type: docs
weight: 590
url: "/python-java/asposecells.api/cell/"
keywords: "Cell, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## Cell class

Encapsulates the object that represents a single [Workbook](../workbook/) cell.

```python
class Cell
```

## Methods

| Name | Description |
| --- | --- |
| [calculate](#calculate)(CalculationOptions) | Calculates the formula of the cell. |
| [characters](#characters)(int, int) | Returns a Characters object that represents a range of characters within the cell text. |
| [containsExternalLink](#containsexternallink)() | Indicates whether this cell contains an external link. Only applies when the cell is a formula cell. |
| [copy](#copy)(Cell) | Copies data from a source cell. |
| [equals](#equals)(Any) | Checks whether this object refers to the same cell with another. |
| [equals](#equals_1)(Cell) | Checks whether this object refers to the same cell with another cell object. |
| [getArrayRange](#getarrayrange)() | Gets the array range if the cell's formula is an array formula. |
| [getBoolValue](#getboolvalue)() | Gets the boolean value contained in the cell. |
| [getCharacters](#getcharacters)() | Returns all Characters objects that represents a range of characters within the cell text. |
| [getCharacters](#getcharacters_1)(bool) | Returns all Characters objects that represents a range of characters within the cell text. |
| [getColumn](#getcolumn)() | Gets column number (zero based) of the cell. |
| [getComment](#getcomment)() | Gets the comment of this cell. |
| [getConditionalFormattingResult](#getconditionalformattingresult)() | Get the result of the conditional formatting. |
| [getDateTimeValue](#getdatetimevalue)() | Gets the DateTime value contained in the cell. |
| [getDependents](#getdependents)(bool) | Get all cells whose formula references to this cell directly. |
| [getDependentsInCalculation](#getdependentsincalculation)(bool) | Gets all cells whose calculated result depends on this cell. |
| [getDisplayStringValue](#getdisplaystringvalue)() | Gets the formatted string value of this cell by cell's display style. |
| [getDisplayStyle](#getdisplaystyle)() | Gets the display style of this cell. |
| [getDisplayStyle](#getdisplaystyle_1)(bool) | Gets the display style of this cell. |
| [getDisplayStyle](#getdisplaystyle_2)(int) | Gets the display style of this cell. |
| [getDoubleValue](#getdoublevalue)() | Gets the double value contained in the cell. |
| [getEmbeddedImage](#getembeddedimage)() | Gets the embedded image in the cell. |
| [getFloatValue](#getfloatvalue)() | Gets the float value contained in the cell. |
| [getFormatConditions](#getformatconditions)() | Gets format conditions which applies to this cell. |
| [getFormula](#getformula)() | Gets a formula of the Cell. |
| [getFormula](#getformula_1)(bool, bool) | Get the formula of this cell. |
| [getFormulaLocal](#getformulalocal)() | Get the locale formatted formula of the cell. |
| [getHeightOfValue](#getheightofvalue)() | Gets the height of the value in unit of pixels. |
| [getHtmlString](#gethtmlstring)() | Gets the html string which contains data and some formats in this cell. |
| [getHtmlString](#gethtmlstring_1)(bool) | Gets the html string which contains data and some formats in this cell. |
| [getIntValue](#getintvalue)() | Gets the integer value contained in the cell. |
| [getLeafs](#getleafs)() | :deprecated: Use GetDependentsInCalculation(bool) instead. |
| [getLeafs](#getleafs_1)(bool) | :deprecated: Use GetDependentsInCalculation(bool) instead. |
| [getMergedRange](#getmergedrange)() | Returns a Range object which represents a merged range. |
| [getName](#getname)() | Gets the name of the cell. |
| [getNumberCategoryType](#getnumbercategorytype)() | Represents the category type of this cell's number formatting. See NumberCategoryType |
| [getPicture](#getpicture)() | Gets a Picture instance to represent the embedded image in this cell or null if there is no embedded image for this cell. |
| [getPrecedents](#getprecedents)() | Gets all references appearing in this cell's formula. |
| [getPrecedentsInCalculation](#getprecedentsincalculation)() | Gets all precedents(reference to cells in current workbook) used by this cell's formula while calculating it. |
| [getR1C1Formula](#getr1c1formula)() | Gets a R1C1 formula of the Cell. |
| [getRichValue](#getrichvalue)() | Gets rich value of the cell. |
| [getRow](#getrow)() | Gets row number (zero based) of the cell. |
| [getSharedStyleIndex](#getsharedstyleindex)() | Gets cell's shared style index in the style pool. |
| [getStringValue](#getstringvalue)(int) | Gets the string value by specific formatted strategy. |
| [getStringValue](#getstringvalue_1)() | Gets the string value contained in the cell. If the type of this cell is string, then return the string value itself. For other cell types, the formatted string value (formatted with the specified style of this cell) will be returned. The formatted cell value is same with what you can get from excel when copying a cell as text(such as copying cell to text editor or exporting to csv). |
| [getStringValueWithoutFormat](#getstringvaluewithoutformat)() | :deprecated: Use GetStringValue(CellValueFormatStrategy) with CellValueFormatStrategy.None instead. |
| [getStyle](#getstyle)() | Gets the cell style. |
| [getStyle](#getstyle_1)(bool) | If checkBorders is true, check whether other cells' borders will effect the style of this cell. |
| [getTable](#gettable)() | Gets the table which contains this cell. |
| [getType](#gettype)() | Represents cell value type. See CellValueType |
| [getValidation](#getvalidation)() | Gets the validation applied to this cell. |
| [getValidationValue](#getvalidationvalue)() | Gets the value of validation which applied to this cell. |
| [getValue](#getvalue)() | Gets the value contained in this cell. |
| [getWidthOfValue](#getwidthofvalue)() | Gets the width of the value in unit of pixels. |
| [getWorksheet](#getworksheet)() | Gets the parent worksheet. |
| [hasCustomFunction](#hascustomfunction)() | Checks whether there is custom function(unsupported function) in this cell's formula. |
| [hasCustomStyle](#hascustomstyle)() | Indicates whether this cell has custom style settings(different from the default one inherited from corresponding row, column, or workbook). |
| [hashCode](#hashcode)() | Serves as a hash function for a particular type. |
| [insertText](#inserttext)(int, str) | Insert some characters to the cell. If the cell is rich formatted, this method could keep the original formatting. |
| [isArrayFormula](#isarrayformula)() | Indicates whether the cell formula is an array formula. |
| [isArrayHeader](#isarrayheader)() | Indicates the cell's formula is an array formula and it is the first cell of the array. |
| [isCheckBoxStyle](#ischeckboxstyle)() | Indicates whether setting this cell as a check box. |
| [isDynamicArrayFormula](#isdynamicarrayformula)() | Indicates whether the cell's formula is dynamic array formula(true) or legacy array formula(false). |
| [isErrorValue](#iserrorvalue)() | Checks if the value of this cell is an error. |
| [isFormula](#isformula)() | Represents if the specified cell contains formula. |
| [isInArray](#isinarray)() | :deprecated: Use IsArrayFormula instead. |
| [isInTable](#isintable)() | :deprecated: Use IsTableFormula instead. |
| [isMerged](#ismerged)() | Checks if a cell is part of a merged range or not. |
| [isNumericValue](#isnumericvalue)() | Indicates whether the value of this cell is numeric(int, double and datetime) |
| [isRichText](#isrichtext)() | Indicates whether the string value of this cell is a rich formatted text. |
| [isSharedFormula](#issharedformula)() | Indicates whether the cell formula is part of shared formula. |
| [isStyleSet](#isstyleset)() | Indicates if the cell's style is set. If return false, it means this cell has a default cell format. |
| [isTableFormula](#istableformula)() | Indicates whether this cell is part of table formula. |
| [putValue](#putvalue)(bool) | Puts a boolean value into the cell. |
| [putValue](#putvalue_1)(int) | Puts an integer value into the cell. |
| [putValue](#putvalue_2)(float) | Puts a double value into the cell. |
| [putValue](#putvalue_3)(str, bool, bool) | Puts a value into the cell, if appropriate the value will be converted to other data type and cell's number format will be reset. |
| [putValue](#putvalue_4)(str, bool) | Puts a string value into the cell and converts the value to other data type if appropriate. |
| [putValue](#putvalue_5)(str) | Puts a string value into the cell. |
| [putValue](#putvalue_6)(DateTime) | Puts a DateTime value into the cell. |
| [putValue](#putvalue_7)(Any) | Puts an object value into the cell. |
| [removeArrayFormula](#removearrayformula)(bool) | Remove array formula. |
| [replace](#replace)(str, str, ReplaceOptions) | Replace text of the cell with options. |
| [setArrayFormula](#setarrayformula)(str, int, int, bool, bool) | :deprecated: Use FormulaParseOptions for more options instead. |
| [setArrayFormula](#setarrayformula_1)(str, int, int) | Sets an array formula(legacy array formula entered via CTRL+SHIFT+ENTER in MS Excel) to a range of cells. |
| [setArrayFormula](#setarrayformula_2)(str, int, int, FormulaParseOptions) | Sets an array formula to a range of cells. |
| [setArrayFormula](#setarrayformula_3)(str, int, int, FormulaParseOptions, list[list[Any]]) | Sets an array formula to a range of cells. |
| [setCharacters](#setcharacters)(list[FontSetting]) | Sets rich text format of the cell. |
| [setCheckBoxStyle](#setcheckboxstyle)(bool) | Indicates whether setting this cell as a check box. |
| [setDynamicArrayFormula](#setdynamicarrayformula)(str, FormulaParseOptions, bool) | Sets dynamic array formula and make the formula spill into neighboring cells if possible. |
| [setDynamicArrayFormula](#setdynamicarrayformula_1)(str, FormulaParseOptions, list[list[Any]], bool, bool) | Sets dynamic array formula and make the formula spill into neighboring cells if possible. |
| [setDynamicArrayFormula](#setdynamicarrayformula_2)(str, FormulaParseOptions, list[list[Any]], bool, bool, CalculationOptions) | Sets dynamic array formula and make the formula spill into neighboring cells if possible. |
| [setEmbeddedImage](#setembeddedimage)(list[int]) | Sets the embedded image in the cell. |
| [setFormula](#setformula)(str) | Sets a formula of the Cell. |
| [setFormula](#setformula_1)(str, Any) | Set the formula and the value(calculated result) of the formula. |
| [setFormula](#setformula_2)(str, FormulaParseOptions) | Set the formula and the value(calculated result) of the formula. |
| [setFormula](#setformula_3)(str, bool, bool, Any) | :deprecated: Use FormulaParseOptions for more options instead. |
| [setFormula](#setformula_4)(str, FormulaParseOptions, Any) | Set the formula and the value(calculated result) of the formula. |
| [setFormulaLocal](#setformulalocal)(str) | Get the locale formatted formula of the cell. |
| [setHtmlString](#sethtmlstring)(str) | Sets the html string which contains data and some formats in this cell. |
| [setR1C1Formula](#setr1c1formula)(str) | Sets a R1C1 formula of the Cell. |
| [setSharedFormula](#setsharedformula)(str, int, int, bool, bool) | :deprecated: Use FormulaParseOptions for more options instead. |
| [setSharedFormula](#setsharedformula_1)(str, int, int) | Sets shared formulas to a range of cells. |
| [setSharedFormula](#setsharedformula_2)(str, int, int, FormulaParseOptions) | Sets shared formulas to a range of cells. |
| [setSharedFormula](#setsharedformula_3)(str, int, int, FormulaParseOptions, list[list[Any]]) | Sets shared formulas to a range of cells. |
| [setStyle](#setstyle)(Style) | Sets the cell style. |
| [setStyle](#setstyle_1)(Style, bool) | Apply the changed property of style to the cell. |
| [setStyle](#setstyle_2)(Style, StyleFlag) | Apply the cell style based on flags. |
| [setTableFormula](#settableformula)(int, int, str, str, list[list[Any]]) | Create two-variable data table for given range starting from this cell. |
| [setTableFormula](#settableformula_1)(int, int, str, bool, list[list[Any]]) | Create one-variable data table for given range starting from this cell. |
| [setTableFormula](#settableformula_2)(int, int, int, int, int, int, list[list[Any]]) | Create two-variable data table for given range starting from this cell. |
| [setTableFormula](#settableformula_3)(int, int, int, int, bool, list[list[Any]]) | Create one-variable data table for given range starting from this cell. |
| [setValue](#setvalue)(Any) | Sets the value contained in this cell. |
| [toJson](#tojson)() | Convert Cell to JSON struct data. |
| [toString](#tostring)() | Returns a string represents the current Cell object. |

### calculate(CalculationOptions) {#calculate}

Calculates the formula of the cell.

```python
def calculate(self, options : CalculationOptions) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| options | CalculationOptions | Options for calculation |

**Returns:** None

### characters(int, int) {#characters}

Returns a Characters object that represents a range of characters within the cell text.

```python
def characters(self, startIndex : int, length : int) -> FontSetting
```

| Parameter | Type | Description |
| --- | --- | --- |
| startIndex | int | The index of the start of the character. |
| length | int | The number of characters. |

**Returns:** Characters object.

### containsExternalLink() {#containsexternallink}

Indicates whether this cell contains an external link. Only applies when the cell is a formula cell.

```python
def containsExternalLink(self) -> bool
```

**Returns:** bool

### copy(Cell) {#copy}

Copies data from a source cell.

```python
def copy(self, cell : Cell) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| cell | Cell | Source Cell object. |

**Returns:** None

### equals(Any) {#equals}

Checks whether this object refers to the same cell with another.

```python
def equals(self, obj : Any) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj | Any | another object |

**Returns:** true if two objects refers to the same cell.

### equals(Cell) {#equals_1}

Checks whether this object refers to the same cell with another cell object.

```python
def equals(self, cell : Cell) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| cell | Cell | another cell object |

**Returns:** true if two cell objects refers to the same cell.

### getArrayRange() {#getarrayrange}

Gets the array range if the cell's formula is an array formula.

```python
def getArrayRange(self) -> CellArea
```

**Returns:** [CellArea](../../../asposecells.api/cellarea/)

### getBoolValue() {#getboolvalue}

Gets the boolean value contained in the cell.

```python
def getBoolValue(self) -> bool
```

**Returns:** bool

### getCharacters() {#getcharacters}

Returns all Characters objects that represents a range of characters within the cell text.

```python
def getCharacters(self) -> list[FontSetting]
```

**Returns:** list[FontSetting]

### getCharacters(bool) {#getcharacters_1}

Returns all Characters objects that represents a range of characters within the cell text.

```python
def getCharacters(self, flag : bool) -> list[FontSetting]
```

| Parameter | Type | Description |
| --- | --- | --- |
| flag | bool | Indicates whether applying table style to the cell if the cell is in the table. |

**Returns:** All Characters objects

### getColumn() {#getcolumn}

Gets column number (zero based) of the cell.

```python
def getColumn(self) -> int
```

**Returns:** int

### getComment() {#getcomment}

Gets the comment of this cell.

```python
def getComment(self) -> Comment
```

**Returns:** [Comment](../../../asposecells.api/comment/)

### getConditionalFormattingResult() {#getconditionalformattingresult}

Get the result of the conditional formatting.

```python
def getConditionalFormattingResult(self) -> ConditionalFormattingResult
```

**Returns:** [ConditionalFormattingResult](../../../asposecells.api/conditionalformattingresult/)

### getDateTimeValue() {#getdatetimevalue}

Gets the DateTime value contained in the cell.

```python
def getDateTimeValue(self) -> DateTime
```

**Returns:** [DateTime](../../../asposecells.api/datetime/)

### getDependents(bool) {#getdependents}

Get all cells whose formula references to this cell directly.

```python
def getDependents(self, isAll : bool) -> list[Cell]
```

| Parameter | Type | Description |
| --- | --- | --- |
| isAll | bool | Indicates whether check formulas in other worksheets |

**Returns:** list[Cell]

### getDependentsInCalculation(bool) {#getdependentsincalculation}

Gets all cells whose calculated result depends on this cell.

```python
def getDependentsInCalculation(self, recursive : bool) -> Iterator
```

| Parameter | Type | Description |
| --- | --- | --- |
| recursive | bool | Whether returns those dependents which do not reference to this cell directly |

**Returns:** Enumerator to enumerate all dependents(Cell objects)

### getDisplayStringValue() {#getdisplaystringvalue}

Gets the formatted string value of this cell by cell's display style.

```python
def getDisplayStringValue(self) -> str
```

**Returns:** str

### getDisplayStyle() {#getdisplaystyle}

Gets the display style of this cell.

```python
def getDisplayStyle(self) -> Style
```

**Returns:** [Style](../../../asposecells.api/style/)

### getDisplayStyle(bool) {#getdisplaystyle_1}

Gets the display style of this cell.

```python
def getDisplayStyle(self, includeMergedBorders : bool) -> Style
```

| Parameter | Type | Description |
| --- | --- | --- |
| includeMergedBorders | bool | Indicates whether checking borders of merged cells. |

**Returns:** display style of this cell

### getDisplayStyle(int) {#getdisplaystyle_2}

Gets the display style of this cell.

```python
def getDisplayStyle(self, adjacentBorders : int) -> Style
```

| Parameter | Type | Description |
| --- | --- | --- |
| adjacentBorders | int | BorderType. |

**Returns:** display style of this cell

### getDoubleValue() {#getdoublevalue}

Gets the double value contained in the cell.

```python
def getDoubleValue(self) -> float
```

**Returns:** float

### getEmbeddedImage() {#getembeddedimage}

Gets the embedded image in the cell.

```python
def getEmbeddedImage(self) -> list[int]
```

**Returns:** list[int]

### getFloatValue() {#getfloatvalue}

Gets the float value contained in the cell.

```python
def getFloatValue(self) -> float
```

**Returns:** float

### getFormatConditions() {#getformatconditions}

Gets format conditions which applies to this cell.

```python
def getFormatConditions(self) -> list[FormatConditionCollection]
```

**Returns:** list[FormatConditionCollection]

### getFormula() {#getformula}

Gets a formula of the Cell.

```python
def getFormula(self) -> str
```

**Returns:** str

### getFormula(bool, bool) {#getformula_1}

Get the formula of this cell.

```python
def getFormula(self, isR1C1 : bool, isLocal : bool) -> str
```

| Parameter | Type | Description |
| --- | --- | --- |
| isR1C1 | bool | Whether the formula needs to be formatted as R1C1. |
| isLocal | bool | Whether the formula needs to be formatted by locale. |

**Returns:** the formula of this cell.

### getFormulaLocal() {#getformulalocal}

Get the locale formatted formula of the cell.

```python
def getFormulaLocal(self) -> str
```

**Returns:** str

### getHeightOfValue() {#getheightofvalue}

Gets the height of the value in unit of pixels.

```python
def getHeightOfValue(self) -> int
```

**Returns:** int

### getHtmlString() {#gethtmlstring}

Gets the html string which contains data and some formats in this cell.

```python
def getHtmlString(self) -> str
```

**Returns:** str

### getHtmlString(bool) {#gethtmlstring_1}

Gets the html string which contains data and some formats in this cell.

```python
def getHtmlString(self, html5 : bool) -> str
```

| Parameter | Type | Description |
| --- | --- | --- |
| html5 | bool | Indicates whether the value is compatible for html5 |

**Returns:** str

### getIntValue() {#getintvalue}

Gets the integer value contained in the cell.

```python
def getIntValue(self) -> int
```

**Returns:** int

### getLeafs() {#getleafs}

:deprecated: Use GetDependentsInCalculation(bool) instead.

```python
def getLeafs(self) -> Iterator
```

**Returns:** [Iterator](https://docs.oracle.com/javase/8/docs/api/java/util/Iterator.html)

### getLeafs(bool) {#getleafs_1}

:deprecated: Use GetDependentsInCalculation(bool) instead.

```python
def getLeafs(self, recursive : bool) -> Iterator
```

| Parameter | Type | Description |
| --- | --- | --- |
| recursive | bool |  |

**Returns:** [Iterator](https://docs.oracle.com/javase/8/docs/api/java/util/Iterator.html)

### getMergedRange() {#getmergedrange}

Returns a Range object which represents a merged range.

```python
def getMergedRange(self) -> Range
```

**Returns:** [Range](../../../asposecells.api/range/)

### getName() {#getname}

Gets the name of the cell.

```python
def getName(self) -> str
```

**Returns:** str

### getNumberCategoryType() {#getnumbercategorytype}

Represents the category type of this cell's number formatting. See NumberCategoryType

```python
def getNumberCategoryType(self) -> int
```

**Returns:** int

### getPicture() {#getpicture}

Gets a Picture instance to represent the embedded image in this cell or null if there is no embedded image for this cell.

```python
def getPicture(self) -> Picture
```

**Returns:** [Picture](../../../asposecells.api/picture/)

### getPrecedents() {#getprecedents}

Gets all references appearing in this cell's formula.

```python
def getPrecedents(self) -> ReferredAreaCollection
```

**Returns:** [ReferredAreaCollection](../../../asposecells.api/referredareacollection/)

### getPrecedentsInCalculation() {#getprecedentsincalculation}

Gets all precedents(reference to cells in current workbook) used by this cell's formula while calculating it.

```python
def getPrecedentsInCalculation(self) -> Iterator
```

**Returns:** [Iterator](https://docs.oracle.com/javase/8/docs/api/java/util/Iterator.html)

### getR1C1Formula() {#getr1c1formula}

Gets a R1C1 formula of the Cell.

```python
def getR1C1Formula(self) -> str
```

**Returns:** str

### getRichValue() {#getrichvalue}

Gets rich value of the cell.

```python
def getRichValue(self) -> CellRichValue
```

**Returns:** [CellRichValue](../../../asposecells.api/cellrichvalue/)

### getRow() {#getrow}

Gets row number (zero based) of the cell.

```python
def getRow(self) -> int
```

**Returns:** int

### getSharedStyleIndex() {#getsharedstyleindex}

Gets cell's shared style index in the style pool.

```python
def getSharedStyleIndex(self) -> int
```

**Returns:** int

### getStringValue(int) {#getstringvalue}

Gets the string value by specific formatted strategy.

```python
def getStringValue(self, formatStrategy : int) -> str
```

| Parameter | Type | Description |
| --- | --- | --- |
| formatStrategy | int | CellValueFormatStrategy. The formatted strategy. |

**Returns:** str

### getStringValue() {#getstringvalue_1}

Gets the string value contained in the cell. If the type of this cell is string, then return the string value itself. For other cell types, the formatted string value (formatted with the specified style of this cell) will be returned. The formatted cell value is same with what you can get from excel when copying a cell as text(such as copying cell to text editor or exporting to csv).

```python
def getStringValue(self) -> str
```

**Returns:** str

### getStringValueWithoutFormat() {#getstringvaluewithoutformat}

:deprecated: Use GetStringValue(CellValueFormatStrategy) with CellValueFormatStrategy.None instead.

```python
def getStringValueWithoutFormat(self) -> str
```

**Returns:** str

### getStyle() {#getstyle}

Gets the cell style.

```python
def getStyle(self) -> Style
```

**Returns:** [Style](../../../asposecells.api/style/)

### getStyle(bool) {#getstyle_1}

If checkBorders is true, check whether other cells' borders will effect the style of this cell.

```python
def getStyle(self, checkBorders : bool) -> Style
```

| Parameter | Type | Description |
| --- | --- | --- |
| checkBorders | bool | Check other cells' borders |

**Returns:** Style object.

### getTable() {#gettable}

Gets the table which contains this cell.

```python
def getTable(self) -> ListObject
```

**Returns:** [ListObject](../../../asposecells.api/listobject/)

### getType() {#gettype}

Represents cell value type. See CellValueType

```python
def getType(self) -> int
```

**Returns:** int

### getValidation() {#getvalidation}

Gets the validation applied to this cell.

```python
def getValidation(self) -> Validation
```

**Returns:** [Validation](../../../asposecells.api/validation/)

### getValidationValue() {#getvalidationvalue}

Gets the value of validation which applied to this cell.

```python
def getValidationValue(self) -> bool
```

**Returns:** bool

### getValue() {#getvalue}

Gets the value contained in this cell.

```python
def getValue(self) -> Any
```

**Returns:** Any

### getWidthOfValue() {#getwidthofvalue}

Gets the width of the value in unit of pixels.

```python
def getWidthOfValue(self) -> int
```

**Returns:** int

### getWorksheet() {#getworksheet}

Gets the parent worksheet.

```python
def getWorksheet(self) -> Worksheet
```

**Returns:** [Worksheet](../../../asposecells.api/worksheet/)

### hasCustomFunction() {#hascustomfunction}

Checks whether there is custom function(unsupported function) in this cell's formula.

```python
def hasCustomFunction(self) -> bool
```

**Returns:** bool

### hasCustomStyle() {#hascustomstyle}

Indicates whether this cell has custom style settings(different from the default one inherited from corresponding row, column, or workbook).

```python
def hasCustomStyle(self) -> bool
```

**Returns:** bool

### hashCode() {#hashcode}

Serves as a hash function for a particular type.

```python
def hashCode(self) -> int
```

**Returns:** int

### insertText(int, str) {#inserttext}

Insert some characters to the cell. If the cell is rich formatted, this method could keep the original formatting.

```python
def insertText(self, index : int, text : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The index. |
| text | str | Inserted text. |

**Returns:** None

### isArrayFormula() {#isarrayformula}

Indicates whether the cell formula is an array formula.

```python
def isArrayFormula(self) -> bool
```

**Returns:** bool

### isArrayHeader() {#isarrayheader}

Indicates the cell's formula is an array formula and it is the first cell of the array.

```python
def isArrayHeader(self) -> bool
```

**Returns:** bool

### isCheckBoxStyle() {#ischeckboxstyle}

Indicates whether setting this cell as a check box.

```python
def isCheckBoxStyle(self) -> bool
```

**Returns:** bool

### isDynamicArrayFormula() {#isdynamicarrayformula}

Indicates whether the cell's formula is dynamic array formula(true) or legacy array formula(false).

```python
def isDynamicArrayFormula(self) -> bool
```

**Returns:** bool

### isErrorValue() {#iserrorvalue}

Checks if the value of this cell is an error.

```python
def isErrorValue(self) -> bool
```

**Returns:** bool

### isFormula() {#isformula}

Represents if the specified cell contains formula.

```python
def isFormula(self) -> bool
```

**Returns:** bool

### isInArray() {#isinarray}

:deprecated: Use IsArrayFormula instead.

```python
def isInArray(self) -> bool
```

**Returns:** bool

### isInTable() {#isintable}

:deprecated: Use IsTableFormula instead.

```python
def isInTable(self) -> bool
```

**Returns:** bool

### isMerged() {#ismerged}

Checks if a cell is part of a merged range or not.

```python
def isMerged(self) -> bool
```

**Returns:** bool

### isNumericValue() {#isnumericvalue}

Indicates whether the value of this cell is numeric(int, double and datetime)

```python
def isNumericValue(self) -> bool
```

**Returns:** bool

### isRichText() {#isrichtext}

Indicates whether the string value of this cell is a rich formatted text.

```python
def isRichText(self) -> bool
```

**Returns:** bool

### isSharedFormula() {#issharedformula}

Indicates whether the cell formula is part of shared formula.

```python
def isSharedFormula(self) -> bool
```

**Returns:** bool

### isStyleSet() {#isstyleset}

Indicates if the cell's style is set. If return false, it means this cell has a default cell format.

```python
def isStyleSet(self) -> bool
```

**Returns:** bool

### isTableFormula() {#istableformula}

Indicates whether this cell is part of table formula.

```python
def isTableFormula(self) -> bool
```

**Returns:** bool

### putValue(bool) {#putvalue}

Puts a boolean value into the cell.

```python
def putValue(self, boolValue : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| boolValue | bool |  |

**Returns:** None

### putValue(int) {#putvalue_1}

Puts an integer value into the cell.

```python
def putValue(self, intValue : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| intValue | int | Input value |

**Returns:** None

### putValue(float) {#putvalue_2}

Puts a double value into the cell.

```python
def putValue(self, doubleValue : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| doubleValue | float | Input value |

**Returns:** None

### putValue(str, bool, bool) {#putvalue_3}

Puts a value into the cell, if appropriate the value will be converted to other data type and cell's number format will be reset.

```python
def putValue(self, stringValue : str, isConverted : bool, setStyle : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| stringValue | str | Input value |
| isConverted | bool | True: converted to other data type if appropriate. |
| setStyle | bool | True: set the number format to cell's style when converting to other data type |

**Returns:** None

### putValue(str, bool) {#putvalue_4}

Puts a string value into the cell and converts the value to other data type if appropriate.

```python
def putValue(self, stringValue : str, isConverted : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| stringValue | str | Input value |
| isConverted | bool | True: converted to other data type if appropriate. |

**Returns:** None

### putValue(str) {#putvalue_5}

Puts a string value into the cell.

```python
def putValue(self, stringValue : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| stringValue | str | Input value |

**Returns:** None

### putValue(DateTime) {#putvalue_6}

Puts a DateTime value into the cell.

```python
def putValue(self, dateTime : DateTime) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| dateTime | DateTime | Input value |

**Returns:** None

### putValue(Any) {#putvalue_7}

Puts an object value into the cell.

```python
def putValue(self, objectValue : Any) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| objectValue | Any | input value |

**Returns:** None

### removeArrayFormula(bool) {#removearrayformula}

Remove array formula.

```python
def removeArrayFormula(self, leaveNormalFormula : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| leaveNormalFormula | bool | True represents converting the array formula to normal formula. |

**Returns:** None

### replace(str, str, ReplaceOptions) {#replace}

Replace text of the cell with options.

```python
def replace(self, placeHolder : str, newValue : str, options : ReplaceOptions) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| placeHolder | str | Cell placeholder |
| newValue | str | String value to replace |
| options | ReplaceOptions | The replace options |

**Returns:** None

### setArrayFormula(str, int, int, bool, bool) {#setarrayformula}

:deprecated: Use FormulaParseOptions for more options instead.

```python
def setArrayFormula(self, arrayFormula : str, rowNumber : int, columnNumber : int, isR1C1 : bool, isLocal : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| arrayFormula | str |  |
| rowNumber | int |  |
| columnNumber | int |  |
| isR1C1 | bool |  |
| isLocal | bool |  |

**Returns:** None

### setArrayFormula(str, int, int) {#setarrayformula_1}

Sets an array formula(legacy array formula entered via CTRL+SHIFT+ENTER in MS Excel) to a range of cells.

```python
def setArrayFormula(self, arrayFormula : str, rowNumber : int, columnNumber : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| arrayFormula | str | Array formula. |
| rowNumber | int | Number of rows to populate result of the array formula. |
| columnNumber | int | Number of columns to populate result of the array formula. |

**Returns:** None

### setArrayFormula(str, int, int, FormulaParseOptions) {#setarrayformula_2}

Sets an array formula to a range of cells.

```python
def setArrayFormula(self, arrayFormula : str, rowNumber : int, columnNumber : int, options : FormulaParseOptions) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| arrayFormula | str | Array formula. |
| rowNumber | int | Number of rows to populate result of the array formula. |
| columnNumber | int | Number of columns to populate result of the array formula. |
| options | FormulaParseOptions | Options for parsing the formula. |

**Returns:** None

### setArrayFormula(str, int, int, FormulaParseOptions, list[list[Any]]) {#setarrayformula_3}

Sets an array formula to a range of cells.

```python
def setArrayFormula(self, arrayFormula : str, rowNumber : int, columnNumber : int, options : FormulaParseOptions, values : list[list[Any]]) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| arrayFormula | str | Array formula. |
| rowNumber | int | Number of rows to populate result of the array formula. |
| columnNumber | int | Number of columns to populate result of the array formula. |
| options | FormulaParseOptions | Options for parsing the formula. |
| values | list[list[Any]] | values for those cells with given array formula |

**Returns:** None

### setCharacters(list[FontSetting]) {#setcharacters}

Sets rich text format of the cell.

```python
def setCharacters(self, characters : list[FontSetting]) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| characters | list[FontSetting] | All Characters objects. |

**Returns:** None

### setCheckBoxStyle(bool) {#setcheckboxstyle}

Indicates whether setting this cell as a check box.

```python
def setCheckBoxStyle(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setDynamicArrayFormula(str, FormulaParseOptions, bool) {#setdynamicarrayformula}

Sets dynamic array formula and make the formula spill into neighboring cells if possible.

```python
def setDynamicArrayFormula(self, arrayFormula : str, options : FormulaParseOptions, calculateValue : bool) -> CellArea
```

| Parameter | Type | Description |
| --- | --- | --- |
| arrayFormula | str | the formula expression |
| options | FormulaParseOptions | options to parse formula. |
| calculateValue | bool | whether calculate this dynamic array formula for those cells in the spilled range. |

**Returns:** the range that the formula should spill into.

### setDynamicArrayFormula(str, FormulaParseOptions, list[list[Any]], bool, bool) {#setdynamicarrayformula_1}

Sets dynamic array formula and make the formula spill into neighboring cells if possible.

```python
def setDynamicArrayFormula(self, arrayFormula : str, options : FormulaParseOptions, values : list[list[Any]], calculateRange : bool, calculateValue : bool) -> CellArea
```

| Parameter | Type | Description |
| --- | --- | --- |
| arrayFormula | str | the formula expression |
| options | FormulaParseOptions | options to parse formula. |
| values | list[list[Any]] | values(calculated results) for those cells with given dynamic array formula |
| calculateRange | bool |  |
| calculateValue | bool |  |

**Returns:** the range that the formula should spill into.

### setDynamicArrayFormula(str, FormulaParseOptions, list[list[Any]], bool, bool, CalculationOptions) {#setdynamicarrayformula_2}

Sets dynamic array formula and make the formula spill into neighboring cells if possible.

```python
def setDynamicArrayFormula(self, arrayFormula : str, options : FormulaParseOptions, values : list[list[Any]], calculateRange : bool, calculateValue : bool, copts : CalculationOptions) -> CellArea
```

| Parameter | Type | Description |
| --- | --- | --- |
| arrayFormula | str | the formula expression |
| options | FormulaParseOptions | options to parse formula. |
| values | list[list[Any]] | values(calculated results) for those cells with given dynamic array formula |
| calculateRange | bool |  |
| calculateValue | bool |  |
| copts | CalculationOptions | The options for calculating formula. |

**Returns:** the range that the formula should spill into.

### setEmbeddedImage(list[int]) {#setembeddedimage}

Sets the embedded image in the cell.

```python
def setEmbeddedImage(self, value : list[int]) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | list[int] |  |

**Returns:** None

### setFormula(str) {#setformula}

Sets a formula of the Cell.

```python
def setFormula(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setFormula(str, Any) {#setformula_1}

Set the formula and the value(calculated result) of the formula.

```python
def setFormula(self, formula : str, value : Any) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| formula | str | The formula. |
| value | Any | The value(calculated result) of the formula. |

**Returns:** None

### setFormula(str, FormulaParseOptions) {#setformula_2}

Set the formula and the value(calculated result) of the formula.

```python
def setFormula(self, formula : str, options : FormulaParseOptions) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| formula | str | The formula. |
| options | FormulaParseOptions | Options for parsing the formula. |

**Returns:** None

### setFormula(str, bool, bool, Any) {#setformula_3}

:deprecated: Use FormulaParseOptions for more options instead.

```python
def setFormula(self, formula : str, isR1C1 : bool, isLocal : bool, value : Any) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| formula | str |  |
| isR1C1 | bool |  |
| isLocal | bool |  |
| value | Any |  |

**Returns:** None

### setFormula(str, FormulaParseOptions, Any) {#setformula_4}

Set the formula and the value(calculated result) of the formula.

```python
def setFormula(self, formula : str, options : FormulaParseOptions, value : Any) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| formula | str | The formula. |
| options | FormulaParseOptions | Options for parsing the formula. |
| value | Any | The value(calculated result) of the formula. |

**Returns:** None

### setFormulaLocal(str) {#setformulalocal}

Get the locale formatted formula of the cell.

```python
def setFormulaLocal(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setHtmlString(str) {#sethtmlstring}

Sets the html string which contains data and some formats in this cell.

```python
def setHtmlString(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setR1C1Formula(str) {#setr1c1formula}

Sets a R1C1 formula of the Cell.

```python
def setR1C1Formula(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setSharedFormula(str, int, int, bool, bool) {#setsharedformula}

:deprecated: Use FormulaParseOptions for more options instead.

```python
def setSharedFormula(self, sharedFormula : str, rowNumber : int, columnNumber : int, isR1C1 : bool, isLocal : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| sharedFormula | str |  |
| rowNumber | int |  |
| columnNumber | int |  |
| isR1C1 | bool |  |
| isLocal | bool |  |

**Returns:** None

### setSharedFormula(str, int, int) {#setsharedformula_1}

Sets shared formulas to a range of cells.

```python
def setSharedFormula(self, sharedFormula : str, rowNumber : int, columnNumber : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| sharedFormula | str | Shared formula. |
| rowNumber | int | Number of rows to populate the formula. |
| columnNumber | int | Number of columns to populate the formula. |

**Returns:** None

### setSharedFormula(str, int, int, FormulaParseOptions) {#setsharedformula_2}

Sets shared formulas to a range of cells.

```python
def setSharedFormula(self, sharedFormula : str, rowNumber : int, columnNumber : int, options : FormulaParseOptions) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| sharedFormula | str | Shared formula. |
| rowNumber | int | Number of rows to populate the formula. |
| columnNumber | int | Number of columns to populate the formula. |
| options | FormulaParseOptions | Options for parsing the formula. |

**Returns:** None

### setSharedFormula(str, int, int, FormulaParseOptions, list[list[Any]]) {#setsharedformula_3}

Sets shared formulas to a range of cells.

```python
def setSharedFormula(self, sharedFormula : str, rowNumber : int, columnNumber : int, options : FormulaParseOptions, values : list[list[Any]]) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| sharedFormula | str | Shared formula. |
| rowNumber | int | Number of rows to populate the formula. |
| columnNumber | int | Number of columns to populate the formula. |
| options | FormulaParseOptions | Options for parsing the formula. |
| values | list[list[Any]] | values for those cells with given shared formula |

**Returns:** None

### setStyle(Style) {#setstyle}

Sets the cell style.

```python
def setStyle(self, style : Style) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| style | Style | The cell style. |

**Returns:** None

### setStyle(Style, bool) {#setstyle_1}

Apply the changed property of style to the cell.

```python
def setStyle(self, style : Style, explicitFlag : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| style | Style | The cell style. |
| explicitFlag | bool | True, only overwriting formatting which is explicitly set. |

**Returns:** None

### setStyle(Style, StyleFlag) {#setstyle_2}

Apply the cell style based on flags.

```python
def setStyle(self, style : Style, flag : StyleFlag) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| style | Style | The cell style. |
| flag | StyleFlag | The style flag. |

**Returns:** None

### setTableFormula(int, int, str, str, list[list[Any]]) {#settableformula}

Create two-variable data table for given range starting from this cell.

```python
def setTableFormula(self, rowNumber : int, columnNumber : int, rowInputCell : str, columnInputCell : str, values : list[list[Any]]) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| rowNumber | int | Number of rows to populate the formula. |
| columnNumber | int | Number of columns to populate the formula. |
| rowInputCell | str | the row input cell |
| columnInputCell | str | the column input cell |
| values | list[list[Any]] | values for cells in table formula range |

**Returns:** None

### setTableFormula(int, int, str, bool, list[list[Any]]) {#settableformula_1}

Create one-variable data table for given range starting from this cell.

```python
def setTableFormula(self, rowNumber : int, columnNumber : int, inputCell : str, isRowInput : bool, values : list[list[Any]]) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| rowNumber | int | Number of rows to populate the formula. |
| columnNumber | int | Number of columns to populate the formula. |
| inputCell | str | the input cell |
| isRowInput | bool | Indicates whether the input cell is a row input cell(true) or a column input cell(false). |
| values | list[list[Any]] | values for cells in table formula range |

**Returns:** None

### setTableFormula(int, int, int, int, int, int, list[list[Any]]) {#settableformula_2}

Create two-variable data table for given range starting from this cell.

```python
def setTableFormula(self, rowNumber : int, columnNumber : int, rowIndexOfRowInputCell : int, columnIndexOfRowInputCell : int, rowIndexOfColumnInputCell : int, columnIndexOfColumnInputCell : int, values : list[list[Any]]) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| rowNumber | int | Number of rows to populate the formula. |
| columnNumber | int | Number of columns to populate the formula. |
| rowIndexOfRowInputCell | int | row index of the row input cell |
| columnIndexOfRowInputCell | int | column index of the row input cell |
| rowIndexOfColumnInputCell | int | row index of the column input cell |
| columnIndexOfColumnInputCell | int | column index of the column input cell |
| values | list[list[Any]] | values for cells in table formula range |

**Returns:** None

### setTableFormula(int, int, int, int, bool, list[list[Any]]) {#settableformula_3}

Create one-variable data table for given range starting from this cell.

```python
def setTableFormula(self, rowNumber : int, columnNumber : int, rowIndexOfInputCell : int, columnIndexOfInputCell : int, isRowInput : bool, values : list[list[Any]]) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| rowNumber | int | Number of rows to populate the formula. |
| columnNumber | int | Number of columns to populate the formula. |
| rowIndexOfInputCell | int | row index of the input cell |
| columnIndexOfInputCell | int | column index of the input cell |
| isRowInput | bool | Indicates whether the input cell is a row input cell(true) or a column input cell(false). |
| values | list[list[Any]] | values for cells in table formula range |

**Returns:** None

### setValue(Any) {#setvalue}

Sets the value contained in this cell.

```python
def setValue(self, value : Any) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Any |  |

**Returns:** None

### toJson() {#tojson}

Convert Cell to JSON struct data.

```python
def toJson(self) -> str
```

**Returns:** str

### toString() {#tostring}

Returns a string represents the current Cell object.

```python
def toString(self) -> str
```

**Returns:** str

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

