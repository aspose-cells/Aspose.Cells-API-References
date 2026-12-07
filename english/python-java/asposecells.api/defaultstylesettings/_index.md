---
title: "DefaultStyleSettings Class"
linktitle: "DefaultStyleSettings"
articleTitle: "DefaultStyleSettings"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.DefaultStyleSettings class. Settings for the default values of workbook's style properties."
type: docs
weight: 1860
url: "/python-java/asposecells.api/defaultstylesettings/"
keywords: "DefaultStyleSettings, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## DefaultStyleSettings class

Settings for the default values of workbook's style properties.

```python
class DefaultStyleSettings
```

## Methods

| Name | Description |
| --- | --- |
| [getBuiltInPreference](#getbuiltinpreference)() | Indicates whether property for number format is preferable when the style defines both built-in number and custom pattern. Default value is false, that means by default custom pattern will be used to format values as long as it is not empty for one style. |
| [getFontName](#getfontname)() | Gets the default font name for the workbook |
| [getFontSize](#getfontsize)() | Gets the default standard font size for the workbook. |
| [getHorizontalAlignment](#gethorizontalalignment)() | Gets the default value for horizontal alignment See TextAlignmentType |
| [getVerticalAlignment](#getverticalalignment)() | Gets the default value for vertical alignment See TextAlignmentType |
| [setBuiltInPreference](#setbuiltinpreference)(bool) | Indicates whether property for number format is preferable when the style defines both built-in number and custom pattern. Default value is false, that means by default custom pattern will be used to format values as long as it is not empty for one style. |
| [setFontName](#setfontname)(str) | Sets the default font name for the workbook |
| [setFontSize](#setfontsize)(float) | Sets the default standard font size for the workbook. |
| [setHorizontalAlignment](#sethorizontalalignment)(int) | Sets the default value for horizontal alignment See TextAlignmentType |
| [setVerticalAlignment](#setverticalalignment)(int) | Sets the default value for vertical alignment See TextAlignmentType |

### getBuiltInPreference() {#getbuiltinpreference}

Indicates whether property for number format is preferable when the style defines both built-in number and custom pattern. Default value is false, that means by default custom pattern will be used to format values as long as it is not empty for one style.

```python
def getBuiltInPreference(self) -> bool
```

**Returns:** bool

### getFontName() {#getfontname}

Gets the default font name for the workbook

```python
def getFontName(self) -> str
```

**Returns:** str

### getFontSize() {#getfontsize}

Gets the default standard font size for the workbook.

```python
def getFontSize(self) -> float
```

**Returns:** float

### getHorizontalAlignment() {#gethorizontalalignment}

Gets the default value for horizontal alignment See TextAlignmentType

```python
def getHorizontalAlignment(self) -> int
```

**Returns:** int

### getVerticalAlignment() {#getverticalalignment}

Gets the default value for vertical alignment See TextAlignmentType

```python
def getVerticalAlignment(self) -> int
```

**Returns:** int

### setBuiltInPreference(bool) {#setbuiltinpreference}

Indicates whether property for number format is preferable when the style defines both built-in number and custom pattern. Default value is false, that means by default custom pattern will be used to format values as long as it is not empty for one style.

```python
def setBuiltInPreference(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setFontName(str) {#setfontname}

Sets the default font name for the workbook

```python
def setFontName(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setFontSize(float) {#setfontsize}

Sets the default standard font size for the workbook.

```python
def setFontSize(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### setHorizontalAlignment(int) {#sethorizontalalignment}

Sets the default value for horizontal alignment See TextAlignmentType

```python
def setHorizontalAlignment(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setVerticalAlignment(int) {#setverticalalignment}

Sets the default value for vertical alignment See TextAlignmentType

```python
def setVerticalAlignment(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

