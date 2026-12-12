---
title: "Style Class"
linktitle: "Style"
articleTitle: "Style"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.Style class. Represents display style of excel document,such as font,color,alignment,border,etc. The Style object contains all style attribut..."
type: docs
weight: 7060
url: "/python-java/asposecells.api/style/"
keywords: "Style, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## Style class

Represents display style of excel document,such as font,color,alignment,border,etc. The Style object contains all style attributes (font, number format, alignment, and so on) as properties.

```python
class Style
```

## Constructors

| Name | Description |
| --- | --- |
| [Style](#constructor)() | Initializes a new instance of the Style class. |

## Methods

| Name | Description |
| --- | --- |
| [copy](#copy)(Style) | Copies data from another style object |
| [equals](#equals)(Any) | Determines whether two Style instances are equal. |
| [getBackgroundArgbColor](#getbackgroundargbcolor)() | Gets the background color with a 32-bit ARGB value. |
| [getBackgroundColor](#getbackgroundcolor)() | Gets a style's background color. |
| [getBackgroundThemeColor](#getbackgroundthemecolor)() | Gets the background theme color. |
| [getBorders](#getborders)() | Gets the BorderCollection of the style. |
| [getBottomBorder](#getbottomborder)() | Gets the bottom border. |
| [getCultureCustom](#getculturecustom)() | Gets the culture-dependent pattern string for number format. If no number format has been set for this object, null will be returned. If number format is builtin, the pattern string corresponding to the builtin number will be returned. |
| [getCustom](#getcustom)() | Represents the custom number format string of this style object. If the custom number format is not set(For example, the number format is builtin), "" will be returned. |
| [getFont](#getfont)() | Gets a Style.getFont() object. |
| [getForegroundArgbColor](#getforegroundargbcolor)() | Gets the foreground color with a 32-bit ARGB value. |
| [getForegroundColor](#getforegroundcolor)() | Gets a style's foreground color. |
| [getForegroundThemeColor](#getforegroundthemecolor)() | Gets the foreground theme color. |
| [getHorizontalAlignment](#gethorizontalalignment)() | Gets the horizontal alignment type of the text in a cell. See TextAlignmentType |
| [getIndentLevel](#getindentlevel)() | Represents the indent level for the cell or range. Can only be an integer from 0 to 250. |
| [getInvariantCustom](#getinvariantcustom)() | Gets the culture-independent pattern string for number format. If no number format has been set for this object, null will be returned. If number format is builtin, the pattern string corresponding to the builtin number will be returned. |
| [getLeftBorder](#getleftborder)() | Gets the left border. |
| [getName](#getname)() | Gets the name of the style. |
| [getNumber](#getnumber)() | Gets the display format of numbers and dates. The formatting patterns are different for different regions. |
| [getParentStyle](#getparentstyle)() | Gets the parent style of this style. |
| [getPattern](#getpattern)() | Gets the cell background pattern type. See BackgroundType |
| [getQuotePrefix](#getquoteprefix)() | Indicates whether the cell's value starts with single quote mark. |
| [getRightBorder](#getrightborder)() | Gets the right border. |
| [getRotationAngle](#getrotationangle)() | Represents text rotation angle. |
| [getShrinkToFit](#getshrinktofit)() | Represents if text automatically shrinks to fit in the available column width. |
| [getTextDirection](#gettextdirection)() | Represents text reading order. See TextDirectionType |
| [getTopBorder](#gettopborder)() | Gets the top border. |
| [getTwoColorGradient](#gettwocolorgradient)() | :deprecated: Use Style.GetTwoColorGradientSetting() method instead. |
| [getTwoColorGradientSetting](#gettwocolorgradientsetting)() | Get the two-color gradient setting. |
| [getVerticalAlignment](#getverticalalignment)() | Gets the vertical alignment type of the text in a cell. See TextAlignmentType |
| [hasBorders](#hasborders)() | Checks whether there are borders have been set for the style. |
| [hashCode](#hashcode)() | Serves as a hash function for a Style object. |
| [isAlignmentApplied](#isalignmentapplied)() | Indicate whether the alignment formatting should be applied. |
| [isBorderApplied](#isborderapplied)() | Indicate whether the border formatting should be applied. |
| [isCheckBox](#ischeckbox)() | Indicates whether it's a style of check box |
| [isDateTime](#isdatetime)() | Indicates whether the number format is a date format. |
| [isFillApplied](#isfillapplied)() | Indicate whether the fill formatting should be applied. |
| [isFontApplied](#isfontapplied)() | Indicate whether the font formatting should be applied. |
| [isFormulaHidden](#isformulahidden)() | Represents if the formula will be hidden when the worksheet is protected. |
| [isGradient](#isgradient)() | Indicates whether the cell shading is a gradient pattern. |
| [isJustifyDistributed](#isjustifydistributed)() | Indicates if the cells justified or distributed alignment should be used on the last line of text. |
| [isLocked](#islocked)() | Gets a value indicating whether a cell can be modified or not. |
| [isModified](#ismodified)(int) | Checks whether the specified properties of the style have been modified. Used for style of ConditionalFormattings to check whether the specified properties of this style should be used when applying the ConditionalFormattings on a cell. |
| [isNumberFormatApplied](#isnumberformatapplied)() | Indicate whether the number formatting should be applied. |
| [isPercent](#ispercent)() | Indicates whether the number format is a percent format. |
| [isProtectionApplied](#isprotectionapplied)() | Indicate whether the protection formatting should be applied. |
| [isTextWrapped](#istextwrapped)() | Gets a value indicating whether the text within a cell is wrapped. |
| [setAlignmentApplied](#setalignmentapplied)(bool) | Indicate whether the alignment formatting should be applied. |
| [setBackgroundArgbColor](#setbackgroundargbcolor)(int) | Sets the background color with a 32-bit ARGB value. |
| [setBackgroundColor](#setbackgroundcolor)(Color) | Sets a style's background color. |
| [setBackgroundThemeColor](#setbackgroundthemecolor)(ThemeColor) | Sets the background theme color. |
| [setBorder](#setborder)(int, int, Color) | Sets the borders of the style. |
| [setBorder](#setborder_1)(int, int, CellsColor) | Sets the borders of the style. |
| [setBorderApplied](#setborderapplied)(bool) | Indicate whether the border formatting should be applied. |
| [setCheckBox](#setcheckbox)(bool) | Indicates whether it's a style of check box |
| [setCultureCustom](#setculturecustom)(str) | Sets the culture-dependent pattern string for number format. If no number format has been set for this object, null will be returned. If number format is builtin, the pattern string corresponding to the builtin number will be returned. |
| [setCustom](#setcustom)(str, bool) | Sets the Custom number format string of a cell. |
| [setCustom](#setcustom_1)(str) | Represents the custom number format string of this style object. If the custom number format is not set(For example, the number format is builtin), "" will be returned. |
| [setFillApplied](#setfillapplied)(bool) | Indicate whether the fill formatting should be applied. |
| [setFontApplied](#setfontapplied)(bool) | Indicate whether the font formatting should be applied. |
| [setForegroundArgbColor](#setforegroundargbcolor)(int) | Sets the foreground color with a 32-bit ARGB value. |
| [setForegroundColor](#setforegroundcolor)(Color) | Sets a style's foreground color. |
| [setForegroundThemeColor](#setforegroundthemecolor)(ThemeColor) | Sets the foreground theme color. |
| [setFormulaHidden](#setformulahidden)(bool) | Represents if the formula will be hidden when the worksheet is protected. |
| [setGradient](#setgradient)(bool) | Indicates whether the cell shading is a gradient pattern. |
| [setHorizontalAlignment](#sethorizontalalignment)(int) | Sets the horizontal alignment type of the text in a cell. See TextAlignmentType |
| [setIndentLevel](#setindentlevel)(int) | Represents the indent level for the cell or range. Can only be an integer from 0 to 250. |
| [setJustifyDistributed](#setjustifydistributed)(bool) | Indicates if the cells justified or distributed alignment should be used on the last line of text. |
| [setLocked](#setlocked)(bool) | Sets a value indicating whether a cell can be modified or not. |
| [setName](#setname)(str) | Sets the name of the style. |
| [setNumber](#setnumber)(int) | Sets the display format of numbers and dates. The formatting patterns are different for different regions. |
| [setNumberFormatApplied](#setnumberformatapplied)(bool) | Indicate whether the number formatting should be applied. |
| [setOutlineBorders](#setoutlineborders)(int, Color) | Set the outline borders |
| [setOutlineBorders](#setoutlineborders_1)(int, CellsColor) | Set the outline borders |
| [setPattern](#setpattern)(int) | Sets the cell background pattern type. See BackgroundType |
| [setPatternColor](#setpatterncolor)(int, Color, Color) | Sets the background color. |
| [setProtectionApplied](#setprotectionapplied)(bool) | Indicate whether the protection formatting should be applied. |
| [setQuotePrefix](#setquoteprefix)(bool) | Indicates whether the cell's value starts with single quote mark. |
| [setRotationAngle](#setrotationangle)(int) | Represents text rotation angle. |
| [setShrinkToFit](#setshrinktofit)(bool) | Represents if text automatically shrinks to fit in the available column width. |
| [setTextDirection](#settextdirection)(int) | Represents text reading order. See TextDirectionType |
| [setTextWrapped](#settextwrapped)(bool) | Sets a value indicating whether the text within a cell is wrapped. |
| [setTwoColorGradient](#settwocolorgradient)(Color, Color, int, int) | Sets the specified fill to a two-color gradient. |
| [setVerticalAlignment](#setverticalalignment)(int) | Sets the vertical alignment type of the text in a cell. See TextAlignmentType |
| [toJson](#tojson)() | Convert Style to JSON struct data. |
| [update](#update)() | Apply the named style to the styles of the cells which use this named style. It works like clicking the "ok" button after you finished modifying the style. Only applies for named style. |

### Style() {#constructor}

Initializes a new instance of the Style class.

### copy(Style) {#copy}

Copies data from another style object

```python
def copy(self, style : Style) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| style | Style | Source Style object |

**Returns:** None

### equals(Any) {#equals}

Determines whether two Style instances are equal.

```python
def equals(self, obj : Any) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj | Any | The Style object to compare with the current Style object. |

**Returns:** true if the specified Object is equal to the current Object; otherwise, false.

### getBackgroundArgbColor() {#getbackgroundargbcolor}

Gets the background color with a 32-bit ARGB value.

```python
def getBackgroundArgbColor(self) -> int
```

**Returns:** int

### getBackgroundColor() {#getbackgroundcolor}

Gets a style's background color.

```python
def getBackgroundColor(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getBackgroundThemeColor() {#getbackgroundthemecolor}

Gets the background theme color.

```python
def getBackgroundThemeColor(self) -> ThemeColor
```

**Returns:** [ThemeColor](../../../asposecells.api/themecolor/)

### getBorders() {#getborders}

Gets the BorderCollection of the style.

```python
def getBorders(self) -> BorderCollection
```

**Returns:** [BorderCollection](../../../asposecells.api/bordercollection/)

### getBottomBorder() {#getbottomborder}

Gets the bottom border.

```python
def getBottomBorder(self) -> Border
```

**Returns:** [Border](../../../asposecells.api/border/)

### getCultureCustom() {#getculturecustom}

Gets the culture-dependent pattern string for number format. If no number format has been set for this object, null will be returned. If number format is builtin, the pattern string corresponding to the builtin number will be returned.

```python
def getCultureCustom(self) -> str
```

**Returns:** str

### getCustom() {#getcustom}

Represents the custom number format string of this style object. If the custom number format is not set(For example, the number format is builtin), "" will be returned.

```python
def getCustom(self) -> str
```

**Returns:** str

### getFont() {#getfont}

Gets a Style.getFont() object.

```python
def getFont(self) -> Font
```

**Returns:** [Font](../../../asposecells.api/font/)

### getForegroundArgbColor() {#getforegroundargbcolor}

Gets the foreground color with a 32-bit ARGB value.

```python
def getForegroundArgbColor(self) -> int
```

**Returns:** int

### getForegroundColor() {#getforegroundcolor}

Gets a style's foreground color.

```python
def getForegroundColor(self) -> Color
```

**Returns:** [Color](../../../asposecells.api/color/)

### getForegroundThemeColor() {#getforegroundthemecolor}

Gets the foreground theme color.

```python
def getForegroundThemeColor(self) -> ThemeColor
```

**Returns:** [ThemeColor](../../../asposecells.api/themecolor/)

### getHorizontalAlignment() {#gethorizontalalignment}

Gets the horizontal alignment type of the text in a cell. See TextAlignmentType

```python
def getHorizontalAlignment(self) -> int
```

**Returns:** int

### getIndentLevel() {#getindentlevel}

Represents the indent level for the cell or range. Can only be an integer from 0 to 250.

```python
def getIndentLevel(self) -> int
```

**Returns:** int

### getInvariantCustom() {#getinvariantcustom}

Gets the culture-independent pattern string for number format. If no number format has been set for this object, null will be returned. If number format is builtin, the pattern string corresponding to the builtin number will be returned.

```python
def getInvariantCustom(self) -> str
```

**Returns:** str

### getLeftBorder() {#getleftborder}

Gets the left border.

```python
def getLeftBorder(self) -> Border
```

**Returns:** [Border](../../../asposecells.api/border/)

### getName() {#getname}

Gets the name of the style.

```python
def getName(self) -> str
```

**Returns:** str

### getNumber() {#getnumber}

Gets the display format of numbers and dates. The formatting patterns are different for different regions.

```python
def getNumber(self) -> int
```

**Returns:** int

### getParentStyle() {#getparentstyle}

Gets the parent style of this style.

```python
def getParentStyle(self) -> Style
```

**Returns:** [Style](../../../asposecells.api/style/)

### getPattern() {#getpattern}

Gets the cell background pattern type. See BackgroundType

```python
def getPattern(self) -> int
```

**Returns:** int

### getQuotePrefix() {#getquoteprefix}

Indicates whether the cell's value starts with single quote mark.

```python
def getQuotePrefix(self) -> bool
```

**Returns:** bool

### getRightBorder() {#getrightborder}

Gets the right border.

```python
def getRightBorder(self) -> Border
```

**Returns:** [Border](../../../asposecells.api/border/)

### getRotationAngle() {#getrotationangle}

Represents text rotation angle.

```python
def getRotationAngle(self) -> int
```

**Returns:** int

### getShrinkToFit() {#getshrinktofit}

Represents if text automatically shrinks to fit in the available column width.

```python
def getShrinkToFit(self) -> bool
```

**Returns:** bool

### getTextDirection() {#gettextdirection}

Represents text reading order. See TextDirectionType

```python
def getTextDirection(self) -> int
```

**Returns:** int

### getTopBorder() {#gettopborder}

Gets the top border.

```python
def getTopBorder(self) -> Border
```

**Returns:** [Border](../../../asposecells.api/border/)

### getTwoColorGradient() {#gettwocolorgradient}

:deprecated: Use Style.GetTwoColorGradientSetting() method instead.

```python
def getTwoColorGradient(self) -> list[Any]
```

**Returns:** list[Any]

### getTwoColorGradientSetting() {#gettwocolorgradientsetting}

Get the two-color gradient setting.

```python
def getTwoColorGradientSetting(self) -> TwoColorGradient
```

**Returns:** [TwoColorGradient](../../../asposecells.api/twocolorgradient/)

### getVerticalAlignment() {#getverticalalignment}

Gets the vertical alignment type of the text in a cell. See TextAlignmentType

```python
def getVerticalAlignment(self) -> int
```

**Returns:** int

### hasBorders() {#hasborders}

Checks whether there are borders have been set for the style.

```python
def hasBorders(self) -> bool
```

**Returns:** bool

### hashCode() {#hashcode}

Serves as a hash function for a Style object.

```python
def hashCode(self) -> int
```

**Returns:** int

### isAlignmentApplied() {#isalignmentapplied}

Indicate whether the alignment formatting should be applied.

```python
def isAlignmentApplied(self) -> bool
```

**Returns:** bool

### isBorderApplied() {#isborderapplied}

Indicate whether the border formatting should be applied.

```python
def isBorderApplied(self) -> bool
```

**Returns:** bool

### isCheckBox() {#ischeckbox}

Indicates whether it's a style of check box

```python
def isCheckBox(self) -> bool
```

**Returns:** bool

### isDateTime() {#isdatetime}

Indicates whether the number format is a date format.

```python
def isDateTime(self) -> bool
```

**Returns:** bool

### isFillApplied() {#isfillapplied}

Indicate whether the fill formatting should be applied.

```python
def isFillApplied(self) -> bool
```

**Returns:** bool

### isFontApplied() {#isfontapplied}

Indicate whether the font formatting should be applied.

```python
def isFontApplied(self) -> bool
```

**Returns:** bool

### isFormulaHidden() {#isformulahidden}

Represents if the formula will be hidden when the worksheet is protected.

```python
def isFormulaHidden(self) -> bool
```

**Returns:** bool

### isGradient() {#isgradient}

Indicates whether the cell shading is a gradient pattern.

```python
def isGradient(self) -> bool
```

**Returns:** bool

### isJustifyDistributed() {#isjustifydistributed}

Indicates if the cells justified or distributed alignment should be used on the last line of text.

```python
def isJustifyDistributed(self) -> bool
```

**Returns:** bool

### isLocked() {#islocked}

Gets a value indicating whether a cell can be modified or not.

```python
def isLocked(self) -> bool
```

**Returns:** bool

### isModified(int) {#ismodified}

Checks whether the specified properties of the style have been modified. Used for style of ConditionalFormattings to check whether the specified properties of this style should be used when applying the ConditionalFormattings on a cell.

```python
def isModified(self, modifyFlag : int) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| modifyFlag | int | StyleModifyFlag. Style modified flags |

**Returns:** true if the specified properties have been modified

### isNumberFormatApplied() {#isnumberformatapplied}

Indicate whether the number formatting should be applied.

```python
def isNumberFormatApplied(self) -> bool
```

**Returns:** bool

### isPercent() {#ispercent}

Indicates whether the number format is a percent format.

```python
def isPercent(self) -> bool
```

**Returns:** bool

### isProtectionApplied() {#isprotectionapplied}

Indicate whether the protection formatting should be applied.

```python
def isProtectionApplied(self) -> bool
```

**Returns:** bool

### isTextWrapped() {#istextwrapped}

Gets a value indicating whether the text within a cell is wrapped.

```python
def isTextWrapped(self) -> bool
```

**Returns:** bool

### setAlignmentApplied(bool) {#setalignmentapplied}

Indicate whether the alignment formatting should be applied.

```python
def setAlignmentApplied(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setBackgroundArgbColor(int) {#setbackgroundargbcolor}

Sets the background color with a 32-bit ARGB value.

```python
def setBackgroundArgbColor(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setBackgroundColor(Color) {#setbackgroundcolor}

Sets a style's background color.

```python
def setBackgroundColor(self, value : Color) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Color |  |

**Returns:** None

### setBackgroundThemeColor(ThemeColor) {#setbackgroundthemecolor}

Sets the background theme color.

```python
def setBackgroundThemeColor(self, value : ThemeColor) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | ThemeColor |  |

**Returns:** None

### setBorder(int, int, Color) {#setborder}

Sets the borders of the style.

```python
def setBorder(self, borderType : int, borderStyle : int, borderColor : Color) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| borderType | int | BorderType. The border(s) to be set, can be combination of BorderType. |
| borderStyle | int | CellBorderType. The style of the border. |
| borderColor | Color | The color of the border. |

**Returns:** Whether current border settings have been changed.

### setBorder(int, int, CellsColor) {#setborder_1}

Sets the borders of the style.

```python
def setBorder(self, borderType : int, borderStyle : int, borderColor : CellsColor) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| borderType | int | BorderType. The border(s) to be set, can be combination of BorderType. |
| borderStyle | int | CellBorderType. The style of the border. |
| borderColor | CellsColor | The color of the border. |

**Returns:** Whether current border settings have been changed.

### setBorderApplied(bool) {#setborderapplied}

Indicate whether the border formatting should be applied.

```python
def setBorderApplied(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setCheckBox(bool) {#setcheckbox}

Indicates whether it's a style of check box

```python
def setCheckBox(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setCultureCustom(str) {#setculturecustom}

Sets the culture-dependent pattern string for number format. If no number format has been set for this object, null will be returned. If number format is builtin, the pattern string corresponding to the builtin number will be returned.

```python
def setCultureCustom(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setCustom(str, bool) {#setcustom}

Sets the Custom number format string of a cell.

```python
def setCustom(self, custom : str, builtinPreference : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| custom | str | Custom number format string, should be InvariantCulture pattern. |
| builtinPreference | bool | If given Custom number format string matches one of the built-in number formats |

**Returns:** None

### setCustom(str) {#setcustom_1}

Represents the custom number format string of this style object. If the custom number format is not set(For example, the number format is builtin), "" will be returned.

```python
def setCustom(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setFillApplied(bool) {#setfillapplied}

Indicate whether the fill formatting should be applied.

```python
def setFillApplied(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setFontApplied(bool) {#setfontapplied}

Indicate whether the font formatting should be applied.

```python
def setFontApplied(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setForegroundArgbColor(int) {#setforegroundargbcolor}

Sets the foreground color with a 32-bit ARGB value.

```python
def setForegroundArgbColor(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setForegroundColor(Color) {#setforegroundcolor}

Sets a style's foreground color.

```python
def setForegroundColor(self, value : Color) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Color |  |

**Returns:** None

### setForegroundThemeColor(ThemeColor) {#setforegroundthemecolor}

Sets the foreground theme color.

```python
def setForegroundThemeColor(self, value : ThemeColor) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | ThemeColor |  |

**Returns:** None

### setFormulaHidden(bool) {#setformulahidden}

Represents if the formula will be hidden when the worksheet is protected.

```python
def setFormulaHidden(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setGradient(bool) {#setgradient}

Indicates whether the cell shading is a gradient pattern.

```python
def setGradient(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setHorizontalAlignment(int) {#sethorizontalalignment}

Sets the horizontal alignment type of the text in a cell. See TextAlignmentType

```python
def setHorizontalAlignment(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setIndentLevel(int) {#setindentlevel}

Represents the indent level for the cell or range. Can only be an integer from 0 to 250.

```python
def setIndentLevel(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setJustifyDistributed(bool) {#setjustifydistributed}

Indicates if the cells justified or distributed alignment should be used on the last line of text.

```python
def setJustifyDistributed(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setLocked(bool) {#setlocked}

Sets a value indicating whether a cell can be modified or not.

```python
def setLocked(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setName(str) {#setname}

Sets the name of the style.

```python
def setName(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setNumber(int) {#setnumber}

Sets the display format of numbers and dates. The formatting patterns are different for different regions.

```python
def setNumber(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setNumberFormatApplied(bool) {#setnumberformatapplied}

Indicate whether the number formatting should be applied.

```python
def setNumberFormatApplied(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setOutlineBorders(int, Color) {#setoutlineborders}

Set the outline borders

```python
def setOutlineBorders(self, borderStyle : int, borderColor : Color) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| borderStyle | int | CellBorderType. The type of borders. |
| borderColor | Color | The color of the borders |

**Returns:** None

### setOutlineBorders(int, CellsColor) {#setoutlineborders_1}

Set the outline borders

```python
def setOutlineBorders(self, borderStyle : int, borderColor : CellsColor) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| borderStyle | int | CellBorderType. The type of borders. |
| borderColor | CellsColor | The color of the borders |

**Returns:** None

### setPattern(int) {#setpattern}

Sets the cell background pattern type. See BackgroundType

```python
def setPattern(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setPatternColor(int, Color, Color) {#setpatterncolor}

Sets the background color.

```python
def setPatternColor(self, pattern : int, color1 : Color, color2 : Color) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| pattern | int | BackgroundType. The pattern. |
| color1 | Color | The foreground color. |
| color2 | Color | The background color. Only works when pattern is not BackgroundType.None and BackgroundType.Solid. |

**Returns:** None

### setProtectionApplied(bool) {#setprotectionapplied}

Indicate whether the protection formatting should be applied.

```python
def setProtectionApplied(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setQuotePrefix(bool) {#setquoteprefix}

Indicates whether the cell's value starts with single quote mark.

```python
def setQuotePrefix(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setRotationAngle(int) {#setrotationangle}

Represents text rotation angle.

```python
def setRotationAngle(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setShrinkToFit(bool) {#setshrinktofit}

Represents if text automatically shrinks to fit in the available column width.

```python
def setShrinkToFit(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setTextDirection(int) {#settextdirection}

Represents text reading order. See TextDirectionType

```python
def setTextDirection(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setTextWrapped(bool) {#settextwrapped}

Sets a value indicating whether the text within a cell is wrapped.

```python
def setTextWrapped(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setTwoColorGradient(Color, Color, int, int) {#settwocolorgradient}

Sets the specified fill to a two-color gradient.

```python
def setTwoColorGradient(self, color1 : Color, color2 : Color, gradientStyleType : int, variant : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| color1 | Color | One gradient color. |
| color2 | Color | Two gradient color. |
| gradientStyleType | int | GradientStyleType. Gradient shading style. |
| variant | int | The gradient variant. Can be a value from 1 through 4, corresponding to one of the four variants on the Gradient tab in the Fill Effects dialog box. If style is GradientStyle.FromCenter, the Variant argument can only be 1 or 2. |

**Returns:** None

### setVerticalAlignment(int) {#setverticalalignment}

Sets the vertical alignment type of the text in a cell. See TextAlignmentType

```python
def setVerticalAlignment(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### toJson() {#tojson}

Convert Style to JSON struct data.

```python
def toJson(self) -> str
```

**Returns:** str

### update() {#update}

Apply the named style to the styles of the cells which use this named style. It works like clicking the "ok" button after you finished modifying the style. Only applies for named style.

```python
def update(self) -> None
```

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

