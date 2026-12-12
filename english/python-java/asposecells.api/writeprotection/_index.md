---
title: "WriteProtection Class"
linktitle: "WriteProtection"
articleTitle: "WriteProtection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.WriteProtection class. Specifies write protection settings for a workbook."
type: docs
weight: 8290
url: "/python-java/asposecells.api/writeprotection/"
keywords: "WriteProtection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## WriteProtection class

Specifies write protection settings for a workbook.

```python
class WriteProtection
```

## Methods

| Name | Description |
| --- | --- |
| [getAuthor](#getauthor)() | Gets the author. |
| [getPassword](#getpassword)() | Sets the protected password to modify the file. |
| [getRecommendReadOnly](#getrecommendreadonly)() | Indicates if the Read Only Recommended option is selected. |
| [isWriteProtected](#iswriteprotected)() | Indicates whether this workbook is write protected. |
| [setAuthor](#setauthor)(str) | Sets the author. |
| [setPassword](#setpassword)(str) | Sets the protected password to modify the file. |
| [setRecommendReadOnly](#setrecommendreadonly)(bool) | Indicates if the Read Only Recommended option is selected. |
| [validatePassword](#validatepassword)(str) | Returns true if the specified password is the same as the write-protection password the file was protected with. |

### getAuthor() {#getauthor}

Gets the author.

```python
def getAuthor(self) -> str
```

**Returns:** str

### getPassword() {#getpassword}

Sets the protected password to modify the file.

```python
def getPassword(self) -> str
```

**Returns:** str

### getRecommendReadOnly() {#getrecommendreadonly}

Indicates if the Read Only Recommended option is selected.

```python
def getRecommendReadOnly(self) -> bool
```

**Returns:** bool

### isWriteProtected() {#iswriteprotected}

Indicates whether this workbook is write protected.

```python
def isWriteProtected(self) -> bool
```

**Returns:** bool

### setAuthor(str) {#setauthor}

Sets the author.

```python
def setAuthor(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setPassword(str) {#setpassword}

Sets the protected password to modify the file.

```python
def setPassword(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setRecommendReadOnly(bool) {#setrecommendreadonly}

Indicates if the Read Only Recommended option is selected.

```python
def setRecommendReadOnly(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### validatePassword(str) {#validatepassword}

Returns true if the specified password is the same as the write-protection password the file was protected with.

```python
def validatePassword(self, password : str) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| password | str | The specified password. |

**Returns:** bool

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

