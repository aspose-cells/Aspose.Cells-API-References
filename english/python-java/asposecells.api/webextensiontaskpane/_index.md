---
title: "WebExtensionTaskPane Class"
linktitle: "WebExtensionTaskPane"
articleTitle: "WebExtensionTaskPane"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.WebExtensionTaskPane class. Represents a persisted taskpane object."
type: docs
weight: 8170
url: "/python-java/asposecells.api/webextensiontaskpane/"
keywords: "WebExtensionTaskPane, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## WebExtensionTaskPane class

Represents a persisted taskpane object.

```python
class WebExtensionTaskPane
```

## Methods

| Name | Description |
| --- | --- |
| [getDockState](#getdockstate)() | Gets the last-docked location of this taskpane object. |
| [getRow](#getrow)() | Gets the index, enumerating from the outside to the inside, of this taskpane among other persisted taskpanes docked in the same default location. |
| [getWebExtension](#getwebextension)() | Gets the web extension part associated with the taskpane instance |
| [getWidth](#getwidth)() | Gets the default width value for this taskpane instance. |
| [isLocked](#islocked)() | Indicates whether the taskpane is locked to the document in the UI and cannot be closed by the user. |
| [isVisible](#isvisible)() | Indicates whether the Task Pane shows as visible by default when the document opens. |
| [setDockState](#setdockstate)(str) | Sets the last-docked location of this taskpane object. |
| [setLocked](#setlocked)(bool) | Indicates whether the taskpane is locked to the document in the UI and cannot be closed by the user. |
| [setRow](#setrow)(int) | Sets the index, enumerating from the outside to the inside, of this taskpane among other persisted taskpanes docked in the same default location. |
| [setVisible](#setvisible)(bool) | Indicates whether the Task Pane shows as visible by default when the document opens. |
| [setWebExtension](#setwebextension)(WebExtension) | Sets the web extension part associated with the taskpane instance |
| [setWidth](#setwidth)(float) | Sets the default width value for this taskpane instance. |

### getDockState() {#getdockstate}

Gets the last-docked location of this taskpane object.

```python
def getDockState(self) -> str
```

**Returns:** str

### getRow() {#getrow}

Gets the index, enumerating from the outside to the inside, of this taskpane among other persisted taskpanes docked in the same default location.

```python
def getRow(self) -> int
```

**Returns:** int

### getWebExtension() {#getwebextension}

Gets the web extension part associated with the taskpane instance

```python
def getWebExtension(self) -> WebExtension
```

**Returns:** [WebExtension](../../../asposecells.api/webextension/)

### getWidth() {#getwidth}

Gets the default width value for this taskpane instance.

```python
def getWidth(self) -> float
```

**Returns:** float

### isLocked() {#islocked}

Indicates whether the taskpane is locked to the document in the UI and cannot be closed by the user.

```python
def isLocked(self) -> bool
```

**Returns:** bool

### isVisible() {#isvisible}

Indicates whether the Task Pane shows as visible by default when the document opens.

```python
def isVisible(self) -> bool
```

**Returns:** bool

### setDockState(str) {#setdockstate}

Sets the last-docked location of this taskpane object.

```python
def setDockState(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setLocked(bool) {#setlocked}

Indicates whether the taskpane is locked to the document in the UI and cannot be closed by the user.

```python
def setLocked(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setRow(int) {#setrow}

Sets the index, enumerating from the outside to the inside, of this taskpane among other persisted taskpanes docked in the same default location.

```python
def setRow(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setVisible(bool) {#setvisible}

Indicates whether the Task Pane shows as visible by default when the document opens.

```python
def setVisible(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setWebExtension(WebExtension) {#setwebextension}

Sets the web extension part associated with the taskpane instance

```python
def setWebExtension(self, value : WebExtension) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | WebExtension |  |

**Returns:** None

### setWidth(float) {#setwidth}

Sets the default width value for this taskpane instance.

```python
def setWidth(self, value : float) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

