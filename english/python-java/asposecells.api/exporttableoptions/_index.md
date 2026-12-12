---
title: "ExportTableOptions Class"
linktitle: "ExportTableOptions"
articleTitle: "ExportTableOptions"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.ExportTableOptions class. Represents all export table options."
type: docs
weight: 2390
url: "/python-java/asposecells.api/exporttableoptions/"
keywords: "ExportTableOptions, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## ExportTableOptions class

Represents all export table options.

```python
class ExportTableOptions
```

## Constructors

| Name | Description |
| --- | --- |
| [ExportTableOptions](#constructor)() | Initializes a new instance of the ExportTableOptions class. |

## Methods

| Name | Description |
| --- | --- |
| [getAllowDBNull](#getallowdbnull)() | This value indicates whether DBNulls are allowed in this table. |
| [getCheckMixedValueType](#getcheckmixedvaluetype)() | False, Aspose.Cells will set the DataColumn's type by the value type of the first row for performance. True, Aspose.Cells will check whether the value type in the column are mixed before set the DataColumn's type And the value type are mixed, the DataColumn's type will be string. |
| [getExportAsHtmlString](#getexportashtmlstring)() | Exports the html string value of the cells to the DataTable. |
| [getExportAsString](#getexportasstring)() | Exports the string value of the cells to the DataTable. |
| [getExportColumnName](#getexportcolumnname)() | Indicates whether the data in the first row are exported to the column name of the DataTable. The default value is false. |
| [getFormatStrategy](#getformatstrategy)() | Gets the format strategy when exporting the value as string value. See CellValueFormatStrategy |
| [getIndexes](#getindexes)() | The indexes of columns/rows which should be exported out. |
| [getPlotVisibleCells](#getplotvisiblecells)() | Only exports visible cells. |
| [getPlotVisibleColumns](#getplotvisiblecolumns)() | Only exports visible columns. |
| [getPlotVisibleRows](#getplotvisiblerows)() | Only exports visible rows. |
| [getRenameStrategy](#getrenamestrategy)() | Strategy for duplicate names of columns. See RenameStrategy |
| [getSkipErrorValue](#getskiperrorvalue)() | Indicates whether skip invalid value for the column. For example,if the column type is decimal ,the value is greater than decimal.MaxValue and this property is true,we will not throw exception again. The default value is false. |
| [isVertical](#isvertical)() | True if a row in Workbook file represents a row in DataTable. False if a column in Workbook file represents a row in DataTable. |
| [preprocessExportedValue](#preprocessexportedvalue)(int, int, CellValue) | Preprocess the value of current cell to be exported. |
| [setAllowDBNull](#setallowdbnull)(bool) | This value indicates whether DBNulls are allowed in this table. |
| [setCheckMixedValueType](#setcheckmixedvaluetype)(bool) | False, Aspose.Cells will set the DataColumn's type by the value type of the first row for performance. True, Aspose.Cells will check whether the value type in the column are mixed before set the DataColumn's type And the value type are mixed, the DataColumn's type will be string. |
| [setExportAsHtmlString](#setexportashtmlstring)(bool) | Exports the html string value of the cells to the DataTable. |
| [setExportAsString](#setexportasstring)(bool) | Exports the string value of the cells to the DataTable. |
| [setExportColumnName](#setexportcolumnname)(bool) | Indicates whether the data in the first row are exported to the column name of the DataTable. The default value is false. |
| [setFormatStrategy](#setformatstrategy)(int) | Sets the format strategy when exporting the value as string value. See CellValueFormatStrategy |
| [setIndexes](#setindexes)(list[int]) | The indexes of columns/rows which should be exported out. |
| [setPlotVisibleCells](#setplotvisiblecells)(bool) | Only exports visible cells. |
| [setPlotVisibleColumns](#setplotvisiblecolumns)(bool) | Only exports visible columns. |
| [setPlotVisibleRows](#setplotvisiblerows)(bool) | Only exports visible rows. |
| [setRenameStrategy](#setrenamestrategy)(int) | Strategy for duplicate names of columns. See RenameStrategy |
| [setSkipErrorValue](#setskiperrorvalue)(bool) | Indicates whether skip invalid value for the column. For example,if the column type is decimal ,the value is greater than decimal.MaxValue and this property is true,we will not throw exception again. The default value is false. |
| [setVertical](#setvertical)(bool) | True if a row in Workbook file represents a row in DataTable. False if a column in Workbook file represents a row in DataTable. |

### ExportTableOptions() {#constructor}

Initializes a new instance of the ExportTableOptions class.

### getAllowDBNull() {#getallowdbnull}

This value indicates whether DBNulls are allowed in this table.

```python
def getAllowDBNull(self) -> bool
```

**Returns:** bool

### getCheckMixedValueType() {#getcheckmixedvaluetype}

False, Aspose.Cells will set the DataColumn's type by the value type of the first row for performance. True, Aspose.Cells will check whether the value type in the column are mixed before set the DataColumn's type And the value type are mixed, the DataColumn's type will be string.

```python
def getCheckMixedValueType(self) -> bool
```

**Returns:** bool

### getExportAsHtmlString() {#getexportashtmlstring}

Exports the html string value of the cells to the DataTable.

```python
def getExportAsHtmlString(self) -> bool
```

**Returns:** bool

### getExportAsString() {#getexportasstring}

Exports the string value of the cells to the DataTable.

```python
def getExportAsString(self) -> bool
```

**Returns:** bool

### getExportColumnName() {#getexportcolumnname}

Indicates whether the data in the first row are exported to the column name of the DataTable. The default value is false.

```python
def getExportColumnName(self) -> bool
```

**Returns:** bool

### getFormatStrategy() {#getformatstrategy}

Gets the format strategy when exporting the value as string value. See CellValueFormatStrategy

```python
def getFormatStrategy(self) -> int
```

**Returns:** int

### getIndexes() {#getindexes}

The indexes of columns/rows which should be exported out.

```python
def getIndexes(self) -> list[int]
```

**Returns:** list[int]

### getPlotVisibleCells() {#getplotvisiblecells}

Only exports visible cells.

```python
def getPlotVisibleCells(self) -> bool
```

**Returns:** bool

### getPlotVisibleColumns() {#getplotvisiblecolumns}

Only exports visible columns.

```python
def getPlotVisibleColumns(self) -> bool
```

**Returns:** bool

### getPlotVisibleRows() {#getplotvisiblerows}

Only exports visible rows.

```python
def getPlotVisibleRows(self) -> bool
```

**Returns:** bool

### getRenameStrategy() {#getrenamestrategy}

Strategy for duplicate names of columns. See RenameStrategy

```python
def getRenameStrategy(self) -> int
```

**Returns:** int

### getSkipErrorValue() {#getskiperrorvalue}

Indicates whether skip invalid value for the column. For example,if the column type is decimal ,the value is greater than decimal.MaxValue and this property is true,we will not throw exception again. The default value is false.

```python
def getSkipErrorValue(self) -> bool
```

**Returns:** bool

### isVertical() {#isvertical}

True if a row in Workbook file represents a row in DataTable. False if a column in Workbook file represents a row in DataTable.

```python
def isVertical(self) -> bool
```

**Returns:** bool

### preprocessExportedValue(int, int, CellValue) {#preprocessexportedvalue}

Preprocess the value of current cell to be exported.

```python
def preprocessExportedValue(self, cellRow : int, cellColumn : int, value : CellValue) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| cellRow | int | the row index of current cell |
| cellColumn | int | the column index of cell |
| value | CellValue | value and type of current cell |

**Returns:** Whether current cell has been replaced with different type and/or value.

### setAllowDBNull(bool) {#setallowdbnull}

This value indicates whether DBNulls are allowed in this table.

```python
def setAllowDBNull(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setCheckMixedValueType(bool) {#setcheckmixedvaluetype}

False, Aspose.Cells will set the DataColumn's type by the value type of the first row for performance. True, Aspose.Cells will check whether the value type in the column are mixed before set the DataColumn's type And the value type are mixed, the DataColumn's type will be string.

```python
def setCheckMixedValueType(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setExportAsHtmlString(bool) {#setexportashtmlstring}

Exports the html string value of the cells to the DataTable.

```python
def setExportAsHtmlString(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setExportAsString(bool) {#setexportasstring}

Exports the string value of the cells to the DataTable.

```python
def setExportAsString(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setExportColumnName(bool) {#setexportcolumnname}

Indicates whether the data in the first row are exported to the column name of the DataTable. The default value is false.

```python
def setExportColumnName(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setFormatStrategy(int) {#setformatstrategy}

Sets the format strategy when exporting the value as string value. See CellValueFormatStrategy

```python
def setFormatStrategy(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setIndexes(list[int]) {#setindexes}

The indexes of columns/rows which should be exported out.

```python
def setIndexes(self, value : list[int]) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | list[int] |  |

**Returns:** None

### setPlotVisibleCells(bool) {#setplotvisiblecells}

Only exports visible cells.

```python
def setPlotVisibleCells(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setPlotVisibleColumns(bool) {#setplotvisiblecolumns}

Only exports visible columns.

```python
def setPlotVisibleColumns(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setPlotVisibleRows(bool) {#setplotvisiblerows}

Only exports visible rows.

```python
def setPlotVisibleRows(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setRenameStrategy(int) {#setrenamestrategy}

Strategy for duplicate names of columns. See RenameStrategy

```python
def setRenameStrategy(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setSkipErrorValue(bool) {#setskiperrorvalue}

Indicates whether skip invalid value for the column. For example,if the column type is decimal ,the value is greater than decimal.MaxValue and this property is true,we will not throw exception again. The default value is false.

```python
def setSkipErrorValue(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setVertical(bool) {#setvertical}

True if a row in Workbook file represents a row in DataTable. False if a column in Workbook file represents a row in DataTable.

```python
def setVertical(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

