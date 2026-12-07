---
title: "ShapeCollection Class"
linktitle: "ShapeCollection"
articleTitle: "ShapeCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.ShapeCollection class. Represents all the shape in a worksheet/chart."
type: docs
weight: 6410
url: "/python-java/asposecells.api/shapecollection/"
keywords: "ShapeCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## ShapeCollection class

Represents all the shape in a worksheet/chart.

```python
class ShapeCollection : CollectionBase
```

## Methods

| Name | Description |
| --- | --- |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [addActiveXControl](#addactivexcontrol)(int, int, int, int, int, int, int) | Creates an Activex Control. |
| [addArc](#addarc)(int, int, int, int, int, int) | Adds a ArcShape to the worksheet. |
| [addAutoShape](#addautoshape)(int, int, int, int, int, int, int) | Adds a AutoShape to the worksheet. |
| [addAutoShapeInChart](#addautoshapeinchart)(int, int, int, int, int) | Adds a AutoShape to the chart. |
| [addButton](#addbutton)(int, int, int, int, int, int) | Adds a Button to the worksheet. |
| [addCheckBox](#addcheckbox)(int, int, int, int, int, int) | Adds a checkbox to the worksheet. |
| [addComboBox](#addcombobox)(int, int, int, int, int, int) | Adds a ComboBox to the worksheet. |
| [addCopy](#addcopy)(Shape, int, int, int, int) | Adds and copy a shape to the worksheet. |
| [addCopy](#addcopy_1)(Shape, int, int, int, int, CopyOptions) | Adds and copy a shape to the worksheet. |
| [addEquation](#addequation)(int, int, int, int, int, int) | Adds an equation object to the worksheet. |
| [addFreeFloatingShape](#addfreefloatingshape)(int, int, int, int, int, list[int], bool) | Adds a free floating shape to the worksheet.Only applies for line/image shape. |
| [addFreeform](#addfreeform)(int, int, int, int, int, int, list[ShapePath]) | Adds a freeform shape to the worksheet. |
| [addGroupBox](#addgroupbox)(int, int, int, int, int, int) | Adds a GroupBox to the worksheet. |
| [addIcons](#addicons)(int, int, int, int, int, int, list[int], list[int]) | Adds svg image. |
| [addLaTeXEquation](#addlatexequation)(int, int, int, int, int, int, str) | Adds an equation object to the worksheet using LaTeX format strings. |
| [addLabel](#addlabel)(int, int, int, int, int, int) | Adds a Label to the worksheet. |
| [addLabelInChart](#addlabelinchart)(int, int, int, int) | Adds a label to the chart. |
| [addLine](#addline)(int, int, int, int, int, int) | Adds a LineShape to the worksheet. |
| [addLinkedPicture](#addlinkedpicture)(int, int, int, int, str) | Add a linked picture. |
| [addListBox](#addlistbox)(int, int, int, int, int, int) | Adds a ListBox to the worksheet. |
| [addOleObject](#addoleobject)(int, int, int, int, int, int, list[int]) | Adds an OleObject. |
| [addOleObjectWithLinkedImage](#addoleobjectwithlinkedimage)(int, int, int, int, str) | Add a linked picture. |
| [addOval](#addoval)(int, int, int, int, int, int) | Adds a Oval to the worksheet. |
| [addPicture](#addpicture)(int, int, int, int, InputStream) | Adds a picture to the collection. |
| [addPicture](#addpicture_1)(int, int, InputStream, int, int) | Adds a picture to the collection. |
| [addPictureInChart](#addpictureinchart)(int, int, InputStream, int, int) | Adds a picture to the chart. |
| [addRadioButton](#addradiobutton)(int, int, int, int, int, int) | Adds a RadioButton to the worksheet. |
| [addRectangle](#addrectangle)(int, int, int, int, int, int) | Adds a RectangleShape to the worksheet. |
| [addScrollBar](#addscrollbar)(int, int, int, int, int, int) | Adds a ScrollBar to the worksheet. |
| [addShape](#addshape)(int, int, int, int, int, int, int) | Adds a Shape to the worksheet. |
| [addShapeInChart](#addshapeinchart)(int, int, int, int, int, int, list[int]) | Add a shape to chart .All unit is 1/4000 of chart area. |
| [addShapeInChart](#addshapeinchart_1)(int, int, int, int, int, int) | Add a shape to chart .All unit is 1/4000 of chart area. |
| [addShapeInChartByScale](#addshapeinchartbyscale)(int, int, float, float, float, float) | Add a shape to chart. All unit is percent scale of chart area. |
| [addShapeInChartByScale](#addshapeinchartbyscale_1)(int, int, float, float, float, float, list[int]) | Add a shape to chart .All unit is 1/4000 of chart area. |
| [addSignatureLine](#addsignatureline)(int, int, SignatureLine) | Adds a Signature Line to the worksheet. |
| [addSpinner](#addspinner)(int, int, int, int, int, int) | Adds a Spinner to the worksheet. |
| [addSvg](#addsvg)(int, int, int, int, int, int, list[int], list[int]) | Adds svg image. |
| [addTextBox](#addtextbox)(int, int, int, int, int, int) | Adds a text box to the worksheet. |
| [addTextBoxInChart](#addtextboxinchart)(int, int, int, int) | Adds a textbox to the chart. |
| [addTextEffect](#addtexteffect)(int, str, str, int, bool, bool, int, int, int, int, int, int) | Inserts a WordArt object. |
| [addTextEffectInChart](#addtexteffectinchart)(int, str, str, int, bool, bool, int, int, int, int) | Inserts a WordArt object to the chart |
| [addWordArt](#addwordart)(int, str, int, int, int, int, int, int) | Adds preset WordArt since Excel 2007.s |
| [clear](#clear)() | Clear all shapes in the worksheet. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [copyCommentsInRange](#copycommentsinrange)(ShapeCollection, CellArea, int, int) | Copy all comments in the range. |
| [copyInRange](#copyinrange)(ShapeCollection, CellArea, int, int, bool) | Copy shapes in the range to destination range. |
| [deleteInRange](#deleteinrange)(CellArea) | Delete shapes in the range.Comment shapes will not be deleted. |
| [deleteShape](#deleteshape)(Shape) | Delete a shape. If the shape is in the group or is a comment shape, it will not be deleted. |
| [find](#find)(str, int, FindOptions) | Find shape by text |
| [get](#get)(int) | Gets the Shape object at the specific index in the list. |
| [get](#get_1)(str) | Gets the Shape object by the name of the shape. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [group](#group)(list[Shape]) | Group the shapes. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [remove](#remove)(Shape) | Remove the shape. |
| [removeAt](#removeat)(int) | Remove the shape. |
| [ungroup](#ungroup)(GroupShape) | Ungroups the shape items. |
| [updateSelectedValue](#updateselectedvalue)() | Update the selected value by the value of the linked cell or range of the shape. |

### addActiveXControl(int, int, int, int, int, int, int) {#addactivexcontrol}

Creates an Activex Control.

```python
def addActiveXControl(self, type : int, topRow : int, top : int, leftColumn : int, left : int, width : int, height : int) -> Shape
```

| Parameter | Type | Description |
| --- | --- | --- |
| type | int | ControlType. The type of the control. |
| topRow | int | Upper left row index. |
| top | int | Represents the vertical offset of Shape from its left row, in unit of pixel. |
| leftColumn | int | Upper left column index. |
| left | int | Represents the horizontal offset of Shape from its left column, in unit of pixel. |
| width | int | Represents the width of Shape, in unit of pixel. |
| height | int | Represents the height of Shape, in unit of pixel. |

**Returns:** [Shape](../../../asposecells.api/shape/)

### addArc(int, int, int, int, int, int) {#addarc}

Adds a ArcShape to the worksheet.

```python
def addArc(self, topRow : int, top : int, leftColumn : int, left : int, height : int, width : int) -> ArcShape
```

| Parameter | Type | Description |
| --- | --- | --- |
| topRow | int | Upper left row index. |
| top | int | Represents the vertical offset of ArcShape from its left row, in unit of pixel. |
| leftColumn | int | Upper left column index. |
| left | int | Represents the horizontal offset of ArcShape from its left column, in unit of pixel. |
| height | int | Represents the height of ArcShape, in unit of pixel. |
| width | int | Represents the width of ArcShape, in unit of pixel. |

**Returns:** A ArcShape object.

### addAutoShape(int, int, int, int, int, int, int) {#addautoshape}

Adds a AutoShape to the worksheet.

```python
def addAutoShape(self, type : int, topRow : int, top : int, leftColumn : int, left : int, height : int, width : int) -> Shape
```

| Parameter | Type | Description |
| --- | --- | --- |
| type | int | AutoShapeType. Auto shape type. |
| topRow | int | Upper left row index. |
| top | int | Represents the vertical offset of Shape from its left row, in unit of pixel. |
| leftColumn | int | Upper left column index. |
| left | int | Represents the horizontal offset of Shape from its left column, in unit of pixel. |
| height | int | Represents the height of Shape, in unit of pixel. |
| width | int | Represents the width of Shape, in unit of pixel. |

**Returns:** A Shape object.

### addAutoShapeInChart(int, int, int, int, int) {#addautoshapeinchart}

Adds a AutoShape to the chart.

```python
def addAutoShapeInChart(self, type : int, top : int, left : int, height : int, width : int) -> Shape
```

| Parameter | Type | Description |
| --- | --- | --- |
| type | int | AutoShapeType. Auto shape type. |
| top | int | Represents the vertical offset of textbox from the upper left corner in units of 1/4000 of the chart area. |
| left | int | Represents the vertical offset of textbox from the upper left corner in units of 1/4000 of the chart area. |
| height | int | Represents the height of textbox, in units of 1/4000 of the chart area. |
| width | int | Represents the width of textbox, in units of 1/4000 of the chart area. |

**Returns:** Returns a shape object.

### addButton(int, int, int, int, int, int) {#addbutton}

Adds a Button to the worksheet.

```python
def addButton(self, topRow : int, top : int, leftColumn : int, left : int, height : int, width : int) -> Button
```

| Parameter | Type | Description |
| --- | --- | --- |
| topRow | int | Upper left row index. |
| top | int | Represents the vertical offset of Button from its left row, in unit of pixel. |
| leftColumn | int | Upper left column index. |
| left | int | Represents the horizontal offset of Button from its left column, in unit of pixel. |
| height | int | Represents the height of Button, in unit of pixel. |
| width | int | Represents the width of Button, in unit of pixel. |

**Returns:** A Button object.

### addCheckBox(int, int, int, int, int, int) {#addcheckbox}

Adds a checkbox to the worksheet.

```python
def addCheckBox(self, topRow : int, top : int, leftColumn : int, left : int, height : int, width : int) -> CheckBox
```

| Parameter | Type | Description |
| --- | --- | --- |
| topRow | int | Upper left row index. |
| top | int | Represents the vertical offset of checkbox from its top row, in unit of pixel. |
| leftColumn | int | Upper left column index. |
| left | int | Represents the horizontal offset of textbox from its left column, in unit of pixel. |
| height | int | Height of textbox, in unit of pixel. |
| width | int | Width of textbox, in unit of pixel. |

**Returns:** The new CheckBox object index.

### addComboBox(int, int, int, int, int, int) {#addcombobox}

Adds a ComboBox to the worksheet.

```python
def addComboBox(self, topRow : int, top : int, leftColumn : int, left : int, height : int, width : int) -> ComboBox
```

| Parameter | Type | Description |
| --- | --- | --- |
| topRow | int | Upper left row index. |
| top | int | Represents the vertical offset of ComboBox from its left row, in unit of pixel. |
| leftColumn | int | Upper left column index. |
| left | int | Represents the horizontal offset of ComboBox from its left column, in unit of pixel. |
| height | int | Represents the height of ComboBox, in unit of pixel. |
| width | int | Represents the width of ComboBox, in unit of pixel. |

**Returns:** A ComboBox object.

### addCopy(Shape, int, int, int, int) {#addcopy}

Adds and copy a shape to the worksheet.

```python
def addCopy(self, sourceShape : Shape, topRow : int, top : int, leftColumn : int, left : int) -> Shape
```

| Parameter | Type | Description |
| --- | --- | --- |
| sourceShape | Shape | Source shape. |
| topRow | int | The top row index. |
| top | int | Represents the vertical offset from its top row, in unit of pixel. |
| leftColumn | int | The left column index. |
| left | int | Represents the horizontal offset from its left column, in unit of pixel. |

**Returns:** The new Shape object.

### addCopy(Shape, int, int, int, int, CopyOptions) {#addcopy_1}

Adds and copy a shape to the worksheet.

```python
def addCopy(self, sourceShape : Shape, topRow : int, top : int, leftColumn : int, left : int, copyOptions : CopyOptions) -> Shape
```

| Parameter | Type | Description |
| --- | --- | --- |
| sourceShape | Shape | Source shape. |
| topRow | int | The top row index. |
| top | int | Represents the vertical offset from its top row, in unit of pixel. |
| leftColumn | int | The left column index. |
| left | int | Represents the horizontal offset from its left column, in unit of pixel. |
| copyOptions | CopyOptions | The options of copying shapes. |

**Returns:** The new Shape object.

### addEquation(int, int, int, int, int, int) {#addequation}

Adds an equation object to the worksheet.

```python
def addEquation(self, topRow : int, top : int, leftColumn : int, left : int, height : int, width : int) -> TextBox
```

| Parameter | Type | Description |
| --- | --- | --- |
| topRow | int | The top row index. |
| top | int | The vertical offset its top row, in unit of pixel. |
| leftColumn | int | The left column index. |
| left | int | The horizontal offset from its left column, in unit of pixel. |
| height | int | The height of equation, in unit of pixel. |
| width | int | The width of equation, in unit of pixel. |

**Returns:** [TextBox](../../../asposecells.api/textbox/)

### addFreeFloatingShape(int, int, int, int, int, list[int], bool) {#addfreefloatingshape}

Adds a free floating shape to the worksheet.Only applies for line/image shape.

```python
def addFreeFloatingShape(self, type : int, top : int, left : int, height : int, width : int, imageData : list[int], isOriginalSize : bool) -> Shape
```

| Parameter | Type | Description |
| --- | --- | --- |
| type | int | MsoDrawingType. The shape type. |
| top | int | Represents the vertical offset of shape from the worksheet's top row, in unit of pixel. |
| left | int | Represents the horizontal offset of shape from the worksheet's left column, in unit of pixel. |
| height | int | Represents the height of LineShape, in unit of pixel. |
| width | int | Represents the width of LineShape, in unit of pixel. |
| imageData | list[int] | The image data,only applies for the picture. |
| isOriginalSize | bool | Whether the shape use original size if the shape is image. |

**Returns:** [Shape](../../../asposecells.api/shape/)

### addFreeform(int, int, int, int, int, int, list[ShapePath]) {#addfreeform}

Adds a freeform shape to the worksheet.

```python
def addFreeform(self, topRow : int, top : int, leftColumn : int, left : int, height : int, width : int, paths : list[ShapePath]) -> Shape
```

| Parameter | Type | Description |
| --- | --- | --- |
| topRow | int | Upper left row index. |
| top | int | Represents the vertical offset of freeform shape from its left row, in unit of pixel. |
| leftColumn | int | Upper left column index. |
| left | int | Represents the horizontal offset of freeform shape from its left column, in unit of pixel. |
| height | int | Represents the height of freeform shape, in unit of pixel. |
| width | int | Represents the width of freeform shape, in unit of pixel. |
| paths | list[ShapePath] | Represents a user-defined path |

**Returns:** A freeform shape.

### addGroupBox(int, int, int, int, int, int) {#addgroupbox}

Adds a GroupBox to the worksheet.

```python
def addGroupBox(self, topRow : int, top : int, leftColumn : int, left : int, height : int, width : int) -> GroupBox
```

| Parameter | Type | Description |
| --- | --- | --- |
| topRow | int | Upper left row index. |
| top | int | Represents the vertical offset of GroupBox from its left row, in unit of pixel. |
| leftColumn | int | Upper left column index. |
| left | int | Represents the horizontal offset of GroupBox from its left column, in unit of pixel. |
| height | int | Represents the height of GroupBox, in unit of pixel. |
| width | int | Represents the width of GroupBox, in unit of pixel. |

**Returns:** A GroupBox object.

### addIcons(int, int, int, int, int, int, list[int], list[int]) {#addicons}

Adds svg image.

```python
def addIcons(self, topRow : int, top : int, leftColumn : int, left : int, height : int, width : int, imageByteData : list[int], compatibleImageData : list[int]) -> Picture
```

| Parameter | Type | Description |
| --- | --- | --- |
| topRow | int | Upper left row index. |
| top | int | Represents the vertical offset of shape from its left row, in unit of pixel. |
| leftColumn | int | Upper left column index. |
| left | int | The horizontal offset of shape from its left column, in unit of pixel. |
| height | int | The height of shape, in unit of pixel. |
| width | int | The width of shape, in unit of pixel. |
| imageByteData | list[int] | The image byte data. |
| compatibleImageData | list[int] | Converted image data from svg in order to be compatible with Excel 2016 or lower versions. |

**Returns:** [Picture](../../../asposecells.api/picture/)

### addLaTeXEquation(int, int, int, int, int, int, str) {#addlatexequation}

Adds an equation object to the worksheet using LaTeX format strings.

```python
def addLaTeXEquation(self, topRow : int, top : int, leftColumn : int, left : int, height : int, width : int, latex : str) -> TextBox
```

| Parameter | Type | Description |
| --- | --- | --- |
| topRow | int | The top row index. |
| top | int | The vertical offset its top row, in unit of pixel. |
| leftColumn | int | The left column index. |
| left | int | The horizontal offset from its left column, in unit of pixel. |
| height | int | The height of equation, in unit of pixel. |
| width | int | The width of equation, in unit of pixel. |
| latex | str | LaTeX format string |

**Returns:** [TextBox](../../../asposecells.api/textbox/)

### addLabel(int, int, int, int, int, int) {#addlabel}

Adds a Label to the worksheet.

```python
def addLabel(self, topRow : int, top : int, leftColumn : int, left : int, height : int, width : int) -> Label
```

| Parameter | Type | Description |
| --- | --- | --- |
| topRow | int | Upper left row index. |
| top | int | Represents the vertical offset of Label from its left row, in unit of pixel. |
| leftColumn | int | Upper left column index. |
| left | int | Represents the horizontal offset of Label from its left column, in unit of pixel. |
| height | int | Represents the height of Label, in unit of pixel. |
| width | int | Represents the width of Label, in unit of pixel. |

**Returns:** A Label object.

### addLabelInChart(int, int, int, int) {#addlabelinchart}

Adds a label to the chart.

```python
def addLabelInChart(self, top : int, left : int, height : int, width : int) -> Label
```

| Parameter | Type | Description |
| --- | --- | --- |
| top | int | Represents the vertical offset of label from the upper left corner in units of 1/4000 of the chart area. |
| left | int | Represents the vertical offset of label from the upper left corner in units of 1/4000 of the chart area. |
| height | int | Represents the height of label, in units of 1/4000 of the chart area. |
| width | int | Represents the width of label, in units of 1/4000 of the chart area. |

**Returns:** A new Label object.

### addLine(int, int, int, int, int, int) {#addline}

Adds a LineShape to the worksheet.

```python
def addLine(self, topRow : int, top : int, leftColumn : int, left : int, height : int, width : int) -> LineShape
```

| Parameter | Type | Description |
| --- | --- | --- |
| topRow | int | Upper left row index. |
| top | int | Represents the vertical offset of LineShape from its left row, in unit of pixel. |
| leftColumn | int | Upper left column index. |
| left | int | Represents the horizontal offset of LineShape from its left column, in unit of pixel. |
| height | int | Represents the height of LineShape, in unit of pixel. |
| width | int | Represents the width of LineShape, in unit of pixel. |

**Returns:** A LineShape object.

### addLinkedPicture(int, int, int, int, str) {#addlinkedpicture}

Add a linked picture.

```python
def addLinkedPicture(self, topRow : int, leftColumn : int, height : int, width : int, sourceFullName : str) -> Picture
```

| Parameter | Type | Description |
| --- | --- | --- |
| topRow | int | Upper left row index. |
| leftColumn | int | Upper left column index. |
| height | int | The height of the shape. In unit of pixels |
| width | int | The width of the shape. In unit of pixels |
| sourceFullName | str |  |

**Returns:** Picture Picture object.

### addListBox(int, int, int, int, int, int) {#addlistbox}

Adds a ListBox to the worksheet.

```python
def addListBox(self, topRow : int, top : int, leftColumn : int, left : int, height : int, width : int) -> ListBox
```

| Parameter | Type | Description |
| --- | --- | --- |
| topRow | int | Upper left row index. |
| top | int | Represents the vertical offset of ListBox from its left row, in unit of pixel. |
| leftColumn | int | Upper left column index. |
| left | int | Represents the horizontal offset of ListBox from its left column, in unit of pixel. |
| height | int | Represents the height of ListBox, in unit of pixel. |
| width | int | Represents the width of ListBox, in unit of pixel. |

**Returns:** A ListBox object.

### addOleObject(int, int, int, int, int, int, list[int]) {#addoleobject}

Adds an OleObject.

```python
def addOleObject(self, topRow : int, top : int, leftColumn : int, left : int, height : int, width : int, imageData : list[int]) -> OleObject
```

| Parameter | Type | Description |
| --- | --- | --- |
| topRow | int |  |
| top | int |  |
| leftColumn | int |  |
| left | int |  |
| height | int |  |
| width | int |  |
| imageData | list[int] |  |

**Returns:** [OleObject](../../../asposecells.api/oleobject/)

### addOleObjectWithLinkedImage(int, int, int, int, str) {#addoleobjectwithlinkedimage}

Add a linked picture.

```python
def addOleObjectWithLinkedImage(self, topRow : int, leftColumn : int, height : int, width : int, sourceFullName : str) -> OleObject
```

| Parameter | Type | Description |
| --- | --- | --- |
| topRow | int | Upper left row index. |
| leftColumn | int | Upper left column index. |
| height | int | The height of the shape. In unit of pixels |
| width | int | The width of the shape. In unit of pixels |
| sourceFullName | str |  |

**Returns:** Picture Picture object.

### addOval(int, int, int, int, int, int) {#addoval}

Adds a Oval to the worksheet.

```python
def addOval(self, topRow : int, top : int, leftColumn : int, left : int, height : int, width : int) -> Oval
```

| Parameter | Type | Description |
| --- | --- | --- |
| topRow | int | Upper left row index. |
| top | int | Represents the vertical offset of Oval from its left row, in unit of pixel. |
| leftColumn | int | Upper left column index. |
| left | int | Represents the horizontal offset of Oval from its left column, in unit of pixel. |
| height | int | Represents the height of Oval, in unit of pixel. |
| width | int | Represents the width of Oval, in unit of pixel. |

**Returns:** A Oval object.

### addPicture(int, int, int, int, InputStream) {#addpicture}

Adds a picture to the collection.

```python
def addPicture(self, topRow : int, leftColumn : int, bottomRow : int, rightColumn : int, stream : InputStream) -> Picture
```

| Parameter | Type | Description |
| --- | --- | --- |
| topRow | int | Upper left row index. |
| leftColumn | int | Upper left column index. |
| bottomRow | int | Lower right row index |
| rightColumn | int | Lower right column index |
| stream | InputStream | Stream object which contains the image data. |

**Returns:** Picture Picture object.

### addPicture(int, int, InputStream, int, int) {#addpicture_1}

Adds a picture to the collection.

```python
def addPicture(self, topRow : int, leftColumn : int, stream : InputStream, widthScale : int, heightScale : int) -> Picture
```

| Parameter | Type | Description |
| --- | --- | --- |
| topRow | int | Upper left row index. |
| leftColumn | int | Upper left column index. |
| stream | InputStream | Stream object which contains the image data. |
| widthScale | int | Scale of image width, a percentage. |
| heightScale | int | Scale of image height, a percentage. |

**Returns:** Picture Picture object.

### addPictureInChart(int, int, InputStream, int, int) {#addpictureinchart}

Adds a picture to the chart.

```python
def addPictureInChart(self, top : int, left : int, stream : InputStream, widthScale : int, heightScale : int) -> Picture
```

| Parameter | Type | Description |
| --- | --- | --- |
| top | int | Represents the vertical offset of shape from the upper left corner in units of 1/4000 of the chart area. |
| left | int | Represents the horizontal offset of shape from the upper left corner in units of 1/4000 of the chart area. |
| stream | InputStream | Stream object which contains the image data. |
| widthScale | int | Scale of image width, a percentage. |
| heightScale | int | Scale of image height, a percentage. |

**Returns:** Returns a Picture object.

### addRadioButton(int, int, int, int, int, int) {#addradiobutton}

Adds a RadioButton to the worksheet.

```python
def addRadioButton(self, topRow : int, top : int, leftColumn : int, left : int, height : int, width : int) -> RadioButton
```

| Parameter | Type | Description |
| --- | --- | --- |
| topRow | int | Upper left row index. |
| top | int | Represents the vertical offset of RadioButton from its left row, in unit of pixel. |
| leftColumn | int | Upper left column index. |
| left | int | Represents the horizontal offset of RadioButton from its left column, in unit of pixel. |
| height | int | Represents the height of RadioButton, in unit of pixel. |
| width | int | Represents the width of RadioButton, in unit of pixel. |

**Returns:** A RadioButton object.

### addRectangle(int, int, int, int, int, int) {#addrectangle}

Adds a RectangleShape to the worksheet.

```python
def addRectangle(self, topRow : int, top : int, leftColumn : int, left : int, height : int, width : int) -> RectangleShape
```

| Parameter | Type | Description |
| --- | --- | --- |
| topRow | int | Upper left row index. |
| top | int | Represents the vertical offset of RectangleShape from its left row, in unit of pixel. |
| leftColumn | int | Upper left column index. |
| left | int | Represents the horizontal offset of RectangleShape from its left column, in unit of pixel. |
| height | int | Represents the height of RectangleShape, in unit of pixel. |
| width | int | Represents the width of RectangleShape, in unit of pixel. |

**Returns:** A RectangleShape object.

### addScrollBar(int, int, int, int, int, int) {#addscrollbar}

Adds a ScrollBar to the worksheet.

```python
def addScrollBar(self, topRow : int, top : int, leftColumn : int, left : int, height : int, width : int) -> ScrollBar
```

| Parameter | Type | Description |
| --- | --- | --- |
| topRow | int | Upper left row index. |
| top | int | Represents the vertical offset of ScrollBar from its left row, in unit of pixel. |
| leftColumn | int | Upper left column index. |
| left | int | Represents the horizontal offset of ScrollBar from its left column, in unit of pixel. |
| height | int | Represents the height of ScrollBar, in unit of pixel. |
| width | int | Represents the width of ScrollBar, in unit of pixel. |

**Returns:** A ScrollBar object.

### addShape(int, int, int, int, int, int, int) {#addshape}

Adds a Shape to the worksheet.

```python
def addShape(self, type : int, topRow : int, top : int, leftColumn : int, left : int, height : int, width : int) -> Shape
```

| Parameter | Type | Description |
| --- | --- | --- |
| type | int | MsoDrawingType. Mso drawing type. |
| topRow | int | Upper left row index. |
| top | int | Represents the vertical offset of Shape from its left row, in unit of pixel. |
| leftColumn | int | Upper left column index. |
| left | int | Represents the horizontal offset of Shape from its left column, in unit of pixel. |
| height | int | Represents the height of Shape, in unit of pixel. |
| width | int | Represents the width of Shape, in unit of pixel. |

**Returns:** A Shape object.

### addShapeInChart(int, int, int, int, int, int, list[int]) {#addshapeinchart}

Add a shape to chart .All unit is 1/4000 of chart area.

```python
def addShapeInChart(self, type : int, placement : int, left : int, top : int, right : int, bottom : int, imageData : list[int]) -> Shape
```

| Parameter | Type | Description |
| --- | --- | --- |
| type | int | MsoDrawingType. The drawing type. |
| placement | int | PlacementType. the placement type. |
| left | int | In unit of 1/4000 chart area width. |
| top | int | In unit of 1/4000 chart area height. |
| right | int | In unit of 1/4000 chart area width. |
| bottom | int | In unit of 1/4000 chart area height. |
| imageData | list[int] | If the shape is not a picture or ole object,imageData should be null. |

**Returns:** [Shape](../../../asposecells.api/shape/)

### addShapeInChart(int, int, int, int, int, int) {#addshapeinchart_1}

Add a shape to chart .All unit is 1/4000 of chart area.

```python
def addShapeInChart(self, type : int, placement : int, left : int, top : int, right : int, bottom : int) -> Shape
```

| Parameter | Type | Description |
| --- | --- | --- |
| type | int | MsoDrawingType. The drawing type. |
| placement | int | PlacementType. the placement type. |
| left | int | In unit of 1/4000 chart area width. |
| top | int | In unit of 1/4000 chart area height. |
| right | int | In unit of 1/4000 chart area width. |
| bottom | int | In unit of 1/4000 chart area height. |

**Returns:** [Shape](../../../asposecells.api/shape/)

### addShapeInChartByScale(int, int, float, float, float, float) {#addshapeinchartbyscale}

Add a shape to chart. All unit is percent scale of chart area.

```python
def addShapeInChartByScale(self, type : int, placement : int, left : float, top : float, right : float, bottom : float) -> Shape
```

| Parameter | Type | Description |
| --- | --- | --- |
| type | int | MsoDrawingType. The drawing type. |
| placement | int | PlacementType. the placement type. |
| left | float | Unit is percent scale of chart area width. |
| top | float | Unit is percent scale of chart area height. |
| right | float | Unit is percent scale of chart area width. |
| bottom | float | Unit is percent scale of chart area height. |

**Returns:** [Shape](../../../asposecells.api/shape/)

### addShapeInChartByScale(int, int, float, float, float, float, list[int]) {#addshapeinchartbyscale_1}

Add a shape to chart .All unit is 1/4000 of chart area.

```python
def addShapeInChartByScale(self, type : int, placement : int, left : float, top : float, right : float, bottom : float, imageData : list[int]) -> Shape
```

| Parameter | Type | Description |
| --- | --- | --- |
| type | int | MsoDrawingType. The drawing type. |
| placement | int | PlacementType. the placement type. |
| left | float | Unit is percent scale of chart area width. |
| top | float | Unit is percent scale of chart area height. |
| right | float | Unit is percent scale of chart area width. |
| bottom | float | Unit is percent scale of chart area height. |
| imageData | list[int] | If the shape is not a picture or ole object,imageData should be null. |

**Returns:** [Shape](../../../asposecells.api/shape/)

### addSignatureLine(int, int, SignatureLine) {#addsignatureline}

Adds a Signature Line to the worksheet.

```python
def addSignatureLine(self, topRow : int, leftColumn : int, signatureLine : SignatureLine) -> Picture
```

| Parameter | Type | Description |
| --- | --- | --- |
| topRow | int | Upper left row index. |
| leftColumn | int | Upper left column index. |
| signatureLine | SignatureLine | Represents a signature line object. |

**Returns:** [Picture](../../../asposecells.api/picture/)

### addSpinner(int, int, int, int, int, int) {#addspinner}

Adds a Spinner to the worksheet.

```python
def addSpinner(self, topRow : int, top : int, leftColumn : int, left : int, height : int, width : int) -> Spinner
```

| Parameter | Type | Description |
| --- | --- | --- |
| topRow | int | Upper left row index. |
| top | int | Represents the vertical offset of Spinner from its left row, in unit of pixel. |
| leftColumn | int | Upper left column index. |
| left | int | Represents the horizontal offset of Spinner from its left column, in unit of pixel. |
| height | int | Represents the height of Spinner, in unit of pixel. |
| width | int | Represents the width of Spinner, in unit of pixel. |

**Returns:** A Spinner object.

### addSvg(int, int, int, int, int, int, list[int], list[int]) {#addsvg}

Adds svg image.

```python
def addSvg(self, topRow : int, top : int, leftColumn : int, left : int, height : int, width : int, svgData : list[int], compatibleImageData : list[int]) -> Picture
```

| Parameter | Type | Description |
| --- | --- | --- |
| topRow | int | Upper left row index. |
| top | int | Represents the vertical offset of shape from its left row, in unit of pixel. |
| leftColumn | int | Upper left column index. |
| left | int | The horizontal offset of shape from its left column, in unit of pixel. |
| height | int | The height of shape, in unit of pixel. |
| width | int | The width of shape, in unit of pixel. |
| svgData | list[int] | The svg image data. |
| compatibleImageData | list[int] | Converted image data from svg in order to be compatible with Excel 2016 or lower versions. |

**Returns:** [Picture](../../../asposecells.api/picture/)

### addTextBox(int, int, int, int, int, int) {#addtextbox}

Adds a text box to the worksheet.

```python
def addTextBox(self, topRow : int, top : int, leftColumn : int, left : int, height : int, width : int) -> TextBox
```

| Parameter | Type | Description |
| --- | --- | --- |
| topRow | int | Upper left row index. |
| top | int | Represents the vertical offset of textbox from its top row, in unit of pixel. |
| leftColumn | int | Upper left column index. |
| left | int | Represents the horizontal offset of textbox from its left column, in unit of pixel. |
| height | int | Represents the height of textbox, in unit of pixel. |
| width | int | Represents the width of textbox, in unit of pixel. |

**Returns:** A TextBox object.

### addTextBoxInChart(int, int, int, int) {#addtextboxinchart}

Adds a textbox to the chart.

```python
def addTextBoxInChart(self, top : int, left : int, height : int, width : int) -> TextBox
```

| Parameter | Type | Description |
| --- | --- | --- |
| top | int | Represents the vertical offset of textbox from the upper left corner in units of 1/4000 of the chart area. |
| left | int | Represents the vertical offset of textbox from the upper left corner in units of 1/4000 of the chart area. |
| height | int | Represents the height of textbox, in units of 1/4000 of the chart area. |
| width | int | Represents the width of textbox, in units of 1/4000 of the chart area. |

**Returns:** A TextBox object.

### addTextEffect(int, str, str, int, bool, bool, int, int, int, int, int, int) {#addtexteffect}

Inserts a WordArt object.

```python
def addTextEffect(self, effect : int, text : str, fontName : str, size : int, fontBold : bool, fontItalic : bool, topRow : int, top : int, leftColumn : int, left : int, height : int, width : int) -> Shape
```

| Parameter | Type | Description |
| --- | --- | --- |
| effect | int | MsoPresetTextEffect. The mso preset text effect type. |
| text | str | The WordArt text. |
| fontName | str | The font name. |
| size | int | The font size |
| fontBold | bool | Indicates whether font is bold. |
| fontItalic | bool | Indicates whether font is italic. |
| topRow | int | Upper left row index. |
| top | int | Represents the vertical offset of shape from its left row, in unit of pixel. |
| leftColumn | int | Upper left column index. |
| left | int | Represents the horizontal offset of shape from its left column, in unit of pixel. |
| height | int | Represents the height of shape, in unit of pixel. |
| width | int | Represents the width of shape, in unit of pixel. |

**Returns:** Returns a Shape object that represents the new WordArt object.

### addTextEffectInChart(int, str, str, int, bool, bool, int, int, int, int) {#addtexteffectinchart}

Inserts a WordArt object to the chart

```python
def addTextEffectInChart(self, effect : int, text : str, fontName : str, size : int, fontBold : bool, fontItalic : bool, top : int, left : int, height : int, width : int) -> Shape
```

| Parameter | Type | Description |
| --- | --- | --- |
| effect | int | MsoPresetTextEffect. The mso preset text effect type. |
| text | str | The WordArt text. |
| fontName | str | The font name. |
| size | int | The font size |
| fontBold | bool | Indicates whether font is bold. |
| fontItalic | bool | Indicates whether font is italic. |
| top | int | Represents the vertical offset of shape from the upper left corner in units of 1/4000 of the chart area. |
| left | int | Represents the vertical offset of shape from the upper left corner in units of 1/4000 of the chart area. |
| height | int | Represents the height of shape, in units of 1/4000 of the chart area. |
| width | int | Represents the width of shape, in units of 1/4000 of the chart area. |

**Returns:** Returns a Shape object that represents the new WordArt object.

### addWordArt(int, str, int, int, int, int, int, int) {#addwordart}

Adds preset WordArt since Excel 2007.s

```python
def addWordArt(self, style : int, text : str, topRow : int, top : int, leftColumn : int, left : int, height : int, width : int) -> Shape
```

| Parameter | Type | Description |
| --- | --- | --- |
| style | int | PresetWordArtStyle. The preset WordArt Style. |
| text | str | The text. |
| topRow | int | Upper left row index. |
| top | int | Represents the vertical offset of shape from its left row, in unit of pixel. |
| leftColumn | int | Upper left column index. |
| left | int | Represents the horizontal offset of shape from its left column, in unit of pixel. |
| height | int | Represents the height of shape, in unit of pixel. |
| width | int | Represents the width of shape, in unit of pixel. |

**Returns:** [Shape](../../../asposecells.api/shape/)

### clear() {#clear}

Clear all shapes in the worksheet.

```python
def clear(self) -> None
```

**Returns:** None

### copyCommentsInRange(ShapeCollection, CellArea, int, int) {#copycommentsinrange}

Copy all comments in the range.

```python
def copyCommentsInRange(self, shapes : ShapeCollection, ca : CellArea, destRow : int, destColumn : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| shapes | ShapeCollection | The source shapes. |
| ca | CellArea | The source range. |
| destRow | int | The dest range start row. |
| destColumn | int | The dest range start column. |

**Returns:** None

### copyInRange(ShapeCollection, CellArea, int, int, bool) {#copyinrange}

Copy shapes in the range to destination range.

```python
def copyInRange(self, sourceShapes : ShapeCollection, ca : CellArea, destRow : int, destColumn : int, isContained : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| sourceShapes | ShapeCollection | Source shapes. |
| ca | CellArea | The source range. |
| destRow | int | The dest row index of the dest range. |
| destColumn | int | The dest column of the dest range. |
| isContained | bool | Whether only copy the shapes which are contained in the range. |

**Returns:** None

### deleteInRange(CellArea) {#deleteinrange}

Delete shapes in the range.Comment shapes will not be deleted.

```python
def deleteInRange(self, ca : CellArea) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| ca | CellArea | The range.If the shapes are contained in the range, they will be removed. |

**Returns:** None

### deleteShape(Shape) {#deleteshape}

Delete a shape. If the shape is in the group or is a comment shape, it will not be deleted.

```python
def deleteShape(self, shape : Shape) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| shape | Shape |  |

**Returns:** None

### find(str, int, FindOptions) {#find}

Find shape by text

```python
def find(self, what : str, previous : int, findOptions : FindOptions) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| what | str | The text to search for. |
| previous | int | The index of previous shape contains same text. -1 if searching from the start. |
| findOptions | FindOptions | Find options |

**Returns:** The index of found shape, -1 if no shape is found.

### get(int) {#get}

Gets the Shape object at the specific index in the list.

```python
def get(self, index : int) -> Shape
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The index. |

**Returns:** [Shape](../../../asposecells.api/shape/)

### get(str) {#get_1}

Gets the Shape object by the name of the shape.

```python
def get(self, name : str) -> Shape
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str | The name of the shape. |

**Returns:** [Shape](../../../asposecells.api/shape/)

### group(list[Shape]) {#group}

Group the shapes.

```python
def group(self, groupItems : list[Shape]) -> GroupShape
```

| Parameter | Type | Description |
| --- | --- | --- |
| groupItems | list[Shape] | the group items. |

**Returns:** Returns the group shape.

### remove(Shape) {#remove}

Remove the shape.

```python
def remove(self, shape : Shape) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| shape | Shape |  |

**Returns:** None

### removeAt(int) {#removeat}

Remove the shape.

```python
def removeAt(self, index : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The index of the shape. |

**Returns:** None

### ungroup(GroupShape) {#ungroup}

Ungroups the shape items.

```python
def ungroup(self, group : GroupShape) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| group | GroupShape | The group shape. |

**Returns:** None

### updateSelectedValue() {#updateselectedvalue}

Update the selected value by the value of the linked cell or range of the shape.

```python
def updateSelectedValue(self) -> None
```

**Returns:** None

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

