---
title: "Shape Class"
linktitle: "Shape"
articleTitle: "Shape"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.Shape class. Represents the msodrawing object."
type: docs
weight: 6390
url: "/python-java/asposecells.api/shape/"
keywords: "Shape, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## Shape class

Represents the msodrawing object.

```python
class Shape
```

## Methods

| Name | Description |
| --- | --- |
| [addHyperlink](#addhyperlink)(str) | Adds a hyperlink to the shape. |
| [alignTopRightCorner](#aligntoprightcorner)(int, int) | Moves the picture to the top-right corner. |
| [calculateTextSize](#calculatetextsize)() | Recalculate the text area |
| [characters](#characters)(int, int) | Returns a Characters object that represents a range of characters within the text. |
| [fitToTextSize](#fittotextsize)() | Recalculate a text area suitable for displaying all text content. |
| [formatCharacters](#formatcharacters)(int, int, Font, StyleFlag) | Formats some characters with the font setting. |
| [getActiveXControl](#getactivexcontrol)() | Gets the ActiveX control. |
| [getActualBox](#getactualbox)() | Get the actual position and size of the shape (after applying rotation, flip, etc.) |
| [getActualLowerRightRow](#getactuallowerrightrow)() | Get the actual bottom row. |
| [getAlternativeText](#getalternativetext)() | Returns or sets the descriptive (alternative) text string of the Shape object. |
| [getAnchorType](#getanchortype)() | Gets the type of the shape anchor placeholder. See ShapeAnchorType |
| [getAutoShapeType](#getautoshapetype)() | Gets the auto shape type. See AutoShapeType |
| [getBottom](#getbottom)() | Represents the width of the shape's vertical offset from its lower bottom corner row, in unit of pixels. |
| [getCharacters](#getcharacters)() | :deprecated: Use Shape.GetRichFormattings() instead. |
| [getConnectionPoints](#getconnectionpoints)() | Get the connection points |
| [getControlData](#getcontroldata)() | Gets the data of control. |
| [getCreateId](#getcreateid)() | Gets create id for this shape. |
| [getFill](#getfill)() | Returns a Shape.getFillFormat() object that contains fill formatting properties for the specified shape. |
| [getFillFormat](#getfillformat)() | :deprecated: Use Shape.Fill property instead. |
| [getFont](#getfont)() | Represents the font of shape. |
| [getFormatPicture](#getformatpicture)() | Gets the options of the picture format. |
| [getGeometry](#getgeometry)() | Gets the geometry |
| [getGlow](#getglow)() | Represents a GlowEffect object that specifies glow effect for the chart element or shape. |
| [getGroup](#getgroup)() | Gets the group shape which contains this shape. |
| [getHeight](#getheight)() | Represents the height of shape, in unit of pixel. |
| [getHeightCM](#getheightcm)() | Represents the height of the shape, in unit of centimeters. |
| [getHeightInShape](#getheightinshape)() | Represents the vertical offset of shape from the top border of the parent shape, in unit of 1/4000 of height of the parent shape.. |
| [getHeightInch](#getheightinch)() | Represents the height of the shape, in unit of inches. |
| [getHeightPt](#getheightpt)() | Represents the height of the shape, in unit of points. |
| [getHeightScale](#getheightscale)() | Gets the height scale,in unit of percent of the original picture height. If the shape is not picture ,the HeightScale property only returns 100; |
| [getHtmlText](#gethtmltext)() | Gets the html string which contains data and some formats in this textbox. |
| [getHyperlink](#gethyperlink)() | Gets the hyperlink of the shape. |
| [getId](#getid)() | Gets the identifier of this shape. |
| [getInputRange](#getinputrange)() | Gets the worksheet range used to fill the specified combo box. |
| [getInputRange](#getinputrange_1)(bool, bool) | Gets the range used to fill the control. |
| [getLeft](#getleft)() | Represents the horizontal offset of shape from its left column, in unit of pixels. |
| [getLeftCM](#getleftcm)() | Represents the horizontal offset of shape from its left column, in unit of centimeters. |
| [getLeftInShape](#getleftinshape)() | Represents the horizontal offset of shape from the left border of the parent shape, in unit of 1/4000 of width of the parent shape. |
| [getLeftInch](#getleftinch)() | Represents the horizontal offset of shape from its left column, in unit of inches. |
| [getLeftToCorner](#getlefttocorner)() | Gets the horizonal offset of shape from worksheet left border. |
| [getLine](#getline)() | Gets line style |
| [getLineFormat](#getlineformat)() | :deprecated: Use Shape.Line property instead. |
| [getLinkedCell](#getlinkedcell)() | Gets the worksheet range linked to the control's value. |
| [getLinkedCell](#getlinkedcell_1)(bool, bool) | Gets the range linked to the control's value. |
| [getLockedProperty](#getlockedproperty)(int) | Gets the value of locked property. |
| [getLowerDeltaX](#getlowerdeltax)() | Gets the shape's horizontal offset from its lower right corner column. |
| [getLowerDeltaY](#getlowerdeltay)() | Gets the shape's vertical offset from its lower right corner row. |
| [getLowerRightColumn](#getlowerrightcolumn)() | Represents lower right corner column index. |
| [getLowerRightRow](#getlowerrightrow)() | Represents lower right corner row index. |
| [getMacroName](#getmacroname)() | Gets the name of macro. |
| [getMsoDrawingType](#getmsodrawingtype)() | Gets drawing type. See MsoDrawingType |
| [getName](#getname)() | Gets the name of the shape. |
| [getPaths](#getpaths)() | Gets the paths of a custom geometric shape. |
| [getPlacement](#getplacement)() | Represents the way the drawing object is attached to the cells below it. The property controls the placement of an object on a worksheet. See PlacementType |
| [getReflection](#getreflection)() | Represents a ReflectionEffect object that specifies reflection effect for the chart element or shape. |
| [getRelativeToOriginalPictureSize](#getrelativetooriginalpicturesize)() | Indicates whether shape is relative to original picture size. |
| [getResultOfSmartArt](#getresultofsmartart)() | Converting smart art to grouped shapes. |
| [getRichFormattings](#getrichformattings)() | Returns all Characters objects that represents a range of characters within the text . |
| [getRight](#getright)() | Represents the width of the shape's horizontal offset from its lower right corner column, in unit of pixels. |
| [getRotationAngle](#getrotationangle)() | Gets the rotation of the shape. |
| [getShadowEffect](#getshadoweffect)() | Represents a ShadowEffect object that specifies shadow effect for the chart element or shape. |
| [getSoftEdges](#getsoftedges)() | Gets the radius of blur to apply to the edges, in unit of points. |
| [getSpid](#getspid)() | Specifies an optional string identifier that an application can use to identify the particular shape. |
| [getSpt](#getspt)() | Specifies an optional number that an application can use to associate the particular shape with a defined shape type. |
| [getText](#gettext)() | Gets the text of this shape. |
| [getTextBody](#gettextbody)() | Gets the setting of the shape's text. |
| [getTextBoxOptions](#gettextboxoptions)() | Gets the text information in the shape |
| [getTextDirection](#gettextdirection)() | Gets the direction of the text flow for this object. See TextDirectionType |
| [getTextEffect](#gettexteffect)() | Returns a TextEffectFormat object that contains text-effect formatting properties for the specified shape. Applies to Shape objects that represent WordArt. |
| [getTextHorizontalAlignment](#gettexthorizontalalignment)() | Gets the text horizontal alignment type of the shape. See TextAlignmentType |
| [getTextHorizontalOverflow](#gettexthorizontaloverflow)() | Gets the text horizontal overflow type of the shape which contains text. See TextOverflowType |
| [getTextOptions](#gettextoptions)() | Represents the text options of the shape. |
| [getTextOrientationType](#gettextorientationtype)() | Gets the text orientation type of the shape. See TextOrientationType |
| [getTextShapeType](#gettextshapetype)() | Gets the preset text shape type. See AutoShapeType |
| [getTextVerticalAlignment](#gettextverticalalignment)() | Gets the text vertical alignment type of the shape. See TextAlignmentType |
| [getTextVerticalOverflow](#gettextverticaloverflow)() | Gets the text vertical overflow type of the shape which contains text. See TextOverflowType |
| [getThreeDFormat](#getthreedformat)() | Gets 3d format of the shape. |
| [getTitle](#gettitle)() | Specifies the title (caption) of the current shape object. |
| [getTop](#gettop)() | Represents the vertical offset of shape from its top row, in unit of pixels. |
| [getTopCM](#gettopcm)() | Represents the vertical offset of shape from its top row, in unit of centimeters. |
| [getTopInShape](#gettopinshape)() | Represents the vertical offset of shape from the top border of the parent shape, in unit of 1/4000 of height of the parent shape. |
| [getTopInch](#gettopinch)() | Represents the vertical offset of shape from its top row, in unit of inches. |
| [getTopToCorner](#gettoptocorner)() | Gets the vertical offset of shape from worksheet top border, in unit of pixels. |
| [getType](#gettype)() | Gets the auto shape type. See AutoShapeType |
| [getUpperDeltaX](#getupperdeltax)() | Gets the shape's horizontal offset from its upper left corner column. |
| [getUpperDeltaY](#getupperdeltay)() | Gets the shape's vertical offset from its upper left corner row. |
| [getUpperLeftColumn](#getupperleftcolumn)() | Represents upper left corner column index. |
| [getUpperLeftRow](#getupperleftrow)() | Represents the top row index. |
| [getWidth](#getwidth)() | Represents the width of shape, in unit of pixels. |
| [getWidthCM](#getwidthcm)() | Represents the width of the shape, in unit of centimeters. |
| [getWidthInShape](#getwidthinshape)() | Represents the width of the shape, in unit of 1/4000 of the parent shape. |
| [getWidthInch](#getwidthinch)() | Represents the width of the shape, in unit of inch. |
| [getWidthPt](#getwidthpt)() | Represents the width of the shape, in unit of point. |
| [getWidthScale](#getwidthscale)() | Gets the width scale, in unit of percent of the original picture width. If the shape is not picture ,the WidthScale property only returns 100; |
| [getWorksheet](#getworksheet)() | Gets the Worksheet object which contains this shape. |
| [getX](#getx)() | Gets the horizontal offset of shape from worksheet left border,in unit of pixels. |
| [getY](#gety)() | Gets the vertical offset of shape from worksheet top border,in unit of pixels. |
| [getZOrderPosition](#getzorderposition)() | Returns the position of a shape in the z-order. |
| [hasLine](#hasline)() | Gets the line border of the shape is visible. |
| [isAspectRatioLocked](#isaspectratiolocked)() | True means that aspect ratio of the shape is locked. |
| [isDecorative](#isdecorative)() | Indicates whether the object is decorative. |
| [isEquation](#isequation)() | Indicates whether the shape only contains an equation. |
| [isFilled](#isfilled)() | Indicates whether the fill format is visible. |
| [isFlippedHorizontally](#isflippedhorizontally)() | Gets whether shape is horizontally flipped . |
| [isFlippedVertically](#isflippedvertically)() | Gets whether shape is vertically flipped . |
| [isGroup](#isgroup)() | Indicates whether this shape is a group shape. |
| [isHidden](#ishidden)() | Indicates whether the object is visible. |
| [isInGroup](#isingroup)() | Indicates whether the shape is grouped. |
| [isLockAspectRatio](#islockaspectratio)() | :deprecated: Use Shape.IsAspectRatioLocked property instead. |
| [isLocked](#islocked)() | True means the object can not be modified when the sheet is protected. Note that this value is meaningful only if the worksheet or objects in the worksheet are protected. |
| [isPrintable](#isprintable)() | Indicates whether the object is printable. If False, this shape will not be printed when printing. |
| [isRichText](#isrichtext)() | Whether or not the text is rich text. |
| [isSameSetting](#issamesetting)(Any) | Returns whether the shape is same. |
| [isSmartArt](#issmartart)() | Indicates whether the shape is a smart art. |
| [isTextWrapped](#istextwrapped)() | Gets the text wrapped type of the shape which contains text. |
| [isWordArt](#iswordart)() | Indicates whether this shape is a word art. |
| [moveToRange](#movetorange)(int, int, int, int) | Moves the shape to a specified range. |
| [removeActiveXControl](#removeactivexcontrol)() | Remove activeX control. |
| [removeHyperlink](#removehyperlink)() | Removes the hyperlink of the shape. |
| [setAlternativeText](#setalternativetext)(str) | Returns or sets the descriptive (alternative) text string of the Shape object. |
| [setAnchorType](#setanchortype)(int) | Sets the type of the shape anchor placeholder. See ShapeAnchorType |
| [setAspectRatioLocked](#setaspectratiolocked)(bool) | True means that aspect ratio of the shape is locked. |
| [setAutoShapeType](#setautoshapetype)(int) | Sets the auto shape type. See AutoShapeType |
| [setBottom](#setbottom)(int) | Represents the width of the shape's vertical offset from its lower bottom corner row, in unit of pixels. |
| [setCreateId](#setcreateid)(UUID) | Sets create id for this shape. |
| [setDecorative](#setdecorative)(bool) | Indicates whether the object is decorative. |
| [setFilled](#setfilled)(bool) | Indicates whether the fill format is visible. |
| [setFlippedHorizontally](#setflippedhorizontally)(bool) | Sets whether shape is horizontally flipped . |
| [setFlippedVertically](#setflippedvertically)(bool) | Sets whether shape is vertically flipped . |
| [setFont](#setfont)(Font) | Represents the font of shape. |
| [setHasLine](#sethasline)(bool) | Sets the line border of the shape is visible. |
| [setHeight](#setheight)(int) | Represents the height of shape, in unit of pixel. |
| [setHeightCM](#setheightcm)(float) | Represents the height of the shape, in unit of centimeters. |
| [setHeightInShape](#setheightinshape)(int) | Represents the vertical offset of shape from the top border of the parent shape, in unit of 1/4000 of height of the parent shape.. |
| [setHeightInch](#setheightinch)(float) | Represents the height of the shape, in unit of inches. |
| [setHeightPt](#setheightpt)(float) | Represents the height of the shape, in unit of points. |
| [setHeightScale](#setheightscale)(int) | Sets the height scale,in unit of percent of the original picture height. If the shape is not picture ,the HeightScale property only returns 100; |
| [setHidden](#sethidden)(bool) | Indicates whether the object is visible. |
| [setHtmlText](#sethtmltext)(str) | Sets the html string which contains data and some formats in this textbox. |
| [setInputRange](#setinputrange)(str) | Sets the worksheet range used to fill the specified combo box. |
| [setInputRange](#setinputrange_1)(str, bool, bool) | Sets the range used to fill the control. |
| [setLeft](#setleft)(int) | Represents the horizontal offset of shape from its left column, in unit of pixels. |
| [setLeftCM](#setleftcm)(float) | Represents the horizontal offset of shape from its left column, in unit of centimeters. |
| [setLeftInShape](#setleftinshape)(int) | Represents the horizontal offset of shape from the left border of the parent shape, in unit of 1/4000 of width of the parent shape. |
| [setLeftInch](#setleftinch)(float) | Represents the horizontal offset of shape from its left column, in unit of inches. |
| [setLeftToCorner](#setlefttocorner)(int) | Sets the horizonal offset of shape from worksheet left border. |
| [setLinkedCell](#setlinkedcell)(str) | Sets the worksheet range linked to the control's value. |
| [setLinkedCell](#setlinkedcell_1)(str, bool, bool) | Sets the range linked to the control's value. |
| [setLockAspectRatio](#setlockaspectratio)(bool) | :deprecated: Use Shape.IsAspectRatioLocked property instead. |
| [setLocked](#setlocked)(bool) | True means the object can not be modified when the sheet is protected. Note that this value is meaningful only if the worksheet or objects in the worksheet are protected. |
| [setLockedProperty](#setlockedproperty)(int, bool) | Set the locked property. |
| [setLowerDeltaX](#setlowerdeltax)(int) | Sets the shape's horizontal offset from its lower right corner column. |
| [setLowerDeltaY](#setlowerdeltay)(int) | Sets the shape's vertical offset from its lower right corner row. |
| [setLowerRightColumn](#setlowerrightcolumn)(int) | Represents lower right corner column index. |
| [setLowerRightRow](#setlowerrightrow)(int) | Represents lower right corner row index. |
| [setMacroName](#setmacroname)(str) | Sets the name of macro. |
| [setName](#setname)(str) | Sets the name of the shape. |
| [setPlacement](#setplacement)(int) | Represents the way the drawing object is attached to the cells below it. The property controls the placement of an object on a worksheet. See PlacementType |
| [setPrintable](#setprintable)(bool) | Indicates whether the object is printable. If False, this shape will not be printed when printing. |
| [setRelativeToOriginalPictureSize](#setrelativetooriginalpicturesize)(bool) | Indicates whether shape is relative to original picture size. |
| [setRight](#setright)(int) | Represents the width of the shape's horizontal offset from its lower right corner column, in unit of pixels. |
| [setRotationAngle](#setrotationangle)(float) | Sets the rotation of the shape. |
| [setSoftEdges](#setsoftedges)(float) | Sets the radius of blur to apply to the edges, in unit of points. |
| [setText](#settext)(str) | Sets the text of this shape. |
| [setTextDirection](#settextdirection)(int) | Sets the direction of the text flow for this object. See TextDirectionType |
| [setTextHorizontalAlignment](#settexthorizontalalignment)(int) | Sets the text horizontal alignment type of the shape. See TextAlignmentType |
| [setTextHorizontalOverflow](#settexthorizontaloverflow)(int) | Sets the text horizontal overflow type of the shape which contains text. See TextOverflowType |
| [setTextOptions](#settextoptions)(TextOptions) | Represents the text options of the shape. |
| [setTextOrientationType](#settextorientationtype)(int) | Sets the text orientation type of the shape. See TextOrientationType |
| [setTextShapeType](#settextshapetype)(int) | Sets the preset text shape type. See AutoShapeType |
| [setTextVerticalAlignment](#settextverticalalignment)(int) | Sets the text vertical alignment type of the shape. See TextAlignmentType |
| [setTextVerticalOverflow](#settextverticaloverflow)(int) | Sets the text vertical overflow type of the shape which contains text. See TextOverflowType |
| [setTextWrapped](#settextwrapped)(bool) | Sets the text wrapped type of the shape which contains text. |
| [setTitle](#settitle)(str) | Specifies the title (caption) of the current shape object. |
| [setTop](#settop)(int) | Represents the vertical offset of shape from its top row, in unit of pixels. |
| [setTopCM](#settopcm)(float) | Represents the vertical offset of shape from its top row, in unit of centimeters. |
| [setTopInShape](#settopinshape)(int) | Represents the vertical offset of shape from the top border of the parent shape, in unit of 1/4000 of height of the parent shape. |
| [setTopInch](#settopinch)(float) | Represents the vertical offset of shape from its top row, in unit of inches. |
| [setTopToCorner](#settoptocorner)(int) | Sets the vertical offset of shape from worksheet top border, in unit of pixels. |
| [setUpperDeltaX](#setupperdeltax)(int) | Sets the shape's horizontal offset from its upper left corner column. |
| [setUpperDeltaY](#setupperdeltay)(int) | Sets the shape's vertical offset from its upper left corner row. |
| [setUpperLeftColumn](#setupperleftcolumn)(int) | Represents upper left corner column index. |
| [setUpperLeftRow](#setupperleftrow)(int) | Represents the top row index. |
| [setWidth](#setwidth)(int) | Represents the width of shape, in unit of pixels. |
| [setWidthCM](#setwidthcm)(float) | Represents the width of the shape, in unit of centimeters. |
| [setWidthInShape](#setwidthinshape)(int) | Represents the width of the shape, in unit of 1/4000 of the parent shape. |
| [setWidthInch](#setwidthinch)(float) | Represents the width of the shape, in unit of inch. |
| [setWidthPt](#setwidthpt)(float) | Represents the width of the shape, in unit of point. |
| [setWidthScale](#setwidthscale)(int) | Sets the width scale, in unit of percent of the original picture width. If the shape is not picture ,the WidthScale property only returns 100; |
| [setX](#setx)(int) | Sets the horizontal offset of shape from worksheet left border,in unit of pixels. |
| [setY](#sety)(int) | Sets the vertical offset of shape from worksheet top border,in unit of pixels. |
| [setZOrderPosition](#setzorderposition)(int) | Returns the position of a shape in the z-order. |
| [toFrontOrBack](#tofrontorback)(int) | Brings the shape to the front or sends the shape to back. |
| [toImage](#toimage)(OutputStream, ImageFormat) | Creates the shape image and saves it to a stream in the specified format. |
| [toImage](#toimage_1)(str, ImageOrPrintOptions) | Saves the shape to a file. |
| [toImage](#toimage_2)(OutputStream, ImageOrPrintOptions) | Saves the shape to a stream. |
| [updateSelectedValue](#updateselectedvalue)() | Update the selected value by the value of the linked cell. |

### addHyperlink(str) {#addhyperlink}

Adds a hyperlink to the shape.

```python
def addHyperlink(self, address : str) -> Hyperlink
```

| Parameter | Type | Description |
| --- | --- | --- |
| address | str | Address of the hyperlink. |

**Returns:** Returns the new hyperlink object.

### alignTopRightCorner(int, int) {#aligntoprightcorner}

Moves the picture to the top-right corner.

```python
def alignTopRightCorner(self, topRow : int, rightColumn : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| topRow | int | the row index. |
| rightColumn | int | the column index. |

**Returns:** None

### calculateTextSize() {#calculatetextsize}

Recalculate the text area

```python
def calculateTextSize(self) -> list[int]
```

**Returns:** list[int]

### characters(int, int) {#characters}

Returns a Characters object that represents a range of characters within the text.

```python
def characters(self, startIndex : int, length : int) -> FontSetting
```

| Parameter | Type | Description |
| --- | --- | --- |
| startIndex | int | The index of the start of the character. |
| length | int | The number of characters. |

**Returns:** Characters object.

### fitToTextSize() {#fittotextsize}

Recalculate a text area suitable for displaying all text content.

```python
def fitToTextSize(self) -> None
```

**Returns:** None

### formatCharacters(int, int, Font, StyleFlag) {#formatcharacters}

Formats some characters with the font setting.

```python
def formatCharacters(self, startIndex : int, length : int, font : Font, flag : StyleFlag) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| startIndex | int | The start index. |
| length | int | The length. |
| font | Font | The font setting. |
| flag | StyleFlag | The flag of the font setting. |

**Returns:** None

### getActiveXControl() {#getactivexcontrol}

Gets the ActiveX control.

```python
def getActiveXControl(self) -> ActiveXControl
```

**Returns:** [ActiveXControl](../../../asposecells.api/activexcontrol/)

### getActualBox() {#getactualbox}

Get the actual position and size of the shape (after applying rotation, flip, etc.)

```python
def getActualBox(self) -> list[float]
```

**Returns:** list[float]

### getActualLowerRightRow() {#getactuallowerrightrow}

Get the actual bottom row.

```python
def getActualLowerRightRow(self) -> int
```

**Returns:** int

### getAlternativeText() {#getalternativetext}

Returns or sets the descriptive (alternative) text string of the Shape object.

```python
def getAlternativeText(self) -> str
```

**Returns:** str

### getAnchorType() {#getanchortype}

Gets the type of the shape anchor placeholder. See ShapeAnchorType

```python
def getAnchorType(self) -> int
```

**Returns:** int

### getAutoShapeType() {#getautoshapetype}

Gets the auto shape type. See AutoShapeType

```python
def getAutoShapeType(self) -> int
```

**Returns:** int

### getBottom() {#getbottom}

Represents the width of the shape's vertical offset from its lower bottom corner row, in unit of pixels.

```python
def getBottom(self) -> int
```

**Returns:** int

### getCharacters() {#getcharacters}

:deprecated: Use Shape.GetRichFormattings() instead.

```python
def getCharacters(self) -> list[Any]
```

**Returns:** list[Any]

### getConnectionPoints() {#getconnectionpoints}

Get the connection points

```python
def getConnectionPoints(self) -> list[list[float]]
```

**Returns:** list[list[float]]

### getControlData() {#getcontroldata}

Gets the data of control.

```python
def getControlData(self) -> list[int]
```

**Returns:** list[int]

### getCreateId() {#getcreateid}

Gets create id for this shape.

```python
def getCreateId(self) -> java.util.UUID
```

**Returns:** UUID

### getFill() {#getfill}

Returns a Shape.getFillFormat() object that contains fill formatting properties for the specified shape.

```python
def getFill(self) -> FillFormat
```

**Returns:** [FillFormat](../../../asposecells.api/fillformat/)

### getFillFormat() {#getfillformat}

:deprecated: Use Shape.Fill property instead.

```python
def getFillFormat(self) -> MsoFillFormat
```

**Returns:** [MsoFillFormat](../../../asposecells.api/msofillformat/)

### getFont() {#getfont}

Represents the font of shape.

```python
def getFont(self) -> Font
```

**Returns:** [Font](../../../asposecells.api/font/)

### getFormatPicture() {#getformatpicture}

Gets the options of the picture format.

```python
def getFormatPicture(self) -> MsoFormatPicture
```

**Returns:** [MsoFormatPicture](../../../asposecells.api/msoformatpicture/)

### getGeometry() {#getgeometry}

Gets the geometry

```python
def getGeometry(self) -> Geometry
```

**Returns:** [Geometry](../../../asposecells.api/geometry/)

### getGlow() {#getglow}

Represents a GlowEffect object that specifies glow effect for the chart element or shape.

```python
def getGlow(self) -> GlowEffect
```

**Returns:** [GlowEffect](../../../asposecells.api/gloweffect/)

### getGroup() {#getgroup}

Gets the group shape which contains this shape.

```python
def getGroup(self) -> GroupShape
```

**Returns:** [GroupShape](../../../asposecells.api/groupshape/)

### getHeight() {#getheight}

Represents the height of shape, in unit of pixel.

```python
def getHeight(self) -> int
```

**Returns:** int

### getHeightCM() {#getheightcm}

Represents the height of the shape, in unit of centimeters.

```python
def getHeightCM(self) -> float
```

**Returns:** float

### getHeightInShape() {#getheightinshape}

Represents the vertical offset of shape from the top border of the parent shape, in unit of 1/4000 of height of the parent shape..

```python
def getHeightInShape(self) -> int
```

**Returns:** int

### getHeightInch() {#getheightinch}

Represents the height of the shape, in unit of inches.

```python
def getHeightInch(self) -> float
```

**Returns:** float

### getHeightPt() {#getheightpt}

Represents the height of the shape, in unit of points.

```python
def getHeightPt(self) -> float
```

**Returns:** float

### getHeightScale() {#getheightscale}

Gets the height scale,in unit of percent of the original picture height. If the shape is not picture ,the HeightScale property only returns 100;

```python
def getHeightScale(self) -> int
```

**Returns:** int

### getHtmlText() {#gethtmltext}

Gets the html string which contains data and some formats in this textbox.

```python
def getHtmlText(self) -> str
```

**Returns:** str

### getHyperlink() {#gethyperlink}

Gets the hyperlink of the shape.

```python
def getHyperlink(self) -> Hyperlink
```

**Returns:** [Hyperlink](../../../asposecells.api/hyperlink/)

### getId() {#getid}

Gets the identifier of this shape.

```python
def getId(self) -> int
```

**Returns:** int

### getInputRange() {#getinputrange}

Gets the worksheet range used to fill the specified combo box.

```python
def getInputRange(self) -> str
```

**Returns:** str

### getInputRange(bool, bool) {#getinputrange_1}

Gets the range used to fill the control.

```python
def getInputRange(self, isR1C1 : bool, isLocal : bool) -> str
```

| Parameter | Type | Description |
| --- | --- | --- |
| isR1C1 | bool | Whether the formula needs to be formatted as R1C1. |
| isLocal | bool | Whether the formula needs to be formatted by locale. |

**Returns:** The range used to fill the control.

### getLeft() {#getleft}

Represents the horizontal offset of shape from its left column, in unit of pixels.

```python
def getLeft(self) -> int
```

**Returns:** int

### getLeftCM() {#getleftcm}

Represents the horizontal offset of shape from its left column, in unit of centimeters.

```python
def getLeftCM(self) -> float
```

**Returns:** float

### getLeftInShape() {#getleftinshape}

Represents the horizontal offset of shape from the left border of the parent shape, in unit of 1/4000 of width of the parent shape.

```python
def getLeftInShape(self) -> int
```

**Returns:** int

### getLeftInch() {#getleftinch}

Represents the horizontal offset of shape from its left column, in unit of inches.

```python
def getLeftInch(self) -> float
```

**Returns:** float

### getLeftToCorner() {#getlefttocorner}

Gets the horizonal offset of shape from worksheet left border.

```python
def getLeftToCorner(self) -> int
```

**Returns:** int

### getLine() {#getline}

Gets line style

```python
def getLine(self) -> LineFormat
```

**Returns:** [LineFormat](../../../asposecells.api/lineformat/)

### getLineFormat() {#getlineformat}

:deprecated: Use Shape.Line property instead.

```python
def getLineFormat(self) -> MsoLineFormat
```

**Returns:** [MsoLineFormat](../../../asposecells.api/msolineformat/)

### getLinkedCell() {#getlinkedcell}

Gets the worksheet range linked to the control's value.

```python
def getLinkedCell(self) -> str
```

**Returns:** str

### getLinkedCell(bool, bool) {#getlinkedcell_1}

Gets the range linked to the control's value.

```python
def getLinkedCell(self, isR1C1 : bool, isLocal : bool) -> str
```

| Parameter | Type | Description |
| --- | --- | --- |
| isR1C1 | bool | Whether the formula needs to be formatted as R1C1. |
| isLocal | bool | Whether the formula needs to be formatted by locale. |

**Returns:** The range linked to the control's value.

### getLockedProperty(int) {#getlockedproperty}

Gets the value of locked property.

```python
def getLockedProperty(self, type : int) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| type | int | ShapeLockType. The type of the shape locked property. |

**Returns:** Returns the value of locked property.

### getLowerDeltaX() {#getlowerdeltax}

Gets the shape's horizontal  offset from its lower right corner column.

```python
def getLowerDeltaX(self) -> int
```

**Returns:** int

### getLowerDeltaY() {#getlowerdeltay}

Gets the shape's vertical offset from its lower right corner row.

```python
def getLowerDeltaY(self) -> int
```

**Returns:** int

### getLowerRightColumn() {#getlowerrightcolumn}

Represents lower right corner column index.

```python
def getLowerRightColumn(self) -> int
```

**Returns:** int

### getLowerRightRow() {#getlowerrightrow}

Represents lower right corner row index.

```python
def getLowerRightRow(self) -> int
```

**Returns:** int

### getMacroName() {#getmacroname}

Gets the name of macro.

```python
def getMacroName(self) -> str
```

**Returns:** str

### getMsoDrawingType() {#getmsodrawingtype}

Gets drawing type. See MsoDrawingType

```python
def getMsoDrawingType(self) -> int
```

**Returns:** int

### getName() {#getname}

Gets the name of the shape.

```python
def getName(self) -> str
```

**Returns:** str

### getPaths() {#getpaths}

Gets the paths of a custom geometric shape.

```python
def getPaths(self) -> ShapePathCollection
```

**Returns:** [ShapePathCollection](../../../asposecells.api/shapepathcollection/)

### getPlacement() {#getplacement}

Represents the way the drawing object is attached to the cells below it. The property controls the placement of an object on a worksheet. See PlacementType

```python
def getPlacement(self) -> int
```

**Returns:** int

### getReflection() {#getreflection}

Represents a ReflectionEffect object that specifies reflection effect for the chart element or shape.

```python
def getReflection(self) -> ReflectionEffect
```

**Returns:** [ReflectionEffect](../../../asposecells.api/reflectioneffect/)

### getRelativeToOriginalPictureSize() {#getrelativetooriginalpicturesize}

Indicates whether shape is relative to original picture size.

```python
def getRelativeToOriginalPictureSize(self) -> bool
```

**Returns:** bool

### getResultOfSmartArt() {#getresultofsmartart}

Converting smart art to grouped shapes.

```python
def getResultOfSmartArt(self) -> GroupShape
```

**Returns:** [GroupShape](../../../asposecells.api/groupshape/)

### getRichFormattings() {#getrichformattings}

Returns all Characters objects that represents a range of characters within the text .

```python
def getRichFormattings(self) -> list[FontSetting]
```

**Returns:** list[FontSetting]

### getRight() {#getright}

Represents the width of the shape's horizontal  offset from its lower right corner column, in unit of pixels.

```python
def getRight(self) -> int
```

**Returns:** int

### getRotationAngle() {#getrotationangle}

Gets the rotation of the shape.

```python
def getRotationAngle(self) -> float
```

**Returns:** float

### getShadowEffect() {#getshadoweffect}

Represents a ShadowEffect object that specifies shadow effect for the chart element or shape.

```python
def getShadowEffect(self) -> ShadowEffect
```

**Returns:** [ShadowEffect](../../../asposecells.api/shadoweffect/)

### getSoftEdges() {#getsoftedges}

Gets the radius of blur to apply to the edges, in unit of points.

```python
def getSoftEdges(self) -> float
```

**Returns:** float

### getSpid() {#getspid}

Specifies an optional string identifier that an application can use to identify the particular shape.

```python
def getSpid(self) -> str
```

**Returns:** str

### getSpt() {#getspt}

Specifies an optional number that an application can use to associate the particular shape with a defined shape type.

```python
def getSpt(self) -> int
```

**Returns:** int

### getText() {#gettext}

Gets the text of this shape.

```python
def getText(self) -> str
```

**Returns:** str

### getTextBody() {#gettextbody}

Gets the setting of the shape's text.

```python
def getTextBody(self) -> FontSettingCollection
```

**Returns:** [FontSettingCollection](../../../asposecells.api/fontsettingcollection/)

### getTextBoxOptions() {#gettextboxoptions}

Gets the text information in the shape

```python
def getTextBoxOptions(self) -> TextBoxOptions
```

**Returns:** [TextBoxOptions](../../../asposecells.api/textboxoptions/)

### getTextDirection() {#gettextdirection}

Gets the direction of the text flow for this object. See TextDirectionType

```python
def getTextDirection(self) -> int
```

**Returns:** int

### getTextEffect() {#gettexteffect}

Returns a TextEffectFormat object that contains text-effect formatting properties for the specified shape. Applies to Shape objects that represent WordArt.

```python
def getTextEffect(self) -> TextEffectFormat
```

**Returns:** [TextEffectFormat](../../../asposecells.api/texteffectformat/)

### getTextHorizontalAlignment() {#gettexthorizontalalignment}

Gets the text horizontal alignment type of the shape. See TextAlignmentType

```python
def getTextHorizontalAlignment(self) -> int
```

**Returns:** int

### getTextHorizontalOverflow() {#gettexthorizontaloverflow}

Gets the text horizontal overflow type of the shape which contains text. See TextOverflowType

```python
def getTextHorizontalOverflow(self) -> int
```

**Returns:** int

### getTextOptions() {#gettextoptions}

Represents the text options of the shape.

```python
def getTextOptions(self) -> TextOptions
```

**Returns:** [TextOptions](../../../asposecells.api/textoptions/)

### getTextOrientationType() {#gettextorientationtype}

Gets the text orientation type of the shape. See TextOrientationType

```python
def getTextOrientationType(self) -> int
```

**Returns:** int

### getTextShapeType() {#gettextshapetype}

Gets the preset text shape type. See AutoShapeType

```python
def getTextShapeType(self) -> int
```

**Returns:** int

### getTextVerticalAlignment() {#gettextverticalalignment}

Gets the text vertical alignment type of the shape. See TextAlignmentType

```python
def getTextVerticalAlignment(self) -> int
```

**Returns:** int

### getTextVerticalOverflow() {#gettextverticaloverflow}

Gets the text vertical overflow type of the shape which contains text. See TextOverflowType

```python
def getTextVerticalOverflow(self) -> int
```

**Returns:** int

### getThreeDFormat() {#getthreedformat}

Gets 3d format of the shape.

```python
def getThreeDFormat(self) -> ThreeDFormat
```

**Returns:** [ThreeDFormat](../../../asposecells.api/threedformat/)

### getTitle() {#gettitle}

Specifies the title (caption) of the current shape object.

```python
def getTitle(self) -> str
```

**Returns:** str

### getTop() {#gettop}

Represents the vertical offset of shape from its top row, in unit of pixels.

```python
def getTop(self) -> int
```

**Returns:** int

### getTopCM() {#gettopcm}

Represents the vertical offset of shape from its top row, in unit of centimeters.

```python
def getTopCM(self) -> float
```

**Returns:** float

### getTopInShape() {#gettopinshape}

Represents the vertical offset of shape from the top border of the parent shape, in unit of 1/4000 of height of the parent shape.

```python
def getTopInShape(self) -> int
```

**Returns:** int

### getTopInch() {#gettopinch}

Represents the vertical offset of shape from its top row, in unit of inches.

```python
def getTopInch(self) -> float
```

**Returns:** float

### getTopToCorner() {#gettoptocorner}

Gets the vertical offset of shape from worksheet top border, in unit of pixels.

```python
def getTopToCorner(self) -> int
```

**Returns:** int

### getType() {#gettype}

Gets the auto shape type. See AutoShapeType

```python
def getType(self) -> int
```

**Returns:** int

### getUpperDeltaX() {#getupperdeltax}

Gets the shape's horizontal offset from its upper left corner column.

```python
def getUpperDeltaX(self) -> int
```

**Returns:** int

### getUpperDeltaY() {#getupperdeltay}

Gets the shape's vertical offset from its upper left corner row.

```python
def getUpperDeltaY(self) -> int
```

**Returns:** int

### getUpperLeftColumn() {#getupperleftcolumn}

Represents upper left corner column index.

```python
def getUpperLeftColumn(self) -> int
```

**Returns:** int

### getUpperLeftRow() {#getupperleftrow}

Represents the top row index.

```python
def getUpperLeftRow(self) -> int
```

**Returns:** int

### getWidth() {#getwidth}

Represents the width of shape, in unit of pixels.

```python
def getWidth(self) -> int
```

**Returns:** int

### getWidthCM() {#getwidthcm}

Represents the width of the shape, in unit of centimeters.

```python
def getWidthCM(self) -> float
```

**Returns:** float

### getWidthInShape() {#getwidthinshape}

Represents the width of the shape, in unit of 1/4000 of the parent shape.

```python
def getWidthInShape(self) -> int
```

**Returns:** int

### getWidthInch() {#getwidthinch}

Represents the width of the shape, in unit of inch.

```python
def getWidthInch(self) -> float
```

**Returns:** float

### getWidthPt() {#getwidthpt}

Represents the width of the shape, in unit of point.

```python
def getWidthPt(self) -> float
```

**Returns:** float

### getWidthScale() {#getwidthscale}

Gets the width scale, in unit of percent of the original picture width. If the shape is not picture ,the WidthScale property only returns 100;

```python
def getWidthScale(self) -> int
```

**Returns:** int

### getWorksheet() {#getworksheet}

Gets the Worksheet object which contains this shape.

```python
def getWorksheet(self) -> Worksheet
```

**Returns:** [Worksheet](../../../asposecells.api/worksheet/)

### getX() {#getx}

Gets the horizontal offset of shape from worksheet left border,in unit of pixels.

```python
def getX(self) -> int
```

**Returns:** int

### getY() {#gety}

Gets the vertical offset of shape from worksheet top border,in unit of pixels.

```python
def getY(self) -> int
```

**Returns:** int

### getZOrderPosition() {#getzorderposition}

Returns the position of a shape in the z-order.

```python
def getZOrderPosition(self) -> int
```

**Returns:** int

### hasLine() {#hasline}

Gets the line border of the shape is visible.

```python
def hasLine(self) -> bool
```

**Returns:** bool

### isAspectRatioLocked() {#isaspectratiolocked}

True means that aspect ratio of the shape is locked.

```python
def isAspectRatioLocked(self) -> bool
```

**Returns:** bool

### isDecorative() {#isdecorative}

Indicates whether the object is decorative.

```python
def isDecorative(self) -> bool
```

**Returns:** bool

### isEquation() {#isequation}

Indicates whether the shape only contains an equation.

```python
def isEquation(self) -> bool
```

**Returns:** bool

### isFilled() {#isfilled}

Indicates whether the fill format is visible.

```python
def isFilled(self) -> bool
```

**Returns:** bool

### isFlippedHorizontally() {#isflippedhorizontally}

Gets whether shape is horizontally flipped .

```python
def isFlippedHorizontally(self) -> bool
```

**Returns:** bool

### isFlippedVertically() {#isflippedvertically}

Gets whether shape is vertically flipped .

```python
def isFlippedVertically(self) -> bool
```

**Returns:** bool

### isGroup() {#isgroup}

Indicates whether this shape is a group shape.

```python
def isGroup(self) -> bool
```

**Returns:** bool

### isHidden() {#ishidden}

Indicates whether the object is visible.

```python
def isHidden(self) -> bool
```

**Returns:** bool

### isInGroup() {#isingroup}

Indicates whether the shape is grouped.

```python
def isInGroup(self) -> bool
```

**Returns:** bool

### isLockAspectRatio() {#islockaspectratio}

:deprecated: Use Shape.IsAspectRatioLocked property instead.

```python
def isLockAspectRatio(self) -> bool
```

**Returns:** bool

### isLocked() {#islocked}

True means the object can not be modified when the sheet is protected. Note that this value is meaningful only if the worksheet or objects in the worksheet are protected.

```python
def isLocked(self) -> bool
```

**Returns:** bool

### isPrintable() {#isprintable}

Indicates whether the object is printable. If False, this shape will not be printed when printing.

```python
def isPrintable(self) -> bool
```

**Returns:** bool

### isRichText() {#isrichtext}

Whether or not the text is rich text.

```python
def isRichText(self) -> bool
```

**Returns:** bool

### isSameSetting(Any) {#issamesetting}

Returns whether the shape is same.

```python
def isSameSetting(self, obj : Any) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj | Any |  |

**Returns:** bool

### isSmartArt() {#issmartart}

Indicates whether the shape is a smart art.

```python
def isSmartArt(self) -> bool
```

**Returns:** bool

### isTextWrapped() {#istextwrapped}

Gets the text wrapped type of the shape which contains text.

```python
def isTextWrapped(self) -> bool
```

**Returns:** bool

### isWordArt() {#iswordart}

Indicates whether this shape is a word art.

```python
def isWordArt(self) -> bool
```

**Returns:** bool

### moveToRange(int, int, int, int) {#movetorange}

Moves the shape to a specified range.

```python
def moveToRange(self, topRow : int, leftColumn : int, bottomRow : int, rightColumn : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| topRow | int | Upper left row index. |
| leftColumn | int | Upper left column index. |
| bottomRow | int | Lower right row index |
| rightColumn | int | Lower right column index |

**Returns:** None

### removeActiveXControl() {#removeactivexcontrol}

Remove activeX control.

```python
def removeActiveXControl(self) -> None
```

**Returns:** None

### removeHyperlink() {#removehyperlink}

Removes the hyperlink of the shape.

```python
def removeHyperlink(self) -> None
```

**Returns:** None

### setAlternativeText(str) {#setalternativetext}

Returns or sets the descriptive (alternative) text string of the Shape object.

```python
def setAlternativeText(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setAnchorType(int) {#setanchortype}

Sets the type of the shape anchor placeholder. See ShapeAnchorType

```python
def setAnchorType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setAspectRatioLocked(bool) {#setaspectratiolocked}

True means that aspect ratio of the shape is locked.

```python
def setAspectRatioLocked(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setAutoShapeType(int) {#setautoshapetype}

Sets the auto shape type. See AutoShapeType

```python
def setAutoShapeType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setBottom(int) {#setbottom}

Represents the width of the shape's vertical offset from its lower bottom corner row, in unit of pixels.

```python
def setBottom(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setCreateId(UUID) {#setcreateid}

Sets create id for this shape.

```python
def setCreateId(self, value : java.util.UUID) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | UUID |  |

**Returns:** None

### setDecorative(bool) {#setdecorative}

Indicates whether the object is decorative.

```python
def setDecorative(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setFilled(bool) {#setfilled}

Indicates whether the fill format is visible.

```python
def setFilled(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setFlippedHorizontally(bool) {#setflippedhorizontally}

Sets whether shape is horizontally flipped .

```python
def setFlippedHorizontally(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setFlippedVertically(bool) {#setflippedvertically}

Sets whether shape is vertically flipped .

```python
def setFlippedVertically(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setFont(Font) {#setfont}

Represents the font of shape.

```python
def setFont(self, value : Font) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Font |  |

**Returns:** None

### setHasLine(bool) {#sethasline}

Sets the line border of the shape is visible.

```python
def setHasLine(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setHeight(int) {#setheight}

Represents the height of shape, in unit of pixel.

```python
def setHeight(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setHeightCM(float) {#setheightcm}

Represents the height of the shape, in unit of centimeters.

```python
def setHeightCM(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setHeightInShape(int) {#setheightinshape}

Represents the vertical offset of shape from the top border of the parent shape, in unit of 1/4000 of height of the parent shape..

```python
def setHeightInShape(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setHeightInch(float) {#setheightinch}

Represents the height of the shape, in unit of inches.

```python
def setHeightInch(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setHeightPt(float) {#setheightpt}

Represents the height of the shape, in unit of points.

```python
def setHeightPt(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setHeightScale(int) {#setheightscale}

Sets the height scale,in unit of percent of the original picture height. If the shape is not picture ,the HeightScale property only returns 100;

```python
def setHeightScale(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setHidden(bool) {#sethidden}

Indicates whether the object is visible.

```python
def setHidden(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setHtmlText(str) {#sethtmltext}

Sets the html string which contains data and some formats in this textbox.

```python
def setHtmlText(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setInputRange(str) {#setinputrange}

Sets the worksheet range used to fill the specified combo box.

```python
def setInputRange(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setInputRange(str, bool, bool) {#setinputrange_1}

Sets the range used to fill the control.

```python
def setInputRange(self, formula : str, isR1C1 : bool, isLocal : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| formula | str | The range used to fill the control. |
| isR1C1 | bool | Whether the formula needs to be formatted as R1C1. |
| isLocal | bool | Whether the formula needs to be formatted by locale. |

**Returns:** None

### setLeft(int) {#setleft}

Represents the horizontal offset of shape from its left column, in unit of pixels.

```python
def setLeft(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setLeftCM(float) {#setleftcm}

Represents the horizontal offset of shape from its left column, in unit of centimeters.

```python
def setLeftCM(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setLeftInShape(int) {#setleftinshape}

Represents the horizontal offset of shape from the left border of the parent shape, in unit of 1/4000 of width of the parent shape.

```python
def setLeftInShape(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setLeftInch(float) {#setleftinch}

Represents the horizontal offset of shape from its left column, in unit of inches.

```python
def setLeftInch(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setLeftToCorner(int) {#setlefttocorner}

Sets the horizonal offset of shape from worksheet left border.

```python
def setLeftToCorner(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setLinkedCell(str) {#setlinkedcell}

Sets the worksheet range linked to the control's value.

```python
def setLinkedCell(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setLinkedCell(str, bool, bool) {#setlinkedcell_1}

Sets the range linked to the control's value.

```python
def setLinkedCell(self, formula : str, isR1C1 : bool, isLocal : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| formula | str | The range linked to the control's value. |
| isR1C1 | bool | Whether the formula needs to be formatted as R1C1. |
| isLocal | bool | Whether the formula needs to be formatted by locale. |

**Returns:** None

### setLockAspectRatio(bool) {#setlockaspectratio}

:deprecated: Use Shape.IsAspectRatioLocked property instead.

```python
def setLockAspectRatio(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setLocked(bool) {#setlocked}

True means the object can not be modified when the sheet is protected. Note that this value is meaningful only if the worksheet or objects in the worksheet are protected.

```python
def setLocked(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setLockedProperty(int, bool) {#setlockedproperty}

Set the locked property.

```python
def setLockedProperty(self, type : int, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| type | int | ShapeLockType. The locked type. |
| value | bool | The value of the property. |

**Returns:** None

### setLowerDeltaX(int) {#setlowerdeltax}

Sets the shape's horizontal  offset from its lower right corner column.

```python
def setLowerDeltaX(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setLowerDeltaY(int) {#setlowerdeltay}

Sets the shape's vertical offset from its lower right corner row.

```python
def setLowerDeltaY(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setLowerRightColumn(int) {#setlowerrightcolumn}

Represents lower right corner column index.

```python
def setLowerRightColumn(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setLowerRightRow(int) {#setlowerrightrow}

Represents lower right corner row index.

```python
def setLowerRightRow(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setMacroName(str) {#setmacroname}

Sets the name of macro.

```python
def setMacroName(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setName(str) {#setname}

Sets the name of the shape.

```python
def setName(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setPlacement(int) {#setplacement}

Represents the way the drawing object is attached to the cells below it. The property controls the placement of an object on a worksheet. See PlacementType

```python
def setPlacement(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setPrintable(bool) {#setprintable}

Indicates whether the object is printable. If False, this shape will not be printed when printing.

```python
def setPrintable(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setRelativeToOriginalPictureSize(bool) {#setrelativetooriginalpicturesize}

Indicates whether shape is relative to original picture size.

```python
def setRelativeToOriginalPictureSize(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setRight(int) {#setright}

Represents the width of the shape's horizontal  offset from its lower right corner column, in unit of pixels.

```python
def setRight(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setRotationAngle(float) {#setrotationangle}

Sets the rotation of the shape.

```python
def setRotationAngle(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setSoftEdges(float) {#setsoftedges}

Sets the radius of blur to apply to the edges, in unit of points.

```python
def setSoftEdges(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setText(str) {#settext}

Sets the text of this shape.

```python
def setText(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setTextDirection(int) {#settextdirection}

Sets the direction of the text flow for this object. See TextDirectionType

```python
def setTextDirection(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setTextHorizontalAlignment(int) {#settexthorizontalalignment}

Sets the text horizontal alignment type of the shape. See TextAlignmentType

```python
def setTextHorizontalAlignment(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setTextHorizontalOverflow(int) {#settexthorizontaloverflow}

Sets the text horizontal overflow type of the shape which contains text. See TextOverflowType

```python
def setTextHorizontalOverflow(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setTextOptions(TextOptions) {#settextoptions}

Represents the text options of the shape.

```python
def setTextOptions(self, value : TextOptions) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | TextOptions |  |

**Returns:** None

### setTextOrientationType(int) {#settextorientationtype}

Sets the text orientation type of the shape. See TextOrientationType

```python
def setTextOrientationType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setTextShapeType(int) {#settextshapetype}

Sets the preset text shape type. See AutoShapeType

```python
def setTextShapeType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setTextVerticalAlignment(int) {#settextverticalalignment}

Sets the text vertical alignment type of the shape. See TextAlignmentType

```python
def setTextVerticalAlignment(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setTextVerticalOverflow(int) {#settextverticaloverflow}

Sets the text vertical overflow type of the shape which contains text. See TextOverflowType

```python
def setTextVerticalOverflow(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setTextWrapped(bool) {#settextwrapped}

Sets the text wrapped type of the shape which contains text.

```python
def setTextWrapped(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setTitle(str) {#settitle}

Specifies the title (caption) of the current shape object.

```python
def setTitle(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setTop(int) {#settop}

Represents the vertical offset of shape from its top row, in unit of pixels.

```python
def setTop(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setTopCM(float) {#settopcm}

Represents the vertical offset of shape from its top row, in unit of centimeters.

```python
def setTopCM(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setTopInShape(int) {#settopinshape}

Represents the vertical offset of shape from the top border of the parent shape, in unit of 1/4000 of height of the parent shape.

```python
def setTopInShape(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setTopInch(float) {#settopinch}

Represents the vertical offset of shape from its top row, in unit of inches.

```python
def setTopInch(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setTopToCorner(int) {#settoptocorner}

Sets the vertical offset of shape from worksheet top border, in unit of pixels.

```python
def setTopToCorner(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setUpperDeltaX(int) {#setupperdeltax}

Sets the shape's horizontal offset from its upper left corner column.

```python
def setUpperDeltaX(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setUpperDeltaY(int) {#setupperdeltay}

Sets the shape's vertical offset from its upper left corner row.

```python
def setUpperDeltaY(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setUpperLeftColumn(int) {#setupperleftcolumn}

Represents upper left corner column index.

```python
def setUpperLeftColumn(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setUpperLeftRow(int) {#setupperleftrow}

Represents the top row index.

```python
def setUpperLeftRow(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setWidth(int) {#setwidth}

Represents the width of shape, in unit of pixels.

```python
def setWidth(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setWidthCM(float) {#setwidthcm}

Represents the width of the shape, in unit of centimeters.

```python
def setWidthCM(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setWidthInShape(int) {#setwidthinshape}

Represents the width of the shape, in unit of 1/4000 of the parent shape.

```python
def setWidthInShape(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setWidthInch(float) {#setwidthinch}

Represents the width of the shape, in unit of inch.

```python
def setWidthInch(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setWidthPt(float) {#setwidthpt}

Represents the width of the shape, in unit of point.

```python
def setWidthPt(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setWidthScale(int) {#setwidthscale}

Sets the width scale, in unit of percent of the original picture width. If the shape is not picture ,the WidthScale property only returns 100;

```python
def setWidthScale(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setX(int) {#setx}

Sets the horizontal offset of shape from worksheet left border,in unit of pixels.

```python
def setX(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setY(int) {#sety}

Sets the vertical offset of shape from worksheet top border,in unit of pixels.

```python
def setY(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setZOrderPosition(int) {#setzorderposition}

Returns the position of a shape in the z-order.

```python
def setZOrderPosition(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### toFrontOrBack(int) {#tofrontorback}

Brings the shape to the front or sends the shape to back.

```python
def toFrontOrBack(self, orders : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| orders | int |  |

**Returns:** None

### toImage(OutputStream, ImageFormat) {#toimage}

Creates the shape image and saves it to a stream in the specified format.

```python
def toImage(self, stream : OutputStream, imageFormat : ImageFormat) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | OutputStream | The output stream. |
| imageFormat | ImageFormat | The format in which to save the image. |

**Returns:** None

### toImage(str, ImageOrPrintOptions) {#toimage_1}

Saves the shape to a file.

```python
def toImage(self, imageFile : str, options : ImageOrPrintOptions) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| imageFile | str |  |
| options | ImageOrPrintOptions |  |

**Returns:** None

### toImage(OutputStream, ImageOrPrintOptions) {#toimage_2}

Saves the shape to a stream.

```python
def toImage(self, stream : OutputStream, options : ImageOrPrintOptions) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | OutputStream |  |
| options | ImageOrPrintOptions |  |

**Returns:** None

### updateSelectedValue() {#updateselectedvalue}

Update the selected value by the value of the linked cell.

```python
def updateSelectedValue(self) -> None
```

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

