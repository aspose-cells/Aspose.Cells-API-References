---
title: "Validation Class"
linktitle: "Validation"
articleTitle: "Validation"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.Validation class. Represents data validation.settings."
type: docs
weight: 7880
url: "/python-java/asposecells.api/validation/"
keywords: "Validation, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## Validation class

Represents data validation.settings.

```python
class Validation
```

## Methods

| Name | Description |
| --- | --- |
| [addArea](#addarea)(CellArea) | Applies the validation to the area. |
| [addArea](#addarea_1)(CellArea, bool, bool) | Applies the validation to the area. |
| [addAreas](#addareas)(list[CellArea], bool, bool) | Applies the validation to given areas. |
| [copy](#copy)(Validation, CopyOptions) | Copy validation. |
| [getAlertStyle](#getalertstyle)() | Represents the validation alert style. See ValidationAlertType |
| [getAreas](#getareas)() | Gets all CellArea which contain the data validation settings. |
| [getErrorMessage](#geterrormessage)() | Represents the data validation error message. |
| [getErrorTitle](#geterrortitle)() | Represents the title of the data-validation error dialog box. |
| [getFormula1](#getformula1)(bool, bool) | Gets the value or expression associated with this validation. |
| [getFormula1](#getformula1_1)(bool, bool, int, int) | Gets the value or expression associated with this validation for specific cell. |
| [getFormula1](#getformula1_2)() | Represents the value or expression associated with the data validation. |
| [getFormula2](#getformula2)(bool, bool) | Gets the value or expression associated with this validation. |
| [getFormula2](#getformula2_1)(bool, bool, int, int) | Gets the value or expression associated with this validation for specific cell. |
| [getFormula2](#getformula2_2)() | Represents the value or expression associated with the data validation. |
| [getIgnoreBlank](#getignoreblank)() | Indicates whether blank values are permitted by the range data validation. |
| [getInCellDropDown](#getincelldropdown)() | Indicates whether data validation displays a drop-down list that contains acceptable values. |
| [getInputMessage](#getinputmessage)() | Represents the data validation input message. |
| [getInputTitle](#getinputtitle)() | Represents the title of the data-validation input dialog box. |
| [getListValue](#getlistvalue)(int, int) | Get the value for list of the validation for the specified cell. |
| [getOperator](#getoperator)() | Represents the operator for the data validation. See OperatorType |
| [getShowError](#getshowerror)() | Indicates whether the data validation error message will be displayed whenever the user enters invalid data. |
| [getShowInput](#getshowinput)() | Indicates whether the data validation input message will be displayed whenever the user selects a cell in the data validation range. |
| [getType](#gettype)() | Represents the data validation type. See ValidationType |
| [getValue](#getvalue)(int, int, bool) | Get the value of validation on the specific cell. |
| [getValue1](#getvalue1)() | Represents the first value associated with the data validation. |
| [getValue2](#getvalue2)() | Represents the second value associated with the data validation. |
| [removeACell](#removeacell)(int, int) | Remove the validation settings in the cell. |
| [removeArea](#removearea)(CellArea) | Remove the validation settings in the range. |
| [removeAreas](#removeareas)(list[CellArea]) | Removes this validation from given areas. |
| [setAlertStyle](#setalertstyle)(int) | Represents the validation alert style. See ValidationAlertType |
| [setErrorMessage](#seterrormessage)(str) | Represents the data validation error message. |
| [setErrorTitle](#seterrortitle)(str) | Represents the title of the data-validation error dialog box. |
| [setFormula1](#setformula1)(str, bool, bool) | Sets the value or expression associated with this validation. |
| [setFormula1](#setformula1_1)(str) | Represents the value or expression associated with the data validation. |
| [setFormula2](#setformula2)(str, bool, bool) | Sets the value or expression associated with this validation. |
| [setFormula2](#setformula2_1)(str) | Represents the value or expression associated with the data validation. |
| [setIgnoreBlank](#setignoreblank)(bool) | Indicates whether blank values are permitted by the range data validation. |
| [setInCellDropDown](#setincelldropdown)(bool) | Indicates whether data validation displays a drop-down list that contains acceptable values. |
| [setInputMessage](#setinputmessage)(str) | Represents the data validation input message. |
| [setInputTitle](#setinputtitle)(str) | Represents the title of the data-validation input dialog box. |
| [setOperator](#setoperator)(int) | Represents the operator for the data validation. See OperatorType |
| [setShowError](#setshowerror)(bool) | Indicates whether the data validation error message will be displayed whenever the user enters invalid data. |
| [setShowInput](#setshowinput)(bool) | Indicates whether the data validation input message will be displayed whenever the user selects a cell in the data validation range. |
| [setType](#settype)(int) | Represents the data validation type. See ValidationType |
| [setValue1](#setvalue1)(Any) | Represents the first value associated with the data validation. |
| [setValue2](#setvalue2)(Any) | Represents the second value associated with the data validation. |

### addArea(CellArea) {#addarea}

Applies the validation to the area.

```python
def addArea(self, cellArea : CellArea) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| cellArea | CellArea | The area. |

**Returns:** None

### addArea(CellArea, bool, bool) {#addarea_1}

Applies the validation to the area.

```python
def addArea(self, cellArea : CellArea, checkIntersection : bool, checkEdge : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| cellArea | CellArea | The area. |
| checkIntersection | bool | Whether check the intersection of given area with existing validations' areas. |
| checkEdge | bool | Whether check the edge of this validation's applied areas. |

**Returns:** None

### addAreas(list[CellArea], bool, bool) {#addareas}

Applies the validation to given areas.

```python
def addAreas(self, areas : list[CellArea], checkIntersection : bool, checkEdge : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| areas | list[CellArea] | The areas. |
| checkIntersection | bool | Whether check the intersection of given area with existing validations' areas. |
| checkEdge | bool | Whether check the edge of this validation's applied areas. |

**Returns:** None

### copy(Validation, CopyOptions) {#copy}

Copy validation.

```python
def copy(self, source : Validation, copyOption : CopyOptions) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| source | Validation | The source validation. |
| copyOption | CopyOptions | The copy option. |

**Returns:** None

### getAlertStyle() {#getalertstyle}

Represents the validation alert style. See ValidationAlertType

```python
def getAlertStyle(self) -> int
```

**Returns:** int

### getAreas() {#getareas}

Gets all CellArea which contain the data validation settings.

```python
def getAreas(self) -> list[CellArea]
```

**Returns:** list[CellArea]

### getErrorMessage() {#geterrormessage}

Represents the data validation error message.

```python
def getErrorMessage(self) -> str
```

**Returns:** str

### getErrorTitle() {#geterrortitle}

Represents the title of the data-validation error dialog box.

```python
def getErrorTitle(self) -> str
```

**Returns:** str

### getFormula1(bool, bool) {#getformula1}

Gets the value or expression associated with this validation.

```python
def getFormula1(self, isR1C1 : bool, isLocal : bool) -> str
```

| Parameter | Type | Description |
| --- | --- | --- |
| isR1C1 | bool | Whether the formula needs to be formatted as R1C1. |
| isLocal | bool | Whether the formula needs to be formatted by locale. |

**Returns:** The value or expression associated with this validation.

### getFormula1(bool, bool, int, int) {#getformula1_1}

Gets the value or expression associated with this validation for specific cell.

```python
def getFormula1(self, isR1C1 : bool, isLocal : bool, row : int, column : int) -> str
```

| Parameter | Type | Description |
| --- | --- | --- |
| isR1C1 | bool | Whether the formula needs to be formatted as R1C1. |
| isLocal | bool | Whether the formula needs to be formatted by locale. |
| row | int | The row index. |
| column | int | The column index. |

**Returns:** The value or expression associated with this validation.

### getFormula1() {#getformula1_2}

Represents the value or expression associated with the data validation.

```python
def getFormula1(self) -> str
```

**Returns:** str

### getFormula2(bool, bool) {#getformula2}

Gets the value or expression associated with this validation.

```python
def getFormula2(self, isR1C1 : bool, isLocal : bool) -> str
```

| Parameter | Type | Description |
| --- | --- | --- |
| isR1C1 | bool | Whether the formula needs to be formatted as R1C1. |
| isLocal | bool | Whether the formula needs to be formatted by locale. |

**Returns:** The value or expression associated with this validation.

### getFormula2(bool, bool, int, int) {#getformula2_1}

Gets the value or expression associated with this validation for specific cell.

```python
def getFormula2(self, isR1C1 : bool, isLocal : bool, row : int, column : int) -> str
```

| Parameter | Type | Description |
| --- | --- | --- |
| isR1C1 | bool | Whether the formula needs to be formatted as R1C1. |
| isLocal | bool | Whether the formula needs to be formatted by locale. |
| row | int | The row index. |
| column | int | The column index. |

**Returns:** The value or expression associated with this validation.

### getFormula2() {#getformula2_2}

Represents the value or expression associated with the data validation.

```python
def getFormula2(self) -> str
```

**Returns:** str

### getIgnoreBlank() {#getignoreblank}

Indicates whether blank values are permitted by the range data validation.

```python
def getIgnoreBlank(self) -> bool
```

**Returns:** bool

### getInCellDropDown() {#getincelldropdown}

Indicates whether data validation displays a drop-down list that contains acceptable values.

```python
def getInCellDropDown(self) -> bool
```

**Returns:** bool

### getInputMessage() {#getinputmessage}

Represents the data validation input message.

```python
def getInputMessage(self) -> str
```

**Returns:** str

### getInputTitle() {#getinputtitle}

Represents the title of the data-validation input dialog box.

```python
def getInputTitle(self) -> str
```

**Returns:** str

### getListValue(int, int) {#getlistvalue}

Get the value for list of the validation for the specified cell.

```python
def getListValue(self, row : int, column : int) -> Any
```

| Parameter | Type | Description |
| --- | --- | --- |
| row | int | The row index. |
| column | int | The column index. |

**Returns:** The value to produce the list of this validation for the specified cell. If the list references to a range, then the returned value will be a ReferredArea object; Otherwise the returned value may be null, object[], or simple object.

### getOperator() {#getoperator}

Represents the operator for the data validation. See OperatorType

```python
def getOperator(self) -> int
```

**Returns:** int

### getShowError() {#getshowerror}

Indicates whether the data validation error message will be displayed whenever the user enters invalid data.

```python
def getShowError(self) -> bool
```

**Returns:** bool

### getShowInput() {#getshowinput}

Indicates whether the data validation input message will be displayed whenever the user selects a cell in the data validation range.

```python
def getShowInput(self) -> bool
```

**Returns:** bool

### getType() {#gettype}

Represents the data validation type. See ValidationType

```python
def getType(self) -> int
```

**Returns:** int

### getValue(int, int, bool) {#getvalue}

Get the value of validation on the specific cell.

```python
def getValue(self, row : int, column : int, isValue1 : bool) -> Any
```

| Parameter | Type | Description |
| --- | --- | --- |
| row | int | The row index. |
| column | int | The column index. |
| isValue1 | bool | Indicates whether getting the first value. |

**Returns:** Any

### getValue1() {#getvalue1}

Represents the first value associated with the data validation.

```python
def getValue1(self) -> Any
```

**Returns:** Any

### getValue2() {#getvalue2}

Represents the second value associated with the data validation.

```python
def getValue2(self) -> Any
```

**Returns:** Any

### removeACell(int, int) {#removeacell}

Remove the validation settings in the cell.

```python
def removeACell(self, row : int, column : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| row | int | The row index. |
| column | int | The column index. |

**Returns:** None

### removeArea(CellArea) {#removearea}

Remove the validation settings in the range.

```python
def removeArea(self, cellArea : CellArea) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| cellArea | CellArea | the areas where this validation settings should be removed. |

**Returns:** None

### removeAreas(list[CellArea]) {#removeareas}

Removes this validation from given areas.

```python
def removeAreas(self, areas : list[CellArea]) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| areas | list[CellArea] | the areas where this validation settings should be removed. |

**Returns:** None

### setAlertStyle(int) {#setalertstyle}

Represents the validation alert style. See ValidationAlertType

```python
def setAlertStyle(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setErrorMessage(str) {#seterrormessage}

Represents the data validation error message.

```python
def setErrorMessage(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setErrorTitle(str) {#seterrortitle}

Represents the title of the data-validation error dialog box.

```python
def setErrorTitle(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setFormula1(str, bool, bool) {#setformula1}

Sets the value or expression associated with this validation.

```python
def setFormula1(self, formula : str, isR1C1 : bool, isLocal : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| formula | str | The value or expression associated with this format condition. |
| isR1C1 | bool | Whether the formula is R1C1 formula. |
| isLocal | bool | Whether the formula is locale formatted. |

**Returns:** None

### setFormula1(str) {#setformula1_1}

Represents the value or expression associated with the data validation.

```python
def setFormula1(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setFormula2(str, bool, bool) {#setformula2}

Sets the value or expression associated with this validation.

```python
def setFormula2(self, formula : str, isR1C1 : bool, isLocal : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| formula | str | The value or expression associated with this format condition. |
| isR1C1 | bool | Whether the formula is R1C1 formula. |
| isLocal | bool | Whether the formula is locale formatted. |

**Returns:** None

### setFormula2(str) {#setformula2_1}

Represents the value or expression associated with the data validation.

```python
def setFormula2(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setIgnoreBlank(bool) {#setignoreblank}

Indicates whether blank values are permitted by the range data validation.

```python
def setIgnoreBlank(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setInCellDropDown(bool) {#setincelldropdown}

Indicates whether data validation displays a drop-down list that contains acceptable values.

```python
def setInCellDropDown(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setInputMessage(str) {#setinputmessage}

Represents the data validation input message.

```python
def setInputMessage(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setInputTitle(str) {#setinputtitle}

Represents the title of the data-validation input dialog box.

```python
def setInputTitle(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setOperator(int) {#setoperator}

Represents the operator for the data validation. See OperatorType

```python
def setOperator(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setShowError(bool) {#setshowerror}

Indicates whether the data validation error message will be displayed whenever the user enters invalid data.

```python
def setShowError(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setShowInput(bool) {#setshowinput}

Indicates whether the data validation input message will be displayed whenever the user selects a cell in the data validation range.

```python
def setShowInput(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setType(int) {#settype}

Represents the data validation type. See ValidationType

```python
def setType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setValue1(Any) {#setvalue1}

Represents the first value associated with the data validation.

```python
def setValue1(self, value : Any) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Any |  |

**Returns:** None

### setValue2(Any) {#setvalue2}

Represents the second value associated with the data validation.

```python
def setValue2(self, value : Any) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Any |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

