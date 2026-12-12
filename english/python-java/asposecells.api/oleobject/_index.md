---
title: "OleObject Class"
linktitle: "OleObject"
articleTitle: "OleObject"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.OleObject class. Represents an OleObject in a worksheet."
type: docs
weight: 4530
url: "/python-java/asposecells.api/oleobject/"
keywords: "OleObject, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## OleObject class

Represents an OleObject in a worksheet.

```python
class OleObject : Shape
```

## Methods

| Name | Description |
| --- | --- |
| [addHyperlink](../../asposecells.api/shape/#addhyperlink)(str) | Adds a hyperlink to the shape. |
| [alignTopRightCorner](../../asposecells.api/shape/#aligntoprightcorner)(int, int) | Moves the picture to the top-right corner. |
| [calculateTextSize](../../asposecells.api/shape/#calculatetextsize)() | Recalculate the text area |
| [characters](../../asposecells.api/shape/#characters)(int, int) | Returns a Characters object that represents a range of characters within the text. |
| [fitToTextSize](../../asposecells.api/shape/#fittotextsize)() | Recalculate a text area suitable for displaying all text content. |
| [formatCharacters](../../asposecells.api/shape/#formatcharacters)(int, int, Font, StyleFlag) | Formats some characters with the font setting. |
| [getActiveXControl](../../asposecells.api/shape/#getactivexcontrol)() | Gets the ActiveX control. |
| [getActualBox](../../asposecells.api/shape/#getactualbox)() | Get the actual position and size of the shape (after applying rotation, flip, etc.) |
| [getActualLowerRightRow](../../asposecells.api/shape/#getactuallowerrightrow)() | Get the actual bottom row. |
| [getAlternativeText](../../asposecells.api/shape/#getalternativetext)() | Returns or sets the descriptive (alternative) text string of the Shape object. |
| [getAnchorType](../../asposecells.api/shape/#getanchortype)() | Gets the type of the shape anchor placeholder. See ShapeAnchorType |
| [getAutoLoad](#getautoload)() | Specifies whether the host application for the embedded object shall be called to load the object data automatically when the parent workbook is opened. |
| [getAutoShapeType](../../asposecells.api/shape/#getautoshapetype)() | Gets the auto shape type. See AutoShapeType |
| [getAutoUpdate](#getautoupdate)() | Specifies whether the link to the OleObject is automatically updated or not. |
| [getBottom](../../asposecells.api/shape/#getbottom)() | Represents the width of the shape's vertical offset from its lower bottom corner row, in unit of pixels. |
| [getCharacters](../../asposecells.api/shape/#getcharacters)() | :deprecated: Use Shape.GetRichFormattings() instead. |
| [getClassIdentifier](#getclassidentifier)() | Gets the class identifier of the embedded object. It means which application opens the embedded file. |
| [getConnectionPoints](../../asposecells.api/shape/#getconnectionpoints)() | Get the connection points |
| [getControlData](../../asposecells.api/shape/#getcontroldata)() | Gets the data of control. |
| [getCreateId](../../asposecells.api/shape/#getcreateid)() | Gets create id for this shape. |
| [getDisplayAsIcon](#getdisplayasicon)() | True if the specified object is displayed as an icon and the image will not be auto changed. |
| [getFileFormatType](#getfileformattype)() | Gets the file type of the embedded ole object data See FileFormatType |
| [getFill](../../asposecells.api/shape/#getfill)() | Returns a Shape.getFillFormat() object that contains fill formatting properties for the specified shape. |
| [getFillFormat](../../asposecells.api/shape/#getfillformat)() | :deprecated: Use Shape.Fill property instead. |
| [getFont](../../asposecells.api/shape/#getfont)() | Represents the font of shape. |
| [getFormatPicture](../../asposecells.api/shape/#getformatpicture)() | Gets the options of the picture format. |
| [getFullObjectBin](#getfullobjectbin)() | Gets the full embedded ole object binary data in the template file. |
| [getGeometry](../../asposecells.api/shape/#getgeometry)() | Gets the geometry |
| [getGlow](../../asposecells.api/shape/#getglow)() | Represents a GlowEffect object that specifies glow effect for the chart element or shape. |
| [getGroup](../../asposecells.api/shape/#getgroup)() | Gets the group shape which contains this shape. |
| [getHeight](../../asposecells.api/shape/#getheight)() | Represents the height of shape, in unit of pixel. |
| [getHeightCM](../../asposecells.api/shape/#getheightcm)() | Represents the height of the shape, in unit of centimeters. |
| [getHeightInShape](../../asposecells.api/shape/#getheightinshape)() | Represents the vertical offset of shape from the top border of the parent shape, in unit of 1/4000 of height of the parent shape.. |
| [getHeightInch](../../asposecells.api/shape/#getheightinch)() | Represents the height of the shape, in unit of inches. |
| [getHeightPt](../../asposecells.api/shape/#getheightpt)() | Represents the height of the shape, in unit of points. |
| [getHeightScale](../../asposecells.api/shape/#getheightscale)() | Gets the height scale,in unit of percent of the original picture height. If the shape is not picture ,the HeightScale property only returns 100; |
| [getHtmlText](../../asposecells.api/shape/#gethtmltext)() | Gets the html string which contains data and some formats in this textbox. |
| [getHyperlink](../../asposecells.api/shape/#gethyperlink)() | Gets the hyperlink of the shape. |
| [getId](../../asposecells.api/shape/#getid)() | Gets the identifier of this shape. |
| [getImageData](#getimagedata)() | Represents image of ole object as byte array. |
| [getImageSourceFullName](#getimagesourcefullname)() | Gets the path and name of the source file for the linked image. |
| [getImageType](#getimagetype)() | Gets the image format of the ole object. See ImageType |
| [getInputRange](../../asposecells.api/shape/#getinputrange)() | Gets the worksheet range used to fill the specified combo box. |
| [getInputRange](../../asposecells.api/shape/#getinputrange)(bool, bool) | Gets the range used to fill the control. |
| [getLabel](#getlabel)() | Gets the display label of the linked ole object. |
| [getLeft](../../asposecells.api/shape/#getleft)() | Represents the horizontal offset of shape from its left column, in unit of pixels. |
| [getLeftCM](../../asposecells.api/shape/#getleftcm)() | Represents the horizontal offset of shape from its left column, in unit of centimeters. |
| [getLeftInShape](../../asposecells.api/shape/#getleftinshape)() | Represents the horizontal offset of shape from the left border of the parent shape, in unit of 1/4000 of width of the parent shape. |
| [getLeftInch](../../asposecells.api/shape/#getleftinch)() | Represents the horizontal offset of shape from its left column, in unit of inches. |
| [getLeftToCorner](../../asposecells.api/shape/#getlefttocorner)() | Gets the horizonal offset of shape from worksheet left border. |
| [getLine](../../asposecells.api/shape/#getline)() | Gets line style |
| [getLineFormat](../../asposecells.api/shape/#getlineformat)() | :deprecated: Use Shape.Line property instead. |
| [getLinkedCell](../../asposecells.api/shape/#getlinkedcell)() | Gets the worksheet range linked to the control's value. |
| [getLinkedCell](../../asposecells.api/shape/#getlinkedcell)(bool, bool) | Gets the range linked to the control's value. |
| [getLockedProperty](../../asposecells.api/shape/#getlockedproperty)(int) | Gets the value of locked property. |
| [getLowerDeltaX](../../asposecells.api/shape/#getlowerdeltax)() | Gets the shape's horizontal offset from its lower right corner column. |
| [getLowerDeltaY](../../asposecells.api/shape/#getlowerdeltay)() | Gets the shape's vertical offset from its lower right corner row. |
| [getLowerRightColumn](../../asposecells.api/shape/#getlowerrightcolumn)() | Represents lower right corner column index. |
| [getLowerRightRow](../../asposecells.api/shape/#getlowerrightrow)() | Represents lower right corner row index. |
| [getMacroName](../../asposecells.api/shape/#getmacroname)() | Gets the name of macro. |
| [getMsoDrawingType](../../asposecells.api/shape/#getmsodrawingtype)() | Gets drawing type. See MsoDrawingType |
| [getName](../../asposecells.api/shape/#getname)() | Gets the name of the shape. |
| [getObjectData](#getobjectdata)() | Represents embedded ole object data as byte array. |
| [getObjectSourceFullName](#getobjectsourcefullname)() | Returns the source full name of the source file for the linked OLE object. |
| [getPaths](../../asposecells.api/shape/#getpaths)() | Gets the paths of a custom geometric shape. |
| [getPlacement](../../asposecells.api/shape/#getplacement)() | Represents the way the drawing object is attached to the cells below it. The property controls the placement of an object on a worksheet. See PlacementType |
| [getProgID](#getprogid)() | Gets the ProgID of the OLE object. |
| [getReflection](../../asposecells.api/shape/#getreflection)() | Represents a ReflectionEffect object that specifies reflection effect for the chart element or shape. |
| [getRelativeToOriginalPictureSize](../../asposecells.api/shape/#getrelativetooriginalpicturesize)() | Indicates whether shape is relative to original picture size. |
| [getResultOfSmartArt](../../asposecells.api/shape/#getresultofsmartart)() | Converting smart art to grouped shapes. |
| [getRichFormattings](../../asposecells.api/shape/#getrichformattings)() | Returns all Characters objects that represents a range of characters within the text . |
| [getRight](../../asposecells.api/shape/#getright)() | Represents the width of the shape's horizontal offset from its lower right corner column, in unit of pixels. |
| [getRotationAngle](../../asposecells.api/shape/#getrotationangle)() | Gets the rotation of the shape. |
| [getShadowEffect](../../asposecells.api/shape/#getshadoweffect)() | Represents a ShadowEffect object that specifies shadow effect for the chart element or shape. |
| [getSoftEdges](../../asposecells.api/shape/#getsoftedges)() | Gets the radius of blur to apply to the edges, in unit of points. |
| [getSpid](../../asposecells.api/shape/#getspid)() | Specifies an optional string identifier that an application can use to identify the particular shape. |
| [getSpt](../../asposecells.api/shape/#getspt)() | Specifies an optional number that an application can use to associate the particular shape with a defined shape type. |
| [getText](../../asposecells.api/shape/#gettext)() | Gets the text of this shape. |
| [getTextBody](../../asposecells.api/shape/#gettextbody)() | Gets the setting of the shape's text. |
| [getTextBoxOptions](../../asposecells.api/shape/#gettextboxoptions)() | Gets the text information in the shape |
| [getTextDirection](../../asposecells.api/shape/#gettextdirection)() | Gets the direction of the text flow for this object. See TextDirectionType |
| [getTextEffect](../../asposecells.api/shape/#gettexteffect)() | Returns a TextEffectFormat object that contains text-effect formatting properties for the specified shape. Applies to Shape objects that represent WordArt. |
| [getTextHorizontalAlignment](../../asposecells.api/shape/#gettexthorizontalalignment)() | Gets the text horizontal alignment type of the shape. See TextAlignmentType |
| [getTextHorizontalOverflow](../../asposecells.api/shape/#gettexthorizontaloverflow)() | Gets the text horizontal overflow type of the shape which contains text. See TextOverflowType |
| [getTextOptions](../../asposecells.api/shape/#gettextoptions)() | Represents the text options of the shape. |
| [getTextOrientationType](../../asposecells.api/shape/#gettextorientationtype)() | Gets the text orientation type of the shape. See TextOrientationType |
| [getTextShapeType](../../asposecells.api/shape/#gettextshapetype)() | Gets the preset text shape type. See AutoShapeType |
| [getTextVerticalAlignment](../../asposecells.api/shape/#gettextverticalalignment)() | Gets the text vertical alignment type of the shape. See TextAlignmentType |
| [getTextVerticalOverflow](../../asposecells.api/shape/#gettextverticaloverflow)() | Gets the text vertical overflow type of the shape which contains text. See TextOverflowType |
| [getThreeDFormat](../../asposecells.api/shape/#getthreedformat)() | Gets 3d format of the shape. |
| [getTitle](../../asposecells.api/shape/#gettitle)() | Specifies the title (caption) of the current shape object. |
| [getTop](../../asposecells.api/shape/#gettop)() | Represents the vertical offset of shape from its top row, in unit of pixels. |
| [getTopCM](../../asposecells.api/shape/#gettopcm)() | Represents the vertical offset of shape from its top row, in unit of centimeters. |
| [getTopInShape](../../asposecells.api/shape/#gettopinshape)() | Represents the vertical offset of shape from the top border of the parent shape, in unit of 1/4000 of height of the parent shape. |
| [getTopInch](../../asposecells.api/shape/#gettopinch)() | Represents the vertical offset of shape from its top row, in unit of inches. |
| [getTopToCorner](../../asposecells.api/shape/#gettoptocorner)() | Gets the vertical offset of shape from worksheet top border, in unit of pixels. |
| [getType](../../asposecells.api/shape/#gettype)() | Gets the auto shape type. See AutoShapeType |
| [getUpperDeltaX](../../asposecells.api/shape/#getupperdeltax)() | Gets the shape's horizontal offset from its upper left corner column. |
| [getUpperDeltaY](../../asposecells.api/shape/#getupperdeltay)() | Gets the shape's vertical offset from its upper left corner row. |
| [getUpperLeftColumn](../../asposecells.api/shape/#getupperleftcolumn)() | Represents upper left corner column index. |
| [getUpperLeftRow](../../asposecells.api/shape/#getupperleftrow)() | Represents the top row index. |
| [getWidth](../../asposecells.api/shape/#getwidth)() | Represents the width of shape, in unit of pixels. |
| [getWidthCM](../../asposecells.api/shape/#getwidthcm)() | Represents the width of the shape, in unit of centimeters. |
| [getWidthInShape](../../asposecells.api/shape/#getwidthinshape)() | Represents the width of the shape, in unit of 1/4000 of the parent shape. |
| [getWidthInch](../../asposecells.api/shape/#getwidthinch)() | Represents the width of the shape, in unit of inch. |
| [getWidthPt](../../asposecells.api/shape/#getwidthpt)() | Represents the width of the shape, in unit of point. |
| [getWidthScale](../../asposecells.api/shape/#getwidthscale)() | Gets the width scale, in unit of percent of the original picture width. If the shape is not picture ,the WidthScale property only returns 100; |
| [getWorksheet](../../asposecells.api/shape/#getworksheet)() | Gets the Worksheet object which contains this shape. |
| [getX](../../asposecells.api/shape/#getx)() | Gets the horizontal offset of shape from worksheet left border,in unit of pixels. |
| [getY](../../asposecells.api/shape/#gety)() | Gets the vertical offset of shape from worksheet top border,in unit of pixels. |
| [getZOrderPosition](../../asposecells.api/shape/#getzorderposition)() | Returns the position of a shape in the z-order. |
| [hasLine](../../asposecells.api/shape/#hasline)() | Gets the line border of the shape is visible. |
| [isAspectRatioLocked](../../asposecells.api/shape/#isaspectratiolocked)() | True means that aspect ratio of the shape is locked. |
| [isAutoSize](#isautosize)() | True indicates that the size of the ole object will be auto changed as the size of snapshot of the embedded content when the ole object is activated. |
| [isDecorative](../../asposecells.api/shape/#isdecorative)() | Indicates whether the object is decorative. |
| [isEquation](../../asposecells.api/shape/#isequation)() | Indicates whether the shape only contains an equation. |
| [isFilled](../../asposecells.api/shape/#isfilled)() | Indicates whether the fill format is visible. |
| [isFlippedHorizontally](../../asposecells.api/shape/#isflippedhorizontally)() | Gets whether shape is horizontally flipped . |
| [isFlippedVertically](../../asposecells.api/shape/#isflippedvertically)() | Gets whether shape is vertically flipped . |
| [isGroup](../../asposecells.api/shape/#isgroup)() | Indicates whether this shape is a group shape. |
| [isHidden](../../asposecells.api/shape/#ishidden)() | Indicates whether the object is visible. |
| [isInGroup](../../asposecells.api/shape/#isingroup)() | Indicates whether the shape is grouped. |
| [isLink](#islink)() | Returns true if the OleObject links to the file. |
| [isLockAspectRatio](../../asposecells.api/shape/#islockaspectratio)() | :deprecated: Use Shape.IsAspectRatioLocked property instead. |
| [isLocked](../../asposecells.api/shape/#islocked)() | True means the object can not be modified when the sheet is protected. Note that this value is meaningful only if the worksheet or objects in the worksheet are protected. |
| [isPrintable](../../asposecells.api/shape/#isprintable)() | Indicates whether the object is printable. If False, this shape will not be printed when printing. |
| [isRichText](../../asposecells.api/shape/#isrichtext)() | Whether or not the text is rich text. |
| [isSameSetting](../../asposecells.api/shape/#issamesetting)(Any) | Returns whether the shape is same. |
| [isSmartArt](../../asposecells.api/shape/#issmartart)() | Indicates whether the shape is a smart art. |
| [isTextWrapped](../../asposecells.api/shape/#istextwrapped)() | Gets the text wrapped type of the shape which contains text. |
| [isWordArt](../../asposecells.api/shape/#iswordart)() | Indicates whether this shape is a word art. |
| [moveToRange](../../asposecells.api/shape/#movetorange)(int, int, int, int) | Moves the shape to a specified range. |
| [removeActiveXControl](../../asposecells.api/shape/#removeactivexcontrol)() | Remove activeX control. |
| [removeHyperlink](../../asposecells.api/shape/#removehyperlink)() | Removes the hyperlink of the shape. |
| [setAlternativeText](../../asposecells.api/shape/#setalternativetext)(str) | Returns or sets the descriptive (alternative) text string of the Shape object. |
| [setAnchorType](../../asposecells.api/shape/#setanchortype)(int) | Sets the type of the shape anchor placeholder. See ShapeAnchorType |
| [setAspectRatioLocked](../../asposecells.api/shape/#setaspectratiolocked)(bool) | True means that aspect ratio of the shape is locked. |
| [setAutoLoad](#setautoload)(bool) | Specifies whether the host application for the embedded object shall be called to load the object data automatically when the parent workbook is opened. |
| [setAutoShapeType](../../asposecells.api/shape/#setautoshapetype)(int) | Sets the auto shape type. See AutoShapeType |
| [setAutoSize](#setautosize)(bool) | True indicates that the size of the ole object will be auto changed as the size of snapshot of the embedded content when the ole object is activated. |
| [setAutoUpdate](#setautoupdate)(bool) | Specifies whether the link to the OleObject is automatically updated or not. |
| [setBottom](../../asposecells.api/shape/#setbottom)(int) | Represents the width of the shape's vertical offset from its lower bottom corner row, in unit of pixels. |
| [setClassIdentifier](#setclassidentifier)(list[int]) | Sets the class identifier of the embedded object. It means which application opens the embedded file. |
| [setCreateId](../../asposecells.api/shape/#setcreateid)(UUID) | Sets create id for this shape. |
| [setDecorative](../../asposecells.api/shape/#setdecorative)(bool) | Indicates whether the object is decorative. |
| [setDisplayAsIcon](#setdisplayasicon)(bool) | True if the specified object is displayed as an icon and the image will not be auto changed. |
| [setEmbeddedObject](#setembeddedobject)(bool, list[int], str, bool, str) | Sets embedded object data. |
| [setEmbeddedObject](#setembeddedobject_1)(bool, list[int], str, bool, str, bool) | Sets embedded object data. |
| [setFileFormatType](#setfileformattype)(int) | Sets the file type of the embedded ole object data See FileFormatType |
| [setFilled](../../asposecells.api/shape/#setfilled)(bool) | Indicates whether the fill format is visible. |
| [setFlippedHorizontally](../../asposecells.api/shape/#setflippedhorizontally)(bool) | Sets whether shape is horizontally flipped . |
| [setFlippedVertically](../../asposecells.api/shape/#setflippedvertically)(bool) | Sets whether shape is vertically flipped . |
| [setFont](../../asposecells.api/shape/#setfont)(Font) | Represents the font of shape. |
| [setHasLine](../../asposecells.api/shape/#sethasline)(bool) | Sets the line border of the shape is visible. |
| [setHeight](../../asposecells.api/shape/#setheight)(int) | Represents the height of shape, in unit of pixel. |
| [setHeightCM](../../asposecells.api/shape/#setheightcm)(float) | Represents the height of the shape, in unit of centimeters. |
| [setHeightInShape](../../asposecells.api/shape/#setheightinshape)(int) | Represents the vertical offset of shape from the top border of the parent shape, in unit of 1/4000 of height of the parent shape.. |
| [setHeightInch](../../asposecells.api/shape/#setheightinch)(float) | Represents the height of the shape, in unit of inches. |
| [setHeightPt](../../asposecells.api/shape/#setheightpt)(float) | Represents the height of the shape, in unit of points. |
| [setHeightScale](../../asposecells.api/shape/#setheightscale)(int) | Sets the height scale,in unit of percent of the original picture height. If the shape is not picture ,the HeightScale property only returns 100; |
| [setHidden](../../asposecells.api/shape/#sethidden)(bool) | Indicates whether the object is visible. |
| [setHtmlText](../../asposecells.api/shape/#sethtmltext)(str) | Sets the html string which contains data and some formats in this textbox. |
| [setImageData](#setimagedata)(list[int]) | Represents image of ole object as byte array. |
| [setImageSourceFullName](#setimagesourcefullname)(str) | Sets the path and name of the source file for the linked image. |
| [setInputRange](../../asposecells.api/shape/#setinputrange)(str) | Sets the worksheet range used to fill the specified combo box. |
| [setInputRange](../../asposecells.api/shape/#setinputrange)(str, bool, bool) | Sets the range used to fill the control. |
| [setLabel](#setlabel)(str) | Sets the display label of the linked ole object. |
| [setLeft](../../asposecells.api/shape/#setleft)(int) | Represents the horizontal offset of shape from its left column, in unit of pixels. |
| [setLeftCM](../../asposecells.api/shape/#setleftcm)(float) | Represents the horizontal offset of shape from its left column, in unit of centimeters. |
| [setLeftInShape](../../asposecells.api/shape/#setleftinshape)(int) | Represents the horizontal offset of shape from the left border of the parent shape, in unit of 1/4000 of width of the parent shape. |
| [setLeftInch](../../asposecells.api/shape/#setleftinch)(float) | Represents the horizontal offset of shape from its left column, in unit of inches. |
| [setLeftToCorner](../../asposecells.api/shape/#setlefttocorner)(int) | Sets the horizonal offset of shape from worksheet left border. |
| [setLink](#setlink)(bool) | Returns true if the OleObject links to the file. |
| [setLinkedCell](../../asposecells.api/shape/#setlinkedcell)(str) | Sets the worksheet range linked to the control's value. |
| [setLinkedCell](../../asposecells.api/shape/#setlinkedcell)(str, bool, bool) | Sets the range linked to the control's value. |
| [setLockAspectRatio](../../asposecells.api/shape/#setlockaspectratio)(bool) | :deprecated: Use Shape.IsAspectRatioLocked property instead. |
| [setLocked](../../asposecells.api/shape/#setlocked)(bool) | True means the object can not be modified when the sheet is protected. Note that this value is meaningful only if the worksheet or objects in the worksheet are protected. |
| [setLockedProperty](../../asposecells.api/shape/#setlockedproperty)(int, bool) | Set the locked property. |
| [setLowerDeltaX](../../asposecells.api/shape/#setlowerdeltax)(int) | Sets the shape's horizontal offset from its lower right corner column. |
| [setLowerDeltaY](../../asposecells.api/shape/#setlowerdeltay)(int) | Sets the shape's vertical offset from its lower right corner row. |
| [setLowerRightColumn](../../asposecells.api/shape/#setlowerrightcolumn)(int) | Represents lower right corner column index. |
| [setLowerRightRow](../../asposecells.api/shape/#setlowerrightrow)(int) | Represents lower right corner row index. |
| [setMacroName](../../asposecells.api/shape/#setmacroname)(str) | Sets the name of macro. |
| [setName](../../asposecells.api/shape/#setname)(str) | Sets the name of the shape. |
| [setNativeSourceFullName](#setnativesourcefullname)(str) | Sets the ole native source full file name with path. |
| [setObjectData](#setobjectdata)(list[int]) | Represents embedded ole object data as byte array. |
| [setObjectSourceFullName](#setobjectsourcefullname)(str) | Returns the source full name of the source file for the linked OLE object. |
| [setPlacement](../../asposecells.api/shape/#setplacement)(int) | Represents the way the drawing object is attached to the cells below it. The property controls the placement of an object on a worksheet. See PlacementType |
| [setPrintable](../../asposecells.api/shape/#setprintable)(bool) | Indicates whether the object is printable. If False, this shape will not be printed when printing. |
| [setProgID](#setprogid)(str) | Sets the ProgID of the OLE object. |
| [setRelativeToOriginalPictureSize](../../asposecells.api/shape/#setrelativetooriginalpicturesize)(bool) | Indicates whether shape is relative to original picture size. |
| [setRight](../../asposecells.api/shape/#setright)(int) | Represents the width of the shape's horizontal offset from its lower right corner column, in unit of pixels. |
| [setRotationAngle](../../asposecells.api/shape/#setrotationangle)(float) | Sets the rotation of the shape. |
| [setSoftEdges](../../asposecells.api/shape/#setsoftedges)(float) | Sets the radius of blur to apply to the edges, in unit of points. |
| [setText](../../asposecells.api/shape/#settext)(str) | Sets the text of this shape. |
| [setTextDirection](../../asposecells.api/shape/#settextdirection)(int) | Sets the direction of the text flow for this object. See TextDirectionType |
| [setTextHorizontalAlignment](../../asposecells.api/shape/#settexthorizontalalignment)(int) | Sets the text horizontal alignment type of the shape. See TextAlignmentType |
| [setTextHorizontalOverflow](../../asposecells.api/shape/#settexthorizontaloverflow)(int) | Sets the text horizontal overflow type of the shape which contains text. See TextOverflowType |
| [setTextOptions](../../asposecells.api/shape/#settextoptions)(TextOptions) | Represents the text options of the shape. |
| [setTextOrientationType](../../asposecells.api/shape/#settextorientationtype)(int) | Sets the text orientation type of the shape. See TextOrientationType |
| [setTextShapeType](../../asposecells.api/shape/#settextshapetype)(int) | Sets the preset text shape type. See AutoShapeType |
| [setTextVerticalAlignment](../../asposecells.api/shape/#settextverticalalignment)(int) | Sets the text vertical alignment type of the shape. See TextAlignmentType |
| [setTextVerticalOverflow](../../asposecells.api/shape/#settextverticaloverflow)(int) | Sets the text vertical overflow type of the shape which contains text. See TextOverflowType |
| [setTextWrapped](../../asposecells.api/shape/#settextwrapped)(bool) | Sets the text wrapped type of the shape which contains text. |
| [setTitle](../../asposecells.api/shape/#settitle)(str) | Specifies the title (caption) of the current shape object. |
| [setTop](../../asposecells.api/shape/#settop)(int) | Represents the vertical offset of shape from its top row, in unit of pixels. |
| [setTopCM](../../asposecells.api/shape/#settopcm)(float) | Represents the vertical offset of shape from its top row, in unit of centimeters. |
| [setTopInShape](../../asposecells.api/shape/#settopinshape)(int) | Represents the vertical offset of shape from the top border of the parent shape, in unit of 1/4000 of height of the parent shape. |
| [setTopInch](../../asposecells.api/shape/#settopinch)(float) | Represents the vertical offset of shape from its top row, in unit of inches. |
| [setTopToCorner](../../asposecells.api/shape/#settoptocorner)(int) | Sets the vertical offset of shape from worksheet top border, in unit of pixels. |
| [setUpperDeltaX](../../asposecells.api/shape/#setupperdeltax)(int) | Sets the shape's horizontal offset from its upper left corner column. |
| [setUpperDeltaY](../../asposecells.api/shape/#setupperdeltay)(int) | Sets the shape's vertical offset from its upper left corner row. |
| [setUpperLeftColumn](../../asposecells.api/shape/#setupperleftcolumn)(int) | Represents upper left corner column index. |
| [setUpperLeftRow](../../asposecells.api/shape/#setupperleftrow)(int) | Represents the top row index. |
| [setWidth](../../asposecells.api/shape/#setwidth)(int) | Represents the width of shape, in unit of pixels. |
| [setWidthCM](../../asposecells.api/shape/#setwidthcm)(float) | Represents the width of the shape, in unit of centimeters. |
| [setWidthInShape](../../asposecells.api/shape/#setwidthinshape)(int) | Represents the width of the shape, in unit of 1/4000 of the parent shape. |
| [setWidthInch](../../asposecells.api/shape/#setwidthinch)(float) | Represents the width of the shape, in unit of inch. |
| [setWidthPt](../../asposecells.api/shape/#setwidthpt)(float) | Represents the width of the shape, in unit of point. |
| [setWidthScale](../../asposecells.api/shape/#setwidthscale)(int) | Sets the width scale, in unit of percent of the original picture width. If the shape is not picture ,the WidthScale property only returns 100; |
| [setX](../../asposecells.api/shape/#setx)(int) | Sets the horizontal offset of shape from worksheet left border,in unit of pixels. |
| [setY](../../asposecells.api/shape/#sety)(int) | Sets the vertical offset of shape from worksheet top border,in unit of pixels. |
| [setZOrderPosition](../../asposecells.api/shape/#setzorderposition)(int) | Returns the position of a shape in the z-order. |
| [toFrontOrBack](../../asposecells.api/shape/#tofrontorback)(int) | Brings the shape to the front or sends the shape to back. |
| [toImage](../../asposecells.api/shape/#toimage)(OutputStream, ImageFormat) | Creates the shape image and saves it to a stream in the specified format. |
| [toImage](../../asposecells.api/shape/#toimage)(str, ImageOrPrintOptions) | Saves the shape to a file. |
| [toImage](../../asposecells.api/shape/#toimage)(OutputStream, ImageOrPrintOptions) | Saves the shape to a stream. |
| [updateSelectedValue](../../asposecells.api/shape/#updateselectedvalue)() | Update the selected value by the value of the linked cell. |

### getAutoLoad() {#getautoload}

Specifies whether the host application for the embedded object shall be called to load the object data automatically when the parent workbook is opened.

```python
def getAutoLoad(self) -> bool
```

**Returns:** bool

### getAutoUpdate() {#getautoupdate}

Specifies whether the link to the OleObject is automatically updated or not.

```python
def getAutoUpdate(self) -> bool
```

**Returns:** bool

### getClassIdentifier() {#getclassidentifier}

Gets the class identifier of the embedded object. It means which application opens the embedded file.

```python
def getClassIdentifier(self) -> list[int]
```

**Returns:** list[int]

### getDisplayAsIcon() {#getdisplayasicon}

True if the specified object is displayed as an icon and the image will not be auto changed.

```python
def getDisplayAsIcon(self) -> bool
```

**Returns:** bool

### getFileFormatType() {#getfileformattype}

Gets the file type of the embedded ole object data See FileFormatType

```python
def getFileFormatType(self) -> int
```

**Returns:** int

### getFullObjectBin() {#getfullobjectbin}

Gets the full embedded ole object binary data in the template file.

```python
def getFullObjectBin(self) -> list[int]
```

**Returns:** list[int]

### getImageData() {#getimagedata}

Represents image of ole object as byte array.

```python
def getImageData(self) -> list[int]
```

**Returns:** list[int]

### getImageSourceFullName() {#getimagesourcefullname}

Gets the path and name of the source file for the linked image.

```python
def getImageSourceFullName(self) -> str
```

**Returns:** str

### getImageType() {#getimagetype}

Gets the image format of the ole object. See ImageType

```python
def getImageType(self) -> int
```

**Returns:** int

### getLabel() {#getlabel}

Gets the display label of the linked ole object.

```python
def getLabel(self) -> str
```

**Returns:** str

### getObjectData() {#getobjectdata}

Represents embedded ole object data as byte array.

```python
def getObjectData(self) -> list[int]
```

**Returns:** list[int]

### getObjectSourceFullName() {#getobjectsourcefullname}

Returns the source full name of the source file for the linked OLE object.

```python
def getObjectSourceFullName(self) -> str
```

**Returns:** str

### getProgID() {#getprogid}

Gets the ProgID of the OLE object.

```python
def getProgID(self) -> str
```

**Returns:** str

### isAutoSize() {#isautosize}

True indicates that the size of the ole object will be auto changed as the size of snapshot of the embedded content when the ole object is activated.

```python
def isAutoSize(self) -> bool
```

**Returns:** bool

### isLink() {#islink}

Returns true if the OleObject links to the file.

```python
def isLink(self) -> bool
```

**Returns:** bool

### setAutoLoad(bool) {#setautoload}

Specifies whether the host application for the embedded object shall be called to load the object data automatically when the parent workbook is opened.

```python
def setAutoLoad(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setAutoSize(bool) {#setautosize}

True indicates that the size of the ole object will be auto changed as the size of snapshot of the embedded content when the ole object is activated.

```python
def setAutoSize(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setAutoUpdate(bool) {#setautoupdate}

Specifies whether the link to the OleObject is automatically updated or not.

```python
def setAutoUpdate(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setClassIdentifier(list[int]) {#setclassidentifier}

Sets the class identifier of the embedded object. It means which application opens the embedded file.

```python
def setClassIdentifier(self, value : list[int]) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | list[int] |  |

**Returns:** None

### setDisplayAsIcon(bool) {#setdisplayasicon}

True if the specified object is displayed as an icon and the image will not be auto changed.

```python
def setDisplayAsIcon(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setEmbeddedObject(bool, list[int], str, bool, str) {#setembeddedobject}

Sets embedded object data.

```python
def setEmbeddedObject(self, linkToFile : bool, objectData : list[int], sourceFileName : str, displayAsIcon : bool, label : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| linkToFile | bool | Indicates whether the object links to the file. If true, the parameter objectData is ignored. |
| objectData | list[int] | The embedded object data. |
| sourceFileName | str | The file name. |
| displayAsIcon | bool | Indicates whether diplaying object as an icon. |
| label | str | The icon label. Only works when displayAsIcon as true. |

**Returns:** None

### setEmbeddedObject(bool, list[int], str, bool, str, bool) {#setembeddedobject_1}

Sets embedded object data.

```python
def setEmbeddedObject(self, linkToFile : bool, objectData : list[int], sourceFileName : str, displayAsIcon : bool, label : str, updateIcon : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| linkToFile | bool | Indicates whether the object links to the file. If true, the parameter objectData is ignored. |
| objectData | list[int] | The embedded object data. |
| sourceFileName | str | The file name. |
| displayAsIcon | bool | Indicates whether diplaying object as an icon. |
| label | str | The icon label. Only works when displayAsIcon as true. |
| updateIcon | bool | Indicates whether automatically updating icon. |

**Returns:** None

### setFileFormatType(int) {#setfileformattype}

Sets the file type of the embedded ole object data See FileFormatType

```python
def setFileFormatType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setImageData(list[int]) {#setimagedata}

Represents image of ole object as byte array.

```python
def setImageData(self, value : list[int]) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | list[int] |  |

**Returns:** None

### setImageSourceFullName(str) {#setimagesourcefullname}

Sets the path and name of the source file for the linked image.

```python
def setImageSourceFullName(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setLabel(str) {#setlabel}

Sets the display label of the linked ole object.

```python
def setLabel(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setLink(bool) {#setlink}

Returns true if the OleObject links to the file.

```python
def setLink(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setNativeSourceFullName(str) {#setnativesourcefullname}

Sets the ole native source full file name with path.

```python
def setNativeSourceFullName(self, sourceFullName : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| sourceFullName | str | the ole native source full file name |

**Returns:** None

### setObjectData(list[int]) {#setobjectdata}

Represents embedded ole object data as byte array.

```python
def setObjectData(self, value : list[int]) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | list[int] |  |

**Returns:** None

### setObjectSourceFullName(str) {#setobjectsourcefullname}

Returns the source full name of the source file for the linked OLE object.

```python
def setObjectSourceFullName(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setProgID(str) {#setprogid}

Sets the ProgID of the OLE object.

```python
def setProgID(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### See Also

* class [Shape](../shape/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

