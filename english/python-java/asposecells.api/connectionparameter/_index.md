---
title: "ConnectionParameter Class"
linktitle: "ConnectionParameter"
articleTitle: "ConnectionParameter"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.ConnectionParameter class. Specifies properties about any parameters used with external data connections Parameters are valid for ODBC and we..."
type: docs
weight: 1220
url: "/python-java/asposecells.api/connectionparameter/"
keywords: "ConnectionParameter, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## ConnectionParameter class

Specifies properties about any parameters used with external data connections Parameters are valid for ODBC and web queries.

```python
class ConnectionParameter
```

## Methods

| Name | Description |
| --- | --- |
| [getCellReference](#getcellreference)() | Cell reference indicating which cell's value to use for the query parameter. Used only when parameterType is cell. |
| [getName](#getname)() | The name of the parameter. |
| [getPrompt](#getprompt)() | Prompt string for the parameter. Presented to the spreadsheet user along with input UI to collect the parameter value before refreshing the external data. Used only when parameterType = prompt. |
| [getRefreshOnChange](#getrefreshonchange)() | Flag indicating whether the query should automatically refresh when the contents of a cell that provides the parameter value changes. If true, then external data is refreshed using the new parameter value every time there's a change. If false, then external data is only refreshed when requested by the user, or some other event triggers refresh (e.g., workbook opened). |
| [getSqlType](#getsqltype)() | SQL data type of the parameter. Only valid for ODBC sources. See SqlDataType |
| [getType](#gettype)() | Type of parameter used. If the parameterType=value, then the value from boolean, double, integer, or string will be used. In this case, it is expected that only one of {boolean, double, integer, or string} will be specified. See ConnectionParameterType |
| [getValue](#getvalue)() | Non-integer numeric value,Integer value,String value or Boolean value to use as the query parameter. Used only when parameterType is value. |
| [setCellReference](#setcellreference)(str) | Cell reference indicating which cell's value to use for the query parameter. Used only when parameterType is cell. |
| [setName](#setname)(str) | The name of the parameter. |
| [setPrompt](#setprompt)(str) | Prompt string for the parameter. Presented to the spreadsheet user along with input UI to collect the parameter value before refreshing the external data. Used only when parameterType = prompt. |
| [setRefreshOnChange](#setrefreshonchange)(bool) | Flag indicating whether the query should automatically refresh when the contents of a cell that provides the parameter value changes. If true, then external data is refreshed using the new parameter value every time there's a change. If false, then external data is only refreshed when requested by the user, or some other event triggers refresh (e.g., workbook opened). |
| [setSqlType](#setsqltype)(int) | SQL data type of the parameter. Only valid for ODBC sources. See SqlDataType |
| [setType](#settype)(int) | Type of parameter used. If the parameterType=value, then the value from boolean, double, integer, or string will be used. In this case, it is expected that only one of {boolean, double, integer, or string} will be specified. See ConnectionParameterType |
| [setValue](#setvalue)(Any) | Non-integer numeric value,Integer value,String value or Boolean value to use as the query parameter. Used only when parameterType is value. |

### getCellReference() {#getcellreference}

Cell reference indicating which cell's value to use for the query parameter. Used only when parameterType is cell.

```python
def getCellReference(self) -> str
```

**Returns:** str

### getName() {#getname}

The name of the parameter.

```python
def getName(self) -> str
```

**Returns:** str

### getPrompt() {#getprompt}

Prompt string for the parameter. Presented to the spreadsheet user along with input UI to collect the parameter value before refreshing the external data. Used only when parameterType = prompt.

```python
def getPrompt(self) -> str
```

**Returns:** str

### getRefreshOnChange() {#getrefreshonchange}

Flag indicating whether the query should automatically refresh when the contents of a cell that provides the parameter value changes. If true, then external data is refreshed using the new parameter value every time there's a change. If false, then external data is only refreshed when requested by the user, or some other event triggers refresh (e.g., workbook opened).

```python
def getRefreshOnChange(self) -> bool
```

**Returns:** bool

### getSqlType() {#getsqltype}

SQL data type of the parameter. Only valid for ODBC sources. See SqlDataType

```python
def getSqlType(self) -> int
```

**Returns:** int

### getType() {#gettype}

Type of parameter used. If the parameterType=value, then the value from boolean, double, integer, or string will be used.  In this case, it is expected that only one of {boolean, double, integer, or string} will be specified. See ConnectionParameterType

```python
def getType(self) -> int
```

**Returns:** int

### getValue() {#getvalue}

Non-integer numeric value,Integer value,String value or Boolean value to use as the query parameter. Used only when parameterType is value.

```python
def getValue(self) -> Any
```

**Returns:** Any

### setCellReference(str) {#setcellreference}

Cell reference indicating which cell's value to use for the query parameter. Used only when parameterType is cell.

```python
def setCellReference(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setName(str) {#setname}

The name of the parameter.

```python
def setName(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setPrompt(str) {#setprompt}

Prompt string for the parameter. Presented to the spreadsheet user along with input UI to collect the parameter value before refreshing the external data. Used only when parameterType = prompt.

```python
def setPrompt(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setRefreshOnChange(bool) {#setrefreshonchange}

Flag indicating whether the query should automatically refresh when the contents of a cell that provides the parameter value changes. If true, then external data is refreshed using the new parameter value every time there's a change. If false, then external data is only refreshed when requested by the user, or some other event triggers refresh (e.g., workbook opened).

```python
def setRefreshOnChange(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setSqlType(int) {#setsqltype}

SQL data type of the parameter. Only valid for ODBC sources. See SqlDataType

```python
def setSqlType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setType(int) {#settype}

Type of parameter used. If the parameterType=value, then the value from boolean, double, integer, or string will be used.  In this case, it is expected that only one of {boolean, double, integer, or string} will be specified. See ConnectionParameterType

```python
def setType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setValue(Any) {#setvalue}

Non-integer numeric value,Integer value,String value or Boolean value to use as the query parameter. Used only when parameterType is value.

```python
def setValue(self, value : Any) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Any |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

