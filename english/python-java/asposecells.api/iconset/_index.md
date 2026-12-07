---
title: "IconSet Class"
linktitle: "IconSet"
articleTitle: "IconSet"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.IconSet class. Describe the IconSet conditional formatting rule. This conditional formatting rule applies icons to cells according to their v..."
type: docs
weight: 3300
url: "/python-java/asposecells.api/iconset/"
keywords: "IconSet, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## IconSet class

Describe the IconSet conditional formatting rule. This conditional formatting rule applies icons to cells according to their values.

```python
class IconSet
```

## Methods

| Name | Description |
| --- | --- |
| [getCfIcons](#getcficons)() | Get theConditionalFormattingIcon from the collection |
| [getCfvos](#getcfvos)() | Get the CFValueObjects instance. |
| [getReverse](#getreverse)() | Gets the flag indicating whether to reverses the default order of the icons in this icon set. Default value is false. |
| [getShowValue](#getshowvalue)() | Gets the flag indicating whether to show the values of the cells on which this icon set is applied. Default value is true. |
| [getType](#gettype)() | Gets the icon set type to display. Setting the type will auto check if the current Cfvos's count is accord with the new type. If not accord, old Cfvos will be cleaned and default Cfvos will be added. See IconSetType |
| [isCustom](#iscustom)() | Indicates whether the icon set is custom. Default value is false. |
| [setReverse](#setreverse)(bool) | Sets the flag indicating whether to reverses the default order of the icons in this icon set. Default value is false. |
| [setShowValue](#setshowvalue)(bool) | Sets the flag indicating whether to show the values of the cells on which this icon set is applied. Default value is true. |
| [setType](#settype)(int) | Sets the icon set type to display. Setting the type will auto check if the current Cfvos's count is accord with the new type. If not accord, old Cfvos will be cleaned and default Cfvos will be added. See IconSetType |

### getCfIcons() {#getcficons}

Get theConditionalFormattingIcon from the collection

```python
def getCfIcons(self) -> ConditionalFormattingIconCollection
```

**Returns:** [ConditionalFormattingIconCollection](../../../asposecells.api/conditionalformattingiconcollection/)

### getCfvos() {#getcfvos}

Get the CFValueObjects instance.

```python
def getCfvos(self) -> ConditionalFormattingValueCollection
```

**Returns:** [ConditionalFormattingValueCollection](../../../asposecells.api/conditionalformattingvaluecollection/)

### getReverse() {#getreverse}

Gets the flag indicating whether to reverses the default order of the icons in this icon set. Default value is false.

```python
def getReverse(self) -> bool
```

**Returns:** bool

### getShowValue() {#getshowvalue}

Gets the flag indicating whether to show the values of the cells on which this icon set is applied. Default value is true.

```python
def getShowValue(self) -> bool
```

**Returns:** bool

### getType() {#gettype}

Gets the icon set type to display. Setting the type will auto check if the current Cfvos's count is accord with the new type. If not accord, old Cfvos will be cleaned and default Cfvos will be added. See IconSetType

```python
def getType(self) -> int
```

**Returns:** int

### isCustom() {#iscustom}

Indicates whether the icon set is custom. Default value is false.

```python
def isCustom(self) -> bool
```

**Returns:** bool

### setReverse(bool) {#setreverse}

Sets the flag indicating whether to reverses the default order of the icons in this icon set. Default value is false.

```python
def setReverse(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setShowValue(bool) {#setshowvalue}

Sets the flag indicating whether to show the values of the cells on which this icon set is applied. Default value is true.

```python
def setShowValue(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setType(int) {#settype}

Sets the icon set type to display. Setting the type will auto check if the current Cfvos's count is accord with the new type. If not accord, old Cfvos will be cleaned and default Cfvos will be added. See IconSetType

```python
def setType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

