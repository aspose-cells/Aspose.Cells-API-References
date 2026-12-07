---
title: "ActiveXControl Class"
linktitle: "ActiveXControl"
articleTitle: "ActiveXControl"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.ActiveXControl class. Represents the ActiveX control."
type: docs
weight: 140
url: "/python-java/asposecells.api/activexcontrol/"
keywords: "ActiveXControl, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## ActiveXControl class

Represents the ActiveX control.

```python
class ActiveXControl : ActiveXControlBase
```

## Methods

| Name | Description |
| --- | --- |
| [getBackOleColor](../../asposecells.api/activexcontrolbase/#getbackolecolor)() | Gets the ole color of the background. |
| [getData](#getdata)() | Gets the binary data of the control. |
| [getFont](#getfont)() | Represents the font of the control. |
| [getForeOleColor](../../asposecells.api/activexcontrolbase/#getforeolecolor)() | Gets the ole color of the foreground. |
| [getHeight](../../asposecells.api/activexcontrolbase/#getheight)() | Gets the height of the control in unit of points. |
| [getIMEMode](#getimemode)() | Gets the default run-time mode of the Input Method Editor for the control as it receives focus. See InputMethodEditorMode |
| [getLinkedCell](../../asposecells.api/activexcontrolbase/#getlinkedcell)() | Gets the linked cell. |
| [getListFillRange](../../asposecells.api/activexcontrolbase/#getlistfillrange)() | Gets the list fill range. |
| [getMouseIcon](../../asposecells.api/activexcontrolbase/#getmouseicon)() | Gets a custom icon to display as the mouse pointer for the control. |
| [getMousePointer](../../asposecells.api/activexcontrolbase/#getmousepointer)() | Gets the type of icon displayed as the mouse pointer for the control. See ControlMousePointerType |
| [getShadow](../../asposecells.api/activexcontrolbase/#getshadow)() | Indicates whether to show a shadow. |
| [getTextAlign](#gettextalign)() | Represents how to align the text used by the control. See TextAlignmentType |
| [getType](../../asposecells.api/activexcontrolbase/#gettype)() | Gets the type of the ActiveX control. See ControlType |
| [getWidth](../../asposecells.api/activexcontrolbase/#getwidth)() | Gets the width of the control in unit of points. |
| [getWorkbook](../../asposecells.api/activexcontrolbase/#getworkbook)() | Gets the ActiveXControlBase.getWorkbook() object. |
| [isAutoSize](#isautosize)() | Indicates whether the control will automatically resize to display its entire contents. |
| [isEnabled](#isenabled)() | Indicates whether the control can receive the focus and respond to user-generated events. |
| [isLocked](#islocked)() | Indicates whether data in the control is locked for editing. |
| [isTransparent](#istransparent)() | Indicates whether the control is transparent. |
| [isVisible](../../asposecells.api/activexcontrolbase/#isvisible)() | Indicates whether this control is visible. |
| [setAutoSize](#setautosize)(bool) | Indicates whether the control will automatically resize to display its entire contents. |
| [setBackOleColor](../../asposecells.api/activexcontrolbase/#setbackolecolor)(int) | Sets the ole color of the background. |
| [setEnabled](#setenabled)(bool) | Indicates whether the control can receive the focus and respond to user-generated events. |
| [setForeOleColor](../../asposecells.api/activexcontrolbase/#setforeolecolor)(int) | Sets the ole color of the foreground. |
| [setHeight](../../asposecells.api/activexcontrolbase/#setheight)(float) | Sets the height of the control in unit of points. |
| [setIMEMode](#setimemode)(int) | Sets the default run-time mode of the Input Method Editor for the control as it receives focus. See InputMethodEditorMode |
| [setLinkedCell](../../asposecells.api/activexcontrolbase/#setlinkedcell)(str) | Sets the linked cell. |
| [setListFillRange](../../asposecells.api/activexcontrolbase/#setlistfillrange)(str) | Sets the list fill range. |
| [setLocked](#setlocked)(bool) | Indicates whether data in the control is locked for editing. |
| [setMouseIcon](../../asposecells.api/activexcontrolbase/#setmouseicon)(list[int]) | Sets a custom icon to display as the mouse pointer for the control. |
| [setMousePointer](../../asposecells.api/activexcontrolbase/#setmousepointer)(int) | Sets the type of icon displayed as the mouse pointer for the control. See ControlMousePointerType |
| [setShadow](../../asposecells.api/activexcontrolbase/#setshadow)(bool) | Indicates whether to show a shadow. |
| [setTextAlign](#settextalign)(int) | Represents how to align the text used by the control. See TextAlignmentType |
| [setTransparent](#settransparent)(bool) | Indicates whether the control is transparent. |
| [setVisible](../../asposecells.api/activexcontrolbase/#setvisible)(bool) | Indicates whether this control is visible. |
| [setWidth](../../asposecells.api/activexcontrolbase/#setwidth)(float) | Sets the width of the control in unit of points. |

### getData() {#getdata}

Gets the binary data of the control.

```python
def getData(self) -> list[int]
```

**Returns:** list[int]

### getFont() {#getfont}

Represents the font of the control.

```python
def getFont(self) -> Font
```

**Returns:** [Font](../../../asposecells.api/font/)

### getIMEMode() {#getimemode}

Gets the default run-time mode of the Input Method Editor for the control as it receives focus. See InputMethodEditorMode

```python
def getIMEMode(self) -> int
```

**Returns:** int

### getTextAlign() {#gettextalign}

Represents how to align the text used by the control. See TextAlignmentType

```python
def getTextAlign(self) -> int
```

**Returns:** int

### isAutoSize() {#isautosize}

Indicates whether the control will automatically resize to display its entire contents.

```python
def isAutoSize(self) -> bool
```

**Returns:** bool

### isEnabled() {#isenabled}

Indicates whether the control can receive the focus and respond to user-generated events.

```python
def isEnabled(self) -> bool
```

**Returns:** bool

### isLocked() {#islocked}

Indicates whether data in the control is locked for editing.

```python
def isLocked(self) -> bool
```

**Returns:** bool

### isTransparent() {#istransparent}

Indicates whether the control is transparent.

```python
def isTransparent(self) -> bool
```

**Returns:** bool

### setAutoSize(bool) {#setautosize}

Indicates whether the control will automatically resize to display its entire contents.

```python
def setAutoSize(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setEnabled(bool) {#setenabled}

Indicates whether the control can receive the focus and respond to user-generated events.

```python
def setEnabled(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setIMEMode(int) {#setimemode}

Sets the default run-time mode of the Input Method Editor for the control as it receives focus. See InputMethodEditorMode

```python
def setIMEMode(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setLocked(bool) {#setlocked}

Indicates whether data in the control is locked for editing.

```python
def setLocked(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setTextAlign(int) {#settextalign}

Represents how to align the text used by the control. See TextAlignmentType

```python
def setTextAlign(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setTransparent(bool) {#settransparent}

Indicates whether the control is transparent.

```python
def setTransparent(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### See Also

* class [ActiveXControlBase](../activexcontrolbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

