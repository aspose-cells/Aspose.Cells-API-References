---
title: "WorkbookDesigner Class"
linktitle: "WorkbookDesigner"
articleTitle: "WorkbookDesigner"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.WorkbookDesigner class. Encapsulates the object that represents a designer spreadsheet."
type: docs
weight: 8220
url: "/python-java/asposecells.api/workbookdesigner/"
keywords: "WorkbookDesigner, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## WorkbookDesigner class

Encapsulates the object that represents a designer spreadsheet.

```python
class WorkbookDesigner
```

## Constructors

| Name | Description |
| --- | --- |
| [WorkbookDesigner](#constructor)() | Initializes a new instance of the WorkbookDesigner class. |
| [WorkbookDesigner](#constructor_1)(Workbook) | Initializes a new instance of the WorkbookDesigner class. |

## Methods

| Name | Description |
| --- | --- |
| [clearDataSource](#cleardatasource)() | Clears all data sources. |
| [containsVariables](#containsvariables)() | :deprecated: Use WorkbookDesigner.VariablesWorksheetName property, instead. |
| [getCalculateFormula](#getcalculateformula)() | Indicates whether formulas should be calculated. |
| [getCallBack](#getcallback)() | Gets callback interface of processing smartmarker. |
| [getEnableHeaderFooterMarkers](#getenableheaderfootermarkers)() | Indicates whether header/footer contains smart markers and should be processed together. |
| [getLineByLine](#getlinebyline)() | :deprecated: Use range smart markers instead. |
| [getRepeatFormulasWithSubtotal](#getrepeatformulaswithsubtotal)() | Indicates whether repeating formulas with subtotal row. |
| [getSmartMarkers](#getsmartmarkers)() | Returns a collection of smart markers in a spreadsheet. |
| [getSortDataSource](#getsortdatasource)() | Indicates whether sorting data source. |
| [getUpdateEmptyStringAsNull](#getupdateemptystringasnull)() | If TRUE, Null will be inserted if the value is ""; |
| [getUpdateReference](#getupdatereference)() | Indicates if references in other worksheets will be updated. |
| [getVariablesWorksheetName](#getvariablesworksheetname)() | Gets the name of the worksheet which contains variables smart marker. |
| [getWorkbook](#getworkbook)() | Gets the WorkbookDesigner.getWorkbook() object. |
| [process](#process)(Range, bool) | :deprecated: Use Range smart markers instead. |
| [process](#process_1)() | Processes the smart markers and populates the data source values. |
| [process](#process_2)(bool) | Processes the smart markers and populates the data source values. |
| [process](#process_3)(int, bool) | Processes the smart markers and populates the data source values. |
| [setCalculateFormula](#setcalculateformula)(bool) | Indicates whether formulas should be calculated. |
| [setCallBack](#setcallback)(ISmartMarkerCallBack) | Sets callback interface of processing smartmarker. |
| [setContainsVariables](#setcontainsvariables)(bool) | :deprecated: Use WorkbookDesigner.VariablesWorksheetName property, instead. |
| [setDataSource](#setdatasource)(str, ICellsDataTable) | Sets data source of a ICellsDataTable object. |
| [setDataSource](#setdatasource_1)(str, Any) | Sets data binding to a variable. |
| [setDataSource](#setdatasource_2)(str, ResultSet, int) | Set the data source. |
| [setDataSource](#setdatasource_3)(str, ResultSet) | Set the data source. |
| [setDataSource](#setdatasource_4)(ResultSet) | Set the data source. |
| [setEnableHeaderFooterMarkers](#setenableheaderfootermarkers)(bool) | Indicates whether header/footer contains smart markers and should be processed together. |
| [setJsonDataSource](#setjsondatasource)(str, str) | Set json string value as data source of smart markers. |
| [setLineByLine](#setlinebyline)(bool) | :deprecated: Use range smart markers instead. |
| [setRepeatFormulasWithSubtotal](#setrepeatformulaswithsubtotal)(bool) | Indicates whether repeating formulas with subtotal row. |
| [setSortDataSource](#setsortdatasource)(bool) | Indicates whether sorting data source. |
| [setUpdateEmptyStringAsNull](#setupdateemptystringasnull)(bool) | If TRUE, Null will be inserted if the value is ""; |
| [setUpdateReference](#setupdatereference)(bool) | Indicates if references in other worksheets will be updated. |
| [setVariablesWorksheetName](#setvariablesworksheetname)(str) | Sets the name of the worksheet which contains variables smart marker. |
| [setWorkbook](#setworkbook)(Workbook) | Sets the WorkbookDesigner.getWorkbook() object. |

### WorkbookDesigner() {#constructor}

Initializes a new instance of the WorkbookDesigner class.

### WorkbookDesigner(Workbook) {#constructor_1}

Initializes a new instance of the WorkbookDesigner class.

| Parameter | Type | Description |
| --- | --- | --- |
| workbook | Workbook |  |

### clearDataSource() {#cleardatasource}

Clears all data sources.

```python
def clearDataSource(self) -> None
```

**Returns:** None

### containsVariables() {#containsvariables}

:deprecated: Use WorkbookDesigner.VariablesWorksheetName property, instead.

```python
def containsVariables(self) -> bool
```

**Returns:** bool

### getCalculateFormula() {#getcalculateformula}

Indicates whether formulas should be calculated.

```python
def getCalculateFormula(self) -> bool
```

**Returns:** bool

### getCallBack() {#getcallback}

Gets callback interface of processing smartmarker.

```python
def getCallBack(self) -> ISmartMarkerCallBack
```

**Returns:** [ISmartMarkerCallBack](../../../asposecells.api/ismartmarkercallback/)

### getEnableHeaderFooterMarkers() {#getenableheaderfootermarkers}

Indicates whether header/footer contains smart markers and should be processed together.

```python
def getEnableHeaderFooterMarkers(self) -> bool
```

**Returns:** bool

### getLineByLine() {#getlinebyline}

:deprecated: Use range smart markers instead.

```python
def getLineByLine(self) -> bool
```

**Returns:** bool

### getRepeatFormulasWithSubtotal() {#getrepeatformulaswithsubtotal}

Indicates whether repeating formulas with subtotal row.

```python
def getRepeatFormulasWithSubtotal(self) -> bool
```

**Returns:** bool

### getSmartMarkers() {#getsmartmarkers}

Returns a collection of smart markers in a spreadsheet.

```python
def getSmartMarkers(self) -> list[str]
```

**Returns:** list[str]

### getSortDataSource() {#getsortdatasource}

Indicates whether sorting data source.

```python
def getSortDataSource(self) -> bool
```

**Returns:** bool

### getUpdateEmptyStringAsNull() {#getupdateemptystringasnull}

If TRUE, Null will be inserted if the value is "";

```python
def getUpdateEmptyStringAsNull(self) -> bool
```

**Returns:** bool

### getUpdateReference() {#getupdatereference}

Indicates if references in other worksheets will be updated.

```python
def getUpdateReference(self) -> bool
```

**Returns:** bool

### getVariablesWorksheetName() {#getvariablesworksheetname}

Gets the name of the worksheet which contains variables smart marker.

```python
def getVariablesWorksheetName(self) -> str
```

**Returns:** str

### getWorkbook() {#getworkbook}

Gets the WorkbookDesigner.getWorkbook() object.

```python
def getWorkbook(self) -> Workbook
```

**Returns:** [Workbook](../../../asposecells.api/workbook/)

### process(Range, bool) {#process}

:deprecated: Use Range smart markers instead.

```python
def process(self, range : Range, isPreserved : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| range | Range |  |
| isPreserved | bool |  |

**Returns:** None

### process() {#process_1}

Processes the smart markers and populates the data source values.

```python
def process(self) -> None
```

**Returns:** None

### process(bool) {#process_2}

Processes the smart markers and populates the data source values.

```python
def process(self, isPreserved : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| isPreserved | bool | True if the unrecognized smart marker is preserved. |

**Returns:** None

### process(int, bool) {#process_3}

Processes the smart markers and populates the data source values.

```python
def process(self, sheetIndex : int, isPreserved : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| sheetIndex | int | Worksheet index. |
| isPreserved | bool | True if the unrecognized smart marker is preserved. |

**Returns:** None

### setCalculateFormula(bool) {#setcalculateformula}

Indicates whether formulas should be calculated.

```python
def setCalculateFormula(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setCallBack(ISmartMarkerCallBack) {#setcallback}

Sets callback interface of processing smartmarker.

```python
def setCallBack(self, value : ISmartMarkerCallBack) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | ISmartMarkerCallBack |  |

**Returns:** None

### setContainsVariables(bool) {#setcontainsvariables}

:deprecated: Use WorkbookDesigner.VariablesWorksheetName property, instead.

```python
def setContainsVariables(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setDataSource(str, ICellsDataTable) {#setdatasource}

Sets data source of a ICellsDataTable object.

```python
def setDataSource(self, dataSource : str, cellsDataTable : ICellsDataTable) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| dataSource | str | The name of the data source. |
| cellsDataTable | ICellsDataTable | data table. |

**Returns:** None

### setDataSource(str, Any) {#setdatasource_1}

Sets data binding to a variable.

```python
def setDataSource(self, variable : str, data : Any) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| variable | str | Variable name created using smart marker. |
| data | Any | Source data. |

**Returns:** None

### setDataSource(str, ResultSet, int) {#setdatasource_2}

Set the data source.

```python
def setDataSource(self, dataSource : str, rs : ResultSet, rowCount : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| dataSource | str | The name of the data source. |
| rs | ResultSet | The result set. |
| rowCount | int | The data count of given resultset. |

**Returns:** None

### setDataSource(str, ResultSet) {#setdatasource_3}

Set the data source.

```python
def setDataSource(self, dataSource : str, rs : ResultSet) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| dataSource | str | The name of the data source. |
| rs | ResultSet | The result set. |

**Returns:** None

### setDataSource(ResultSet) {#setdatasource_4}

Set the data source.

```python
def setDataSource(self, rs : ResultSet) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| rs | ResultSet | The result set. |

**Returns:** None

### setEnableHeaderFooterMarkers(bool) {#setenableheaderfootermarkers}

Indicates whether header/footer contains smart markers and should be processed together.

```python
def setEnableHeaderFooterMarkers(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setJsonDataSource(str, str) {#setjsondatasource}

Set json string value as data source of smart markers.

```python
def setJsonDataSource(self, name : str, json : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str | The name of the table. |
| json | str | The value of Json string. |

**Returns:** None

### setLineByLine(bool) {#setlinebyline}

:deprecated: Use range smart markers instead.

```python
def setLineByLine(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setRepeatFormulasWithSubtotal(bool) {#setrepeatformulaswithsubtotal}

Indicates whether repeating formulas with subtotal row.

```python
def setRepeatFormulasWithSubtotal(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setSortDataSource(bool) {#setsortdatasource}

Indicates whether sorting data source.

```python
def setSortDataSource(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setUpdateEmptyStringAsNull(bool) {#setupdateemptystringasnull}

If TRUE, Null will be inserted if the value is "";

```python
def setUpdateEmptyStringAsNull(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setUpdateReference(bool) {#setupdatereference}

Indicates if references in other worksheets will be updated.

```python
def setUpdateReference(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setVariablesWorksheetName(str) {#setvariablesworksheetname}

Sets the name of the worksheet which contains variables smart marker.

```python
def setVariablesWorksheetName(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setWorkbook(Workbook) {#setworkbook}

Sets the WorkbookDesigner.getWorkbook() object.

```python
def setWorkbook(self, value : Workbook) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Workbook |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

