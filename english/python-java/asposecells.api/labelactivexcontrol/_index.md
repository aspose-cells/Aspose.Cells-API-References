---
title: "LabelActiveXControl Class"
linktitle: "LabelActiveXControl"
articleTitle: "LabelActiveXControl"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.LabelActiveXControl class. Represents the label ActiveX control."
type: docs
weight: 3590
url: "/python-java/asposecells.api/labelactivexcontrol/"
keywords: "LabelActiveXControl, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## LabelActiveXControl class

Represents the label ActiveX control.

```python
class LabelActiveXControl : ActiveXControl
```

## Methods

| Name | Description |
| --- | --- |
| [getAccelerator](#getaccelerator)() | Gets the accelerator key for the control. |
| [getBackOleColor](../../asposecells.api/activexcontrolbase/#getbackolecolor)() | Gets the ole color of the background. |
| [getBorderOleColor](#getborderolecolor)() | Gets the ole color of the background. |
| [getBorderStyle](#getborderstyle)() | Gets the type of border used by the control. See ControlBorderType |
| [getCaption](#getcaption)() | Gets the descriptive text that appears on a control. |
| [getData](../../asposecells.api/activexcontrol/#getdata)() | Gets the binary data of the control. |
| [getFont](../../asposecells.api/activexcontrol/#getfont)() | Represents the font of the control. |
| [getForeOleColor](../../asposecells.api/activexcontrolbase/#getforeolecolor)() | Gets the ole color of the foreground. |
| [getHeight](../../asposecells.api/activexcontrolbase/#getheight)() | Gets the height of the control in unit of points. |
| [getIMEMode](../../asposecells.api/activexcontrol/#getimemode)() | Gets the default run-time mode of the Input Method Editor for the control as it receives focus. See InputMethodEditorMode |
| [getLinkedCell](../../asposecells.api/activexcontrolbase/#getlinkedcell)() | Gets the linked cell. |
| [getListFillRange](../../asposecells.api/activexcontrolbase/#getlistfillrange)() | Gets the list fill range. |
| [getMouseIcon](../../asposecells.api/activexcontrolbase/#getmouseicon)() | Gets a custom icon to display as the mouse pointer for the control. |
| [getMousePointer](../../asposecells.api/activexcontrolbase/#getmousepointer)() | Gets the type of icon displayed as the mouse pointer for the control. See ControlMousePointerType |
| [getPicture](#getpicture)() | Gets the data of the picture. |
| [getPicturePosition](#getpictureposition)() | Gets the location of the control's picture relative to its caption. See ControlPicturePositionType |
| [getShadow](../../asposecells.api/activexcontrolbase/#getshadow)() | Indicates whether to show a shadow. |
| [getSpecialEffect](#getspecialeffect)() | Gets the special effect of the control. See ControlSpecialEffectType |
| [getTextAlign](../../asposecells.api/activexcontrol/#gettextalign)() | Represents how to align the text used by the control. See TextAlignmentType |
| [getType](#gettype)() | Gets the type of the ActiveX control. See ControlType |
| [getWidth](../../asposecells.api/activexcontrolbase/#getwidth)() | Gets the width of the control in unit of points. |
| [getWorkbook](../../asposecells.api/activexcontrolbase/#getworkbook)() | Gets the ActiveXControlBase.getWorkbook() object. |
| [isAutoSize](../../asposecells.api/activexcontrol/#isautosize)() | Indicates whether the control will automatically resize to display its entire contents. |
| [isEnabled](../../asposecells.api/activexcontrol/#isenabled)() | Indicates whether the control can receive the focus and respond to user-generated events. |
| [isLocked](../../asposecells.api/activexcontrol/#islocked)() | Indicates whether data in the control is locked for editing. |
| [isTransparent](../../asposecells.api/activexcontrol/#istransparent)() | Indicates whether the control is transparent. |
| [isVisible](../../asposecells.api/activexcontrolbase/#isvisible)() | Indicates whether this control is visible. |
| [isWordWrapped](#iswordwrapped)() | Indicates whether the contents of the control automatically wrap at the end of a line. |
| [setAccelerator](#setaccelerator)(str) | Sets the accelerator key for the control. |
| [setAutoSize](../../asposecells.api/activexcontrol/#setautosize)(bool) | Indicates whether the control will automatically resize to display its entire contents. |
| [setBackOleColor](../../asposecells.api/activexcontrolbase/#setbackolecolor)(int) | Sets the ole color of the background. |
| [setBorderOleColor](#setborderolecolor)(int) | Sets the ole color of the background. |
| [setBorderStyle](#setborderstyle)(int) | Sets the type of border used by the control. See ControlBorderType |
| [setCaption](#setcaption)(str) | Sets the descriptive text that appears on a control. |
| [setEnabled](../../asposecells.api/activexcontrol/#setenabled)(bool) | Indicates whether the control can receive the focus and respond to user-generated events. |
| [setForeOleColor](../../asposecells.api/activexcontrolbase/#setforeolecolor)(int) | Sets the ole color of the foreground. |
| [setHeight](../../asposecells.api/activexcontrolbase/#setheight)(float) | Sets the height of the control in unit of points. |
| [setIMEMode](../../asposecells.api/activexcontrol/#setimemode)(int) | Sets the default run-time mode of the Input Method Editor for the control as it receives focus. See InputMethodEditorMode |
| [setLinkedCell](../../asposecells.api/activexcontrolbase/#setlinkedcell)(str) | Sets the linked cell. |
| [setListFillRange](../../asposecells.api/activexcontrolbase/#setlistfillrange)(str) | Sets the list fill range. |
| [setLocked](../../asposecells.api/activexcontrol/#setlocked)(bool) | Indicates whether data in the control is locked for editing. |
| [setMouseIcon](../../asposecells.api/activexcontrolbase/#setmouseicon)(list[int]) | Sets a custom icon to display as the mouse pointer for the control. |
| [setMousePointer](../../asposecells.api/activexcontrolbase/#setmousepointer)(int) | Sets the type of icon displayed as the mouse pointer for the control. See ControlMousePointerType |
| [setPicture](#setpicture)(list[int]) | Sets the data of the picture. |
| [setPicturePosition](#setpictureposition)(int) | Sets the location of the control's picture relative to its caption. See ControlPicturePositionType |
| [setShadow](../../asposecells.api/activexcontrolbase/#setshadow)(bool) | Indicates whether to show a shadow. |
| [setSpecialEffect](#setspecialeffect)(int) | Sets the special effect of the control. See ControlSpecialEffectType |
| [setTextAlign](../../asposecells.api/activexcontrol/#settextalign)(int) | Represents how to align the text used by the control. See TextAlignmentType |
| [setTransparent](../../asposecells.api/activexcontrol/#settransparent)(bool) | Indicates whether the control is transparent. |
| [setVisible](../../asposecells.api/activexcontrolbase/#setvisible)(bool) | Indicates whether this control is visible. |
| [setWidth](../../asposecells.api/activexcontrolbase/#setwidth)(float) | Sets the width of the control in unit of points. |
| [setWordWrapped](#setwordwrapped)(bool) | Indicates whether the contents of the control automatically wrap at the end of a line. |

### getAccelerator() {#getaccelerator}

Gets the accelerator key for the control.

```python
def getAccelerator(self) -> str
```

**Returns:** str

### getBorderOleColor() {#getborderolecolor}

Gets the ole color of the background.

```python
def getBorderOleColor(self) -> int
```

**Returns:** int

### getBorderStyle() {#getborderstyle}

Gets the type of border used by the control. See ControlBorderType

```python
def getBorderStyle(self) -> int
```

**Returns:** int

### getCaption() {#getcaption}

Gets the descriptive text that appears on a control.

```python
def getCaption(self) -> str
```

**Returns:** str

### getPicture() {#getpicture}

Gets the data of the picture.

```python
def getPicture(self) -> list[int]
```

**Returns:** list[int]

### getPicturePosition() {#getpictureposition}

Gets the location of the control's picture relative to its caption. See ControlPicturePositionType

```python
def getPicturePosition(self) -> int
```

**Returns:** int

### getSpecialEffect() {#getspecialeffect}

Gets the special effect of the control. See ControlSpecialEffectType

```python
def getSpecialEffect(self) -> int
```

**Returns:** int

### getType() {#gettype}

Gets the type of the ActiveX control. See ControlType

```python
def getType(self) -> int
```

**Returns:** int

### isWordWrapped() {#iswordwrapped}

Indicates whether the contents of the control automatically wrap at the end of a line.

```python
def isWordWrapped(self) -> bool
```

**Returns:** bool

### setAccelerator(str) {#setaccelerator}

Sets the accelerator key for the control.

```python
def setAccelerator(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setBorderOleColor(int) {#setborderolecolor}

Sets the ole color of the background.

```python
def setBorderOleColor(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setBorderStyle(int) {#setborderstyle}

Sets the type of border used by the control. See ControlBorderType

```python
def setBorderStyle(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setCaption(str) {#setcaption}

Sets the descriptive text that appears on a control.

```python
def setCaption(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setPicture(list[int]) {#setpicture}

Sets the data of the picture.

```python
def setPicture(self, value : list[int]) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | list[int] |  |

**Returns:** None

### setPicturePosition(int) {#setpictureposition}

Sets the location of the control's picture relative to its caption. See ControlPicturePositionType

```python
def setPicturePosition(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setSpecialEffect(int) {#setspecialeffect}

Sets the special effect of the control. See ControlSpecialEffectType

```python
def setSpecialEffect(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setWordWrapped(bool) {#setwordwrapped}

Indicates whether the contents of the control automatically wrap at the end of a line.

```python
def setWordWrapped(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### See Also

* class [ActiveXControl](../activexcontrol/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

