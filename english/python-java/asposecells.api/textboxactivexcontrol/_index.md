---
title: "TextBoxActiveXControl Class"
linktitle: "TextBoxActiveXControl"
articleTitle: "TextBoxActiveXControl"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.TextBoxActiveXControl class. Represents a text box ActiveX control."
type: docs
weight: 7270
url: "/python-java/asposecells.api/textboxactivexcontrol/"
keywords: "TextBoxActiveXControl, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## TextBoxActiveXControl class

Represents a text box ActiveX control.

```python
class TextBoxActiveXControl : ActiveXControl
```

## Methods

| Name | Description |
| --- | --- |
| [getBackOleColor](../../asposecells.api/activexcontrolbase/#getbackolecolor)() | Gets the ole color of the background. |
| [getBorderOleColor](#getborderolecolor)() | Gets the ole color of the background. |
| [getBorderStyle](#getborderstyle)() | Gets the type of border used by the control. See ControlBorderType |
| [getData](../../asposecells.api/activexcontrol/#getdata)() | Gets the binary data of the control. |
| [getDropButtonStyle](#getdropbuttonstyle)() | Specifies the symbol displayed on the drop button See DropButtonStyle |
| [getEnterFieldBehavior](#getenterfieldbehavior)() | Specifies selection behavior when entering the control. True specifies that the selection remains unchanged from last time the control was active. False specifies that all the text in the control will be selected when entering the control. |
| [getEnterKeyBehavior](#getenterkeybehavior)() | Specifies the behavior of the ENTER key. True specifies that pressing ENTER will create a new line. False specifies that pressing ENTER will move the focus to the next object in the tab order. |
| [getFont](../../asposecells.api/activexcontrol/#getfont)() | Represents the font of the control. |
| [getForeOleColor](../../asposecells.api/activexcontrolbase/#getforeolecolor)() | Gets the ole color of the foreground. |
| [getHeight](../../asposecells.api/activexcontrolbase/#getheight)() | Gets the height of the control in unit of points. |
| [getHideSelection](#gethideselection)() | Indicates whether selected text in the control appears highlighted when the control does not have focus. |
| [getIMEMode](../../asposecells.api/activexcontrol/#getimemode)() | Gets the default run-time mode of the Input Method Editor for the control as it receives focus. See InputMethodEditorMode |
| [getIntegralHeight](#getintegralheight)() | Indicates whether the control will only show complete lines of text without showing any partial lines. |
| [getLinkedCell](../../asposecells.api/activexcontrolbase/#getlinkedcell)() | Gets the linked cell. |
| [getListFillRange](../../asposecells.api/activexcontrolbase/#getlistfillrange)() | Gets the list fill range. |
| [getMaxLength](#getmaxlength)() | Gets the maximum number of characters |
| [getMouseIcon](../../asposecells.api/activexcontrolbase/#getmouseicon)() | Gets a custom icon to display as the mouse pointer for the control. |
| [getMousePointer](../../asposecells.api/activexcontrolbase/#getmousepointer)() | Gets the type of icon displayed as the mouse pointer for the control. See ControlMousePointerType |
| [getPasswordChar](#getpasswordchar)() | Gets a character to be displayed in place of the characters entered. |
| [getScrollBars](#getscrollbars)() | Indicates specifies whether the control has vertical scroll bars, horizontal scroll bars, both, or neither. See ControlScrollBarType |
| [getShadow](../../asposecells.api/activexcontrolbase/#getshadow)() | Indicates whether to show a shadow. |
| [getShowDropButtonTypeWhen](#getshowdropbuttontypewhen)() | Specifies the symbol displayed on the drop button See ShowDropButtonType |
| [getSpecialEffect](#getspecialeffect)() | Gets the special effect of the control. See ControlSpecialEffectType |
| [getTabKeyBehavior](#gettabkeybehavior)() | Indicates whether tab characters are allowed in the text of the control. |
| [getText](#gettext)() | Gets text of the control. |
| [getTextAlign](../../asposecells.api/activexcontrol/#gettextalign)() | Represents how to align the text used by the control. See TextAlignmentType |
| [getType](#gettype)() | Gets the type of the ActiveX control. See ControlType |
| [getWidth](../../asposecells.api/activexcontrolbase/#getwidth)() | Gets the width of the control in unit of points. |
| [getWorkbook](../../asposecells.api/activexcontrolbase/#getworkbook)() | Gets the ActiveXControlBase.getWorkbook() object. |
| [isAutoSize](../../asposecells.api/activexcontrol/#isautosize)() | Indicates whether the control will automatically resize to display its entire contents. |
| [isAutoTab](#isautotab)() | Indicates whether the focus will automatically move to the next control when the user enters the maximum number of characters. |
| [isAutoWordSelected](#isautowordselected)() | Specifies the basic unit used to extend a selection. True specifies that the basic unit is a single character. false specifies that the basic unit is a whole word. |
| [isDragBehaviorEnabled](#isdragbehaviorenabled)() | Indicates whether dragging and dropping is enabled for the control. |
| [isEditable](#iseditable)() | Indicates whether the user can type into the control. |
| [isEnabled](../../asposecells.api/activexcontrol/#isenabled)() | Indicates whether the control can receive the focus and respond to user-generated events. |
| [isLocked](../../asposecells.api/activexcontrol/#islocked)() | Indicates whether data in the control is locked for editing. |
| [isMultiLine](#ismultiline)() | Indicates whether the control can display more than one line of text. |
| [isTransparent](../../asposecells.api/activexcontrol/#istransparent)() | Indicates whether the control is transparent. |
| [isVisible](../../asposecells.api/activexcontrolbase/#isvisible)() | Indicates whether this control is visible. |
| [isWordWrapped](#iswordwrapped)() | Indicates whether the contents of the control automatically wrap at the end of a line. |
| [setAutoSize](../../asposecells.api/activexcontrol/#setautosize)(bool) | Indicates whether the control will automatically resize to display its entire contents. |
| [setAutoTab](#setautotab)(bool) | Indicates whether the focus will automatically move to the next control when the user enters the maximum number of characters. |
| [setAutoWordSelected](#setautowordselected)(bool) | Specifies the basic unit used to extend a selection. True specifies that the basic unit is a single character. false specifies that the basic unit is a whole word. |
| [setBackOleColor](../../asposecells.api/activexcontrolbase/#setbackolecolor)(int) | Sets the ole color of the background. |
| [setBorderOleColor](#setborderolecolor)(int) | Sets the ole color of the background. |
| [setBorderStyle](#setborderstyle)(int) | Sets the type of border used by the control. See ControlBorderType |
| [setDragBehaviorEnabled](#setdragbehaviorenabled)(bool) | Indicates whether dragging and dropping is enabled for the control. |
| [setDropButtonStyle](#setdropbuttonstyle)(int) | Specifies the symbol displayed on the drop button See DropButtonStyle |
| [setEditable](#seteditable)(bool) | Indicates whether the user can type into the control. |
| [setEnabled](../../asposecells.api/activexcontrol/#setenabled)(bool) | Indicates whether the control can receive the focus and respond to user-generated events. |
| [setEnterFieldBehavior](#setenterfieldbehavior)(bool) | Specifies selection behavior when entering the control. True specifies that the selection remains unchanged from last time the control was active. False specifies that all the text in the control will be selected when entering the control. |
| [setEnterKeyBehavior](#setenterkeybehavior)(bool) | Specifies the behavior of the ENTER key. True specifies that pressing ENTER will create a new line. False specifies that pressing ENTER will move the focus to the next object in the tab order. |
| [setForeOleColor](../../asposecells.api/activexcontrolbase/#setforeolecolor)(int) | Sets the ole color of the foreground. |
| [setHeight](../../asposecells.api/activexcontrolbase/#setheight)(float) | Sets the height of the control in unit of points. |
| [setHideSelection](#sethideselection)(bool) | Indicates whether selected text in the control appears highlighted when the control does not have focus. |
| [setIMEMode](../../asposecells.api/activexcontrol/#setimemode)(int) | Sets the default run-time mode of the Input Method Editor for the control as it receives focus. See InputMethodEditorMode |
| [setIntegralHeight](#setintegralheight)(bool) | Indicates whether the control will only show complete lines of text without showing any partial lines. |
| [setLinkedCell](../../asposecells.api/activexcontrolbase/#setlinkedcell)(str) | Sets the linked cell. |
| [setListFillRange](../../asposecells.api/activexcontrolbase/#setlistfillrange)(str) | Sets the list fill range. |
| [setLocked](../../asposecells.api/activexcontrol/#setlocked)(bool) | Indicates whether data in the control is locked for editing. |
| [setMaxLength](#setmaxlength)(int) | Sets the maximum number of characters |
| [setMouseIcon](../../asposecells.api/activexcontrolbase/#setmouseicon)(list[int]) | Sets a custom icon to display as the mouse pointer for the control. |
| [setMousePointer](../../asposecells.api/activexcontrolbase/#setmousepointer)(int) | Sets the type of icon displayed as the mouse pointer for the control. See ControlMousePointerType |
| [setMultiLine](#setmultiline)(bool) | Indicates whether the control can display more than one line of text. |
| [setPasswordChar](#setpasswordchar)(str) | Sets a character to be displayed in place of the characters entered. |
| [setScrollBars](#setscrollbars)(int) | Indicates specifies whether the control has vertical scroll bars, horizontal scroll bars, both, or neither. See ControlScrollBarType |
| [setShadow](../../asposecells.api/activexcontrolbase/#setshadow)(bool) | Indicates whether to show a shadow. |
| [setShowDropButtonTypeWhen](#setshowdropbuttontypewhen)(int) | Specifies the symbol displayed on the drop button See ShowDropButtonType |
| [setSpecialEffect](#setspecialeffect)(int) | Sets the special effect of the control. See ControlSpecialEffectType |
| [setTabKeyBehavior](#settabkeybehavior)(bool) | Indicates whether tab characters are allowed in the text of the control. |
| [setText](#settext)(str) | Sets text of the control. |
| [setTextAlign](../../asposecells.api/activexcontrol/#settextalign)(int) | Represents how to align the text used by the control. See TextAlignmentType |
| [setTransparent](../../asposecells.api/activexcontrol/#settransparent)(bool) | Indicates whether the control is transparent. |
| [setVisible](../../asposecells.api/activexcontrolbase/#setvisible)(bool) | Indicates whether this control is visible. |
| [setWidth](../../asposecells.api/activexcontrolbase/#setwidth)(float) | Sets the width of the control in unit of points. |
| [setWordWrapped](#setwordwrapped)(bool) | Indicates whether the contents of the control automatically wrap at the end of a line. |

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

### getDropButtonStyle() {#getdropbuttonstyle}

Specifies the symbol displayed on the drop button See DropButtonStyle

```python
def getDropButtonStyle(self) -> int
```

**Returns:** int

### getEnterFieldBehavior() {#getenterfieldbehavior}

Specifies selection behavior when entering the control. True specifies that the selection remains unchanged from last time the control was active. False specifies that all the text in the control will be selected when entering the control.

```python
def getEnterFieldBehavior(self) -> bool
```

**Returns:** bool

### getEnterKeyBehavior() {#getenterkeybehavior}

Specifies the behavior of the ENTER key. True specifies that pressing ENTER will create a new line. False specifies that pressing ENTER will move the focus to the next object in the tab order.

```python
def getEnterKeyBehavior(self) -> bool
```

**Returns:** bool

### getHideSelection() {#gethideselection}

Indicates whether selected text in the control appears highlighted when the control does not have focus.

```python
def getHideSelection(self) -> bool
```

**Returns:** bool

### getIntegralHeight() {#getintegralheight}

Indicates whether the control will only show complete lines of text without showing any partial lines.

```python
def getIntegralHeight(self) -> bool
```

**Returns:** bool

### getMaxLength() {#getmaxlength}

Gets the maximum number of characters

```python
def getMaxLength(self) -> int
```

**Returns:** int

### getPasswordChar() {#getpasswordchar}

Gets a character to be displayed in place of the characters entered.

```python
def getPasswordChar(self) -> str
```

**Returns:** str

### getScrollBars() {#getscrollbars}

Indicates specifies whether the control has vertical scroll bars, horizontal scroll bars, both, or neither. See ControlScrollBarType

```python
def getScrollBars(self) -> int
```

**Returns:** int

### getShowDropButtonTypeWhen() {#getshowdropbuttontypewhen}

Specifies the symbol displayed on the drop button See ShowDropButtonType

```python
def getShowDropButtonTypeWhen(self) -> int
```

**Returns:** int

### getSpecialEffect() {#getspecialeffect}

Gets the special effect of the control. See ControlSpecialEffectType

```python
def getSpecialEffect(self) -> int
```

**Returns:** int

### getTabKeyBehavior() {#gettabkeybehavior}

Indicates whether tab characters are allowed in the text of the control.

```python
def getTabKeyBehavior(self) -> bool
```

**Returns:** bool

### getText() {#gettext}

Gets text of the control.

```python
def getText(self) -> str
```

**Returns:** str

### getType() {#gettype}

Gets the type of the ActiveX control. See ControlType

```python
def getType(self) -> int
```

**Returns:** int

### isAutoTab() {#isautotab}

Indicates whether the focus will automatically move to the next control when the user enters the maximum number of characters.

```python
def isAutoTab(self) -> bool
```

**Returns:** bool

### isAutoWordSelected() {#isautowordselected}

Specifies the basic unit used to extend a selection. True specifies that the basic unit is a single character. false specifies that the basic unit is a whole word.

```python
def isAutoWordSelected(self) -> bool
```

**Returns:** bool

### isDragBehaviorEnabled() {#isdragbehaviorenabled}

Indicates whether dragging and dropping is enabled for the control.

```python
def isDragBehaviorEnabled(self) -> bool
```

**Returns:** bool

### isEditable() {#iseditable}

Indicates whether the user can type into the control.

```python
def isEditable(self) -> bool
```

**Returns:** bool

### isMultiLine() {#ismultiline}

Indicates whether the control can display more than one line of text.

```python
def isMultiLine(self) -> bool
```

**Returns:** bool

### isWordWrapped() {#iswordwrapped}

Indicates whether the contents of the control automatically wrap at the end of a line.

```python
def isWordWrapped(self) -> bool
```

**Returns:** bool

### setAutoTab(bool) {#setautotab}

Indicates whether the focus will automatically move to the next control when the user enters the maximum number of characters.

```python
def setAutoTab(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setAutoWordSelected(bool) {#setautowordselected}

Specifies the basic unit used to extend a selection. True specifies that the basic unit is a single character. false specifies that the basic unit is a whole word.

```python
def setAutoWordSelected(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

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

### setDragBehaviorEnabled(bool) {#setdragbehaviorenabled}

Indicates whether dragging and dropping is enabled for the control.

```python
def setDragBehaviorEnabled(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setDropButtonStyle(int) {#setdropbuttonstyle}

Specifies the symbol displayed on the drop button See DropButtonStyle

```python
def setDropButtonStyle(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setEditable(bool) {#seteditable}

Indicates whether the user can type into the control.

```python
def setEditable(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setEnterFieldBehavior(bool) {#setenterfieldbehavior}

Specifies selection behavior when entering the control. True specifies that the selection remains unchanged from last time the control was active. False specifies that all the text in the control will be selected when entering the control.

```python
def setEnterFieldBehavior(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setEnterKeyBehavior(bool) {#setenterkeybehavior}

Specifies the behavior of the ENTER key. True specifies that pressing ENTER will create a new line. False specifies that pressing ENTER will move the focus to the next object in the tab order.

```python
def setEnterKeyBehavior(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setHideSelection(bool) {#sethideselection}

Indicates whether selected text in the control appears highlighted when the control does not have focus.

```python
def setHideSelection(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setIntegralHeight(bool) {#setintegralheight}

Indicates whether the control will only show complete lines of text without showing any partial lines.

```python
def setIntegralHeight(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setMaxLength(int) {#setmaxlength}

Sets the maximum number of characters

```python
def setMaxLength(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setMultiLine(bool) {#setmultiline}

Indicates whether the control can display more than one line of text.

```python
def setMultiLine(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setPasswordChar(str) {#setpasswordchar}

Sets a character to be displayed in place of the characters entered.

```python
def setPasswordChar(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setScrollBars(int) {#setscrollbars}

Indicates specifies whether the control has vertical scroll bars, horizontal scroll bars, both, or neither. See ControlScrollBarType

```python
def setScrollBars(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setShowDropButtonTypeWhen(int) {#setshowdropbuttontypewhen}

Specifies the symbol displayed on the drop button See ShowDropButtonType

```python
def setShowDropButtonTypeWhen(self, value : int) -> None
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

### setTabKeyBehavior(bool) {#settabkeybehavior}

Indicates whether tab characters are allowed in the text of the control.

```python
def setTabKeyBehavior(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setText(str) {#settext}

Sets text of the control.

```python
def setText(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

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

