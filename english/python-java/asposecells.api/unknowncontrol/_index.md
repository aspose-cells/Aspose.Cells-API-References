---
title: "UnknownControl Class"
linktitle: "UnknownControl"
articleTitle: "UnknownControl"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.UnknownControl class. Unknow control."
type: docs
weight: 7860
url: "/python-java/asposecells.api/unknowncontrol/"
keywords: "UnknownControl, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## UnknownControl class

Unknow control.

```python
class UnknownControl : ActiveXControl
```

## Methods

| Name | Description |
| --- | --- |
| [getBackOleColor](../../asposecells.api/activexcontrolbase/#getbackolecolor)() | Gets the ole color of the background. |
| [getData](#getdata)() | Gets the binary data of the control. |
| [getFont](../../asposecells.api/activexcontrol/#getfont)() | Represents the font of the control. |
| [getForeOleColor](../../asposecells.api/activexcontrolbase/#getforeolecolor)() | Gets the ole color of the foreground. |
| [getHeight](../../asposecells.api/activexcontrolbase/#getheight)() | Gets the height of the control in unit of points. |
| [getIMEMode](../../asposecells.api/activexcontrol/#getimemode)() | Gets the default run-time mode of the Input Method Editor for the control as it receives focus. See InputMethodEditorMode |
| [getLinkedCell](../../asposecells.api/activexcontrolbase/#getlinkedcell)() | Gets the linked cell. |
| [getListFillRange](../../asposecells.api/activexcontrolbase/#getlistfillrange)() | Gets the list fill range. |
| [getMouseIcon](../../asposecells.api/activexcontrolbase/#getmouseicon)() | Gets a custom icon to display as the mouse pointer for the control. |
| [getMousePointer](../../asposecells.api/activexcontrolbase/#getmousepointer)() | Gets the type of icon displayed as the mouse pointer for the control. See ControlMousePointerType |
| [getRelationshipData](#getrelationshipdata)(str) | Gets the related data. |
| [getShadow](../../asposecells.api/activexcontrolbase/#getshadow)() | Indicates whether to show a shadow. |
| [getTextAlign](../../asposecells.api/activexcontrol/#gettextalign)() | Represents how to align the text used by the control. See TextAlignmentType |
| [getType](#gettype)() | Gets the type of the ActiveX control. See ControlType |
| [getWidth](../../asposecells.api/activexcontrolbase/#getwidth)() | Gets the width of the control in unit of points. |
| [getWorkbook](../../asposecells.api/activexcontrolbase/#getworkbook)() | Gets the ActiveXControlBase.getWorkbook() object. |
| [isAutoSize](../../asposecells.api/activexcontrol/#isautosize)() | Indicates whether the control will automatically resize to display its entire contents. |
| [isEnabled](../../asposecells.api/activexcontrol/#isenabled)() | Indicates whether the control can receive the focus and respond to user-generated events. |
| [isLocked](../../asposecells.api/activexcontrol/#islocked)() | Indicates whether data in the control is locked for editing. |
| [isTransparent](../../asposecells.api/activexcontrol/#istransparent)() | Indicates whether the control is transparent. |
| [isVisible](../../asposecells.api/activexcontrolbase/#isvisible)() | Indicates whether this control is visible. |
| [setAutoSize](../../asposecells.api/activexcontrol/#setautosize)(bool) | Indicates whether the control will automatically resize to display its entire contents. |
| [setBackOleColor](../../asposecells.api/activexcontrolbase/#setbackolecolor)(int) | Sets the ole color of the background. |
| [setEnabled](../../asposecells.api/activexcontrol/#setenabled)(bool) | Indicates whether the control can receive the focus and respond to user-generated events. |
| [setForeOleColor](../../asposecells.api/activexcontrolbase/#setforeolecolor)(int) | Sets the ole color of the foreground. |
| [setHeight](../../asposecells.api/activexcontrolbase/#setheight)(float) | Sets the height of the control in unit of points. |
| [setIMEMode](../../asposecells.api/activexcontrol/#setimemode)(int) | Sets the default run-time mode of the Input Method Editor for the control as it receives focus. See InputMethodEditorMode |
| [setLinkedCell](../../asposecells.api/activexcontrolbase/#setlinkedcell)(str) | Sets the linked cell. |
| [setListFillRange](../../asposecells.api/activexcontrolbase/#setlistfillrange)(str) | Sets the list fill range. |
| [setLocked](../../asposecells.api/activexcontrol/#setlocked)(bool) | Indicates whether data in the control is locked for editing. |
| [setMouseIcon](../../asposecells.api/activexcontrolbase/#setmouseicon)(list[int]) | Sets a custom icon to display as the mouse pointer for the control. |
| [setMousePointer](../../asposecells.api/activexcontrolbase/#setmousepointer)(int) | Sets the type of icon displayed as the mouse pointer for the control. See ControlMousePointerType |
| [setShadow](../../asposecells.api/activexcontrolbase/#setshadow)(bool) | Indicates whether to show a shadow. |
| [setTextAlign](../../asposecells.api/activexcontrol/#settextalign)(int) | Represents how to align the text used by the control. See TextAlignmentType |
| [setTransparent](../../asposecells.api/activexcontrol/#settransparent)(bool) | Indicates whether the control is transparent. |
| [setVisible](../../asposecells.api/activexcontrolbase/#setvisible)(bool) | Indicates whether this control is visible. |
| [setWidth](../../asposecells.api/activexcontrolbase/#setwidth)(float) | Sets the width of the control in unit of points. |

### getData() {#getdata}

Gets the binary data of the control.

```python
def getData(self) -> list[int]
```

**Returns:** list[int]

### getRelationshipData(str) {#getrelationshipdata}

Gets the related data.

```python
def getRelationshipData(self, relId : str) -> list[int]
```

| Parameter | Type | Description |
| --- | --- | --- |
| relId | str | The relationship id. |

**Returns:** Returns the related data.

### getType() {#gettype}

Gets the type of the ActiveX control. See ControlType

```python
def getType(self) -> int
```

**Returns:** int

### See Also

* class [ActiveXControl](../activexcontrol/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

