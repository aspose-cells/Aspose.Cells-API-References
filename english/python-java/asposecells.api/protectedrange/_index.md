---
title: "ProtectedRange Class"
linktitle: "ProtectedRange"
articleTitle: "ProtectedRange"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.ProtectedRange class. A specified range to be allowed to edit when the sheet protection is ON."
type: docs
weight: 5720
url: "/python-java/asposecells.api/protectedrange/"
keywords: "ProtectedRange, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## ProtectedRange class

A specified range to be allowed to edit when the sheet protection is ON.

```python
class ProtectedRange
```

## Methods

| Name | Description |
| --- | --- |
| [addArea](#addarea)(int, int, int, int) | Adds a referred area to this |
| [getAreas](#getareas)() | Gets all referred areas. |
| [getCellArea](#getcellarea)() | Gets the ProtectedRange.getCellArea() object represents the cell area to be protected. |
| [getName](#getname)() | Gets the Range title. This is used as a descriptor, not as a named range definition. |
| [getPassword](#getpassword)() | Represents the password to protect the range. |
| [getSecurityDescriptor](#getsecuritydescriptor)() | The security descriptor defines user accounts who may edit this range without providing a password to access the range. |
| [isProtectedWithPassword](#isprotectedwithpassword)() | Indicates whether the worksheets is protected with password. |
| [setName](#setname)(str) | Gets the Range title. This is used as a descriptor, not as a named range definition. |
| [setPassword](#setpassword)(str) | Represents the password to protect the range. |
| [setSecurityDescriptor](#setsecuritydescriptor)(str) | The security descriptor defines user accounts who may edit this range without providing a password to access the range. |

### addArea(int, int, int, int) {#addarea}

Adds a referred area to this

```python
def addArea(self, startRow : int, startColumn : int, endRow : int, endColumn : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| startRow | int | The start row. |
| startColumn | int | The start column. |
| endRow | int | The end row. |
| endColumn | int | The end column. |

**Returns:** None

### getAreas() {#getareas}

Gets all referred areas.

```python
def getAreas(self) -> list[CellArea]
```

**Returns:** list[CellArea]

### getCellArea() {#getcellarea}

Gets the ProtectedRange.getCellArea() object represents the cell area to be protected.

```python
def getCellArea(self) -> CellArea
```

**Returns:** [CellArea](../../../asposecells.api/cellarea/)

### getName() {#getname}

Gets the Range title. This is used as a descriptor, not as a named range definition.

```python
def getName(self) -> str
```

**Returns:** str

### getPassword() {#getpassword}

Represents the password to protect the range.

```python
def getPassword(self) -> str
```

**Returns:** str

### getSecurityDescriptor() {#getsecuritydescriptor}

The security descriptor defines user accounts who may edit this range without providing a password to access the range.

```python
def getSecurityDescriptor(self) -> str
```

**Returns:** str

### isProtectedWithPassword() {#isprotectedwithpassword}

Indicates whether the worksheets is protected with password.

```python
def isProtectedWithPassword(self) -> bool
```

**Returns:** bool

### setName(str) {#setname}

Gets the Range title. This is used as a descriptor, not as a named range definition.

```python
def setName(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setPassword(str) {#setpassword}

Represents the password to protect the range.

```python
def setPassword(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setSecurityDescriptor(str) {#setsecuritydescriptor}

The security descriptor defines user accounts who may edit this range without providing a password to access the range.

```python
def setSecurityDescriptor(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

