---
title: "Hyperlink Class"
linktitle: "Hyperlink"
articleTitle: "Hyperlink"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.Hyperlink class. Encapsulates the object that represents a hyperlink."
type: docs
weight: 3250
url: "/python-java/asposecells.api/hyperlink/"
keywords: "Hyperlink, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## Hyperlink class

Encapsulates the object that represents a hyperlink.

```python
class Hyperlink
```

## Methods

| Name | Description |
| --- | --- |
| [delete](#delete)() | Deletes this hyperlink |
| [getAddress](#getaddress)() | Represents the address of a hyperlink. |
| [getArea](#getarea)() | Gets the range of hyperlink. |
| [getLinkType](#getlinktype)() | Gets the link type. See TargetModeType |
| [getScreenTip](#getscreentip)() | Returns or sets the ScreenTip text for the specified hyperlink. |
| [getTextToDisplay](#gettexttodisplay)() | Represents the text to be displayed for the specified hyperlink. The default value is the address of the hyperlink. |
| [setAddress](#setaddress)(str) | Represents the address of a hyperlink. |
| [setScreenTip](#setscreentip)(str) | Returns or sets the ScreenTip text for the specified hyperlink. |
| [setTextToDisplay](#settexttodisplay)(str) | Represents the text to be displayed for the specified hyperlink. The default value is the address of the hyperlink. |

### delete() {#delete}

Deletes this hyperlink

```python
def delete(self) -> None
```

**Returns:** None

### getAddress() {#getaddress}

Represents the address of a hyperlink.

```python
def getAddress(self) -> str
```

**Returns:** str

### getArea() {#getarea}

Gets the range of hyperlink.

```python
def getArea(self) -> CellArea
```

**Returns:** [CellArea](../../../asposecells.api/cellarea/)

### getLinkType() {#getlinktype}

Gets the link type. See TargetModeType

```python
def getLinkType(self) -> int
```

**Returns:** int

### getScreenTip() {#getscreentip}

Returns or sets the ScreenTip text for the specified hyperlink.

```python
def getScreenTip(self) -> str
```

**Returns:** str

### getTextToDisplay() {#gettexttodisplay}

Represents the text to be displayed for the specified hyperlink. The default value is the address of the hyperlink.

```python
def getTextToDisplay(self) -> str
```

**Returns:** str

### setAddress(str) {#setaddress}

Represents the address of a hyperlink.

```python
def setAddress(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setScreenTip(str) {#setscreentip}

Returns or sets the ScreenTip text for the specified hyperlink.

```python
def setScreenTip(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setTextToDisplay(str) {#settexttodisplay}

Represents the text to be displayed for the specified hyperlink. The default value is the address of the hyperlink.

```python
def setTextToDisplay(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

