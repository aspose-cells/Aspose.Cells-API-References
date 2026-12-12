---
title: "ImportTableOptions Class"
linktitle: "ImportTableOptions"
articleTitle: "ImportTableOptions"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.ImportTableOptions class. Represents the options of importing data into cells."
type: docs
weight: 3420
url: "/python-java/asposecells.api/importtableoptions/"
keywords: "ImportTableOptions, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## ImportTableOptions class

Represents the options of importing data into cells.

```python
class ImportTableOptions
```

## Constructors

| Name | Description |
| --- | --- |
| [ImportTableOptions](#constructor)() | Initializes a new instance of the ImportTableOptions class. |

## Methods

| Name | Description |
| --- | --- |
| [getCheckMergedCells](#getcheckmergedcells)() | Indicates whether checking merged cells. |
| [getColumnIndexes](#getcolumnindexes)() | Gets the columns(0-based) to import from data source. null means all columns should be imported. |
| [getConvertGridStyle](#getconvertgridstyle)() | Indicates whether apply the style of the grid view to cells. |
| [getConvertNumericData](#getconvertnumericdata)() | Gets a value that indicates whether the string value should be converted to numeric or date value. |
| [getDateFormat](#getdateformat)() | Gets date format string for cells with imported datetime values. |
| [getDefaultValues](#getdefaultvalues)() | Default value for the value in the table is null. |
| [getExportCaptionAsFieldName](#getexportcaptionasfieldname)() | Indicates whether exporting caption as field name |
| [getInsertRows](#getinsertrows)() | Indicates whether new rows should be added for importing data records. |
| [getNumberFormats](#getnumberformats)() | Gets the number formats |
| [getShiftFirstRowDown](#getshiftfirstrowdown)() | Indicates whether shifting the first row down when inserting rows. |
| [getStyles](#getstyles)() | Gets the styles for each column of the table. |
| [getTotalColumns](#gettotalcolumns)() | Gets total column count to import from data source. -1 means all rows of given data source. |
| [getTotalRows](#gettotalrows)() | Gets total row count to import from data source. -1 means all rows of given data source. |
| [isFieldNameShown](#isfieldnameshown)() | Indicates whether field name should be imported. |
| [isFormulas](#isformulas)() | Indicates whether the data are formulas. |
| [isHtmlString](#ishtmlstring)() | Indicates whether the value contains html tags. |
| [setCheckMergedCells](#setcheckmergedcells)(bool) | Indicates whether checking merged cells. |
| [setColumnIndexes](#setcolumnindexes)(list[int]) | Sets the columns(0-based) to import from data source. null means all columns should be imported. |
| [setConvertGridStyle](#setconvertgridstyle)(bool) | Indicates whether apply the style of the grid view to cells. |
| [setConvertNumericData](#setconvertnumericdata)(bool) | Sets a value that indicates whether the string value should be converted to numeric or date value. |
| [setDateFormat](#setdateformat)(str) | Sets date format string for cells with imported datetime values. |
| [setDefaultValues](#setdefaultvalues)(list[Any]) | Default value for the value in the table is null. |
| [setExportCaptionAsFieldName](#setexportcaptionasfieldname)(bool) | Indicates whether exporting caption as field name |
| [setFieldNameShown](#setfieldnameshown)(bool) | Indicates whether field name should be imported. |
| [setFormulas](#setformulas)(list[bool]) | Indicates whether the data are formulas. |
| [setHtmlString](#sethtmlstring)(bool) | Indicates whether the value contains html tags. |
| [setInsertRows](#setinsertrows)(bool) | Indicates whether new rows should be added for importing data records. |
| [setNumberFormats](#setnumberformats)(list[str]) | Sets the number formats |
| [setShiftFirstRowDown](#setshiftfirstrowdown)(bool) | Indicates whether shifting the first row down when inserting rows. |
| [setStyles](#setstyles)(list[Style]) | Sets the styles for each column of the table. |
| [setTotalColumns](#settotalcolumns)(int) | Sets total column count to import from data source. -1 means all rows of given data source. |
| [setTotalRows](#settotalrows)(int) | Sets total row count to import from data source. -1 means all rows of given data source. |

### ImportTableOptions() {#constructor}

Initializes a new instance of the ImportTableOptions class.

### getCheckMergedCells() {#getcheckmergedcells}

Indicates whether checking merged cells.

```python
def getCheckMergedCells(self) -> bool
```

**Returns:** bool

### getColumnIndexes() {#getcolumnindexes}

Gets the columns(0-based) to import from data source. null means all columns should be imported.

```python
def getColumnIndexes(self) -> list[int]
```

**Returns:** list[int]

### getConvertGridStyle() {#getconvertgridstyle}

Indicates whether apply the style of the grid view to cells.

```python
def getConvertGridStyle(self) -> bool
```

**Returns:** bool

### getConvertNumericData() {#getconvertnumericdata}

Gets a value that indicates whether the string value should be converted to numeric or date value.

```python
def getConvertNumericData(self) -> bool
```

**Returns:** bool

### getDateFormat() {#getdateformat}

Gets date format string for cells with imported datetime values.

```python
def getDateFormat(self) -> str
```

**Returns:** str

### getDefaultValues() {#getdefaultvalues}

Default value for the value in the table is null.

```python
def getDefaultValues(self) -> list[Any]
```

**Returns:** list[Any]

### getExportCaptionAsFieldName() {#getexportcaptionasfieldname}

Indicates whether exporting caption as field name

```python
def getExportCaptionAsFieldName(self) -> bool
```

**Returns:** bool

### getInsertRows() {#getinsertrows}

Indicates whether new rows should be added for importing data records.

```python
def getInsertRows(self) -> bool
```

**Returns:** bool

### getNumberFormats() {#getnumberformats}

Gets the number formats

```python
def getNumberFormats(self) -> list[str]
```

**Returns:** list[str]

### getShiftFirstRowDown() {#getshiftfirstrowdown}

Indicates whether shifting the first row down when inserting rows.

```python
def getShiftFirstRowDown(self) -> bool
```

**Returns:** bool

### getStyles() {#getstyles}

Gets the styles for each column of the table.

```python
def getStyles(self) -> list[Style]
```

**Returns:** list[Style]

### getTotalColumns() {#gettotalcolumns}

Gets total column count to import from data source. -1 means all rows of given data source.

```python
def getTotalColumns(self) -> int
```

**Returns:** int

### getTotalRows() {#gettotalrows}

Gets total row count to import from data source. -1 means all rows of given data source.

```python
def getTotalRows(self) -> int
```

**Returns:** int

### isFieldNameShown() {#isfieldnameshown}

Indicates whether field name should be imported.

```python
def isFieldNameShown(self) -> bool
```

**Returns:** bool

### isFormulas() {#isformulas}

Indicates whether the data are formulas.

```python
def isFormulas(self) -> list[bool]
```

**Returns:** list[bool]

### isHtmlString() {#ishtmlstring}

Indicates whether the value contains html tags.

```python
def isHtmlString(self) -> bool
```

**Returns:** bool

### setCheckMergedCells(bool) {#setcheckmergedcells}

Indicates whether checking merged cells.

```python
def setCheckMergedCells(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setColumnIndexes(list[int]) {#setcolumnindexes}

Sets the columns(0-based) to import from data source. null means all columns should be imported.

```python
def setColumnIndexes(self, value : list[int]) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | list[int] |  |

**Returns:** None

### setConvertGridStyle(bool) {#setconvertgridstyle}

Indicates whether apply the style of the grid view to cells.

```python
def setConvertGridStyle(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setConvertNumericData(bool) {#setconvertnumericdata}

Sets a value that indicates whether the string value should be converted to numeric or date value.

```python
def setConvertNumericData(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setDateFormat(str) {#setdateformat}

Sets date format string for cells with imported datetime values.

```python
def setDateFormat(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setDefaultValues(list[Any]) {#setdefaultvalues}

Default value for the value in the table is null.

```python
def setDefaultValues(self, value : list[Any]) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | list[Any] |  |

**Returns:** None

### setExportCaptionAsFieldName(bool) {#setexportcaptionasfieldname}

Indicates whether exporting caption as field name

```python
def setExportCaptionAsFieldName(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setFieldNameShown(bool) {#setfieldnameshown}

Indicates whether field name should be imported.

```python
def setFieldNameShown(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setFormulas(list[bool]) {#setformulas}

Indicates whether the data are formulas.

```python
def setFormulas(self, value : list[bool]) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | list[bool] |  |

**Returns:** None

### setHtmlString(bool) {#sethtmlstring}

Indicates whether the value contains html tags.

```python
def setHtmlString(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setInsertRows(bool) {#setinsertrows}

Indicates whether new rows should be added for importing data records.

```python
def setInsertRows(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setNumberFormats(list[str]) {#setnumberformats}

Sets the number formats

```python
def setNumberFormats(self, value : list[str]) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | list[str] |  |

**Returns:** None

### setShiftFirstRowDown(bool) {#setshiftfirstrowdown}

Indicates whether shifting the first row down when inserting rows.

```python
def setShiftFirstRowDown(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setStyles(list[Style]) {#setstyles}

Sets the styles for each column of the table.

```python
def setStyles(self, value : list[Style]) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | list[Style] |  |

**Returns:** None

### setTotalColumns(int) {#settotalcolumns}

Sets total column count to import from data source. -1 means all rows of given data source.

```python
def setTotalColumns(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setTotalRows(int) {#settotalrows}

Sets total row count to import from data source. -1 means all rows of given data source.

```python
def setTotalRows(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

