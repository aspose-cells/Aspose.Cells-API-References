---
title: "ActiveXControlBase Class"
linktitle: "ActiveXControlBase"
articleTitle: "ActiveXControlBase"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.ActiveXControlBase class. Represents the ActiveX control."
type: docs
weight: 150
url: "/python-java/asposecells.api/activexcontrolbase/"
keywords: "ActiveXControlBase, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## ActiveXControlBase class

Represents the ActiveX control.

```python
class ActiveXControlBase
```

## Methods

| Name | Description |
| --- | --- |
| [getBackOleColor](#getbackolecolor)() | Gets the ole color of the background. |
| [getData](#getdata)() | Gets the binary data of the control. |
| [getForeOleColor](#getforeolecolor)() | Gets the ole color of the foreground. |
| [getHeight](#getheight)() | Gets the height of the control in unit of points. |
| [getLinkedCell](#getlinkedcell)() | Gets the linked cell. |
| [getListFillRange](#getlistfillrange)() | Gets the list fill range. |
| [getMouseIcon](#getmouseicon)() | Gets a custom icon to display as the mouse pointer for the control. |
| [getMousePointer](#getmousepointer)() | Gets the type of icon displayed as the mouse pointer for the control. See ControlMousePointerType |
| [getShadow](#getshadow)() | Indicates whether to show a shadow. |
| [getType](#gettype)() | Gets the type of the ActiveX control. See ControlType |
| [getWidth](#getwidth)() | Gets the width of the control in unit of points. |
| [getWorkbook](#getworkbook)() | Gets the ActiveXControlBase.getWorkbook() object. |
| [isVisible](#isvisible)() | Indicates whether this control is visible. |
| [setBackOleColor](#setbackolecolor)(int) | Sets the ole color of the background. |
| [setForeOleColor](#setforeolecolor)(int) | Sets the ole color of the foreground. |
| [setHeight](#setheight)(float) | Sets the height of the control in unit of points. |
| [setLinkedCell](#setlinkedcell)(str) | Sets the linked cell. |
| [setListFillRange](#setlistfillrange)(str) | Sets the list fill range. |
| [setMouseIcon](#setmouseicon)(list[int]) | Sets a custom icon to display as the mouse pointer for the control. |
| [setMousePointer](#setmousepointer)(int) | Sets the type of icon displayed as the mouse pointer for the control. See ControlMousePointerType |
| [setShadow](#setshadow)(bool) | Indicates whether to show a shadow. |
| [setVisible](#setvisible)(bool) | Indicates whether this control is visible. |
| [setWidth](#setwidth)(float) | Sets the width of the control in unit of points. |

### getBackOleColor() {#getbackolecolor}

Gets the ole color of the background.

```python
def getBackOleColor(self) -> int
```

**Returns:** int

### getData() {#getdata}

Gets the binary data of the control.

```python
def getData(self) -> list[int]
```

**Returns:** list[int]

### getForeOleColor() {#getforeolecolor}

Gets the ole color of the foreground.

```python
def getForeOleColor(self) -> int
```

**Returns:** int

### getHeight() {#getheight}

Gets the height of the control in unit of points.

```python
def getHeight(self) -> float
```

**Returns:** float

### getLinkedCell() {#getlinkedcell}

Gets the linked cell.

```python
def getLinkedCell(self) -> str
```

**Returns:** str

### getListFillRange() {#getlistfillrange}

Gets the list fill range.

```python
def getListFillRange(self) -> str
```

**Returns:** str

### getMouseIcon() {#getmouseicon}

Gets a custom icon to display as the mouse pointer for the control.

```python
def getMouseIcon(self) -> list[int]
```

**Returns:** list[int]

### getMousePointer() {#getmousepointer}

Gets the type of icon displayed as the mouse pointer for the control. See ControlMousePointerType

```python
def getMousePointer(self) -> int
```

**Returns:** int

### getShadow() {#getshadow}

Indicates whether to show a shadow.

```python
def getShadow(self) -> bool
```

**Returns:** bool

### getType() {#gettype}

Gets the type of the ActiveX control. See ControlType

```python
def getType(self) -> int
```

**Returns:** int

### getWidth() {#getwidth}

Gets the width of the control in unit of points.

```python
def getWidth(self) -> float
```

**Returns:** float

### getWorkbook() {#getworkbook}

Gets the ActiveXControlBase.getWorkbook() object.

```python
def getWorkbook(self) -> Workbook
```

**Returns:** [Workbook](../../../asposecells.api/workbook/)

### isVisible() {#isvisible}

Indicates whether this control is visible.

```python
def isVisible(self) -> bool
```

**Returns:** bool

### setBackOleColor(int) {#setbackolecolor}

Sets the ole color of the background.

```python
def setBackOleColor(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setForeOleColor(int) {#setforeolecolor}

Sets the ole color of the foreground.

```python
def setForeOleColor(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setHeight(float) {#setheight}

Sets the height of the control in unit of points.

```python
def setHeight(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setLinkedCell(str) {#setlinkedcell}

Sets the linked cell.

```python
def setLinkedCell(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setListFillRange(str) {#setlistfillrange}

Sets the list fill range.

```python
def setListFillRange(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setMouseIcon(list[int]) {#setmouseicon}

Sets a custom icon to display as the mouse pointer for the control.

```python
def setMouseIcon(self, value : list[int]) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | list[int] |  |

**Returns:** None

### setMousePointer(int) {#setmousepointer}

Sets the type of icon displayed as the mouse pointer for the control. See ControlMousePointerType

```python
def setMousePointer(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setShadow(bool) {#setshadow}

Indicates whether to show a shadow.

```python
def setShadow(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setVisible(bool) {#setvisible}

Indicates whether this control is visible.

```python
def setVisible(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setWidth(float) {#setwidth}

Sets the width of the control in unit of points.

```python
def setWidth(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

