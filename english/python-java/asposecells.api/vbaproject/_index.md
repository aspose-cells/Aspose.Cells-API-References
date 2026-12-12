---
title: "VbaProject Class"
linktitle: "VbaProject"
articleTitle: "VbaProject"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.VbaProject class. Represents the VBA project."
type: docs
weight: 7950
url: "/python-java/asposecells.api/vbaproject/"
keywords: "VbaProject, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## VbaProject class

Represents the VBA project.

```python
class VbaProject
```

## Methods

| Name | Description |
| --- | --- |
| [copy](#copy)(VbaProject) | Copy VBA project from other file. |
| [getCertRawData](#getcertrawdata)() | Gets certificate raw data if this VBA project is signed. |
| [getEncoding](#getencoding)() | Gets the encoding of VBA project. |
| [getIslockedForViewing](#getislockedforviewing)() | :deprecated: Use VbaProject.IsLockedForView property instead. |
| [getModules](#getmodules)() | Gets all VbaModule objects. |
| [getName](#getname)() | Gets the name of the VBA project. |
| [getReferences](#getreferences)() | Gets all references of VBA project. |
| [isLockedForView](#islockedforview)() | Indicates whether this VBA project is locked for view. If true,the codes could not be visible. |
| [isProtected](#isprotected)() | Indicates whether this VBA project is protected. |
| [isSigned](#issigned)() | Indicates whether VBAcode is signed or not. |
| [isValidSigned](#isvalidsigned)() | Indicates whether the signature of VBA project is valid or not. |
| [protect](#protect)(bool, str) | Protects or unprotects this VBA project. |
| [setEncoding](#setencoding)(Encoding) | Sets the encoding of VBA project. |
| [setName](#setname)(str) | Sets the name of the VBA project. |
| [sign](#sign)(DigitalSignature) | Sign this VBA project by a DigitalSignature |
| [validatePassword](#validatepassword)(str) | Validates protection password. |

### copy(VbaProject) {#copy}

Copy VBA project from other file.

```python
def copy(self, source : VbaProject) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| source | VbaProject |  |

**Returns:** None

### getCertRawData() {#getcertrawdata}

Gets certificate raw data if this VBA project is signed.

```python
def getCertRawData(self) -> list[int]
```

**Returns:** list[int]

### getEncoding() {#getencoding}

Gets the encoding of VBA project.

```python
def getEncoding(self) -> Encoding
```

**Returns:** [Encoding](../../../asposecells.api/encoding/)

### getIslockedForViewing() {#getislockedforviewing}

:deprecated: Use VbaProject.IsLockedForView property instead.

```python
def getIslockedForViewing(self) -> bool
```

**Returns:** bool

### getModules() {#getmodules}

Gets all VbaModule objects.

```python
def getModules(self) -> VbaModuleCollection
```

**Returns:** [VbaModuleCollection](../../../asposecells.api/vbamodulecollection/)

### getName() {#getname}

Gets the name of the VBA project.

```python
def getName(self) -> str
```

**Returns:** str

### getReferences() {#getreferences}

Gets all references of VBA project.

```python
def getReferences(self) -> VbaProjectReferenceCollection
```

**Returns:** [VbaProjectReferenceCollection](../../../asposecells.api/vbaprojectreferencecollection/)

### isLockedForView() {#islockedforview}

Indicates whether this VBA project is locked for view. If true,the codes could not be visible.

```python
def isLockedForView(self) -> bool
```

**Returns:** bool

### isProtected() {#isprotected}

Indicates whether this VBA project is protected.

```python
def isProtected(self) -> bool
```

**Returns:** bool

### isSigned() {#issigned}

Indicates whether VBAcode is signed or not.

```python
def isSigned(self) -> bool
```

**Returns:** bool

### isValidSigned() {#isvalidsigned}

Indicates whether the signature of VBA project is valid or not.

```python
def isValidSigned(self) -> bool
```

**Returns:** bool

### protect(bool, str) {#protect}

Protects or unprotects this VBA project.

```python
def protect(self, islockedForViewing : bool, password : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| islockedForViewing | bool | indicates whether locks project for viewing. |
| password | str |  |

**Returns:** None

### setEncoding(Encoding) {#setencoding}

Sets the encoding of VBA project.

```python
def setEncoding(self, value : Encoding) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Encoding |  |

**Returns:** None

### setName(str) {#setname}

Sets the name of the VBA project.

```python
def setName(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### sign(DigitalSignature) {#sign}

Sign this VBA project by a DigitalSignature

```python
def sign(self, digitalSignature : DigitalSignature) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| digitalSignature | DigitalSignature | DigitalSignature |

**Returns:** None

### validatePassword(str) {#validatepassword}

Validates protection password.

```python
def validatePassword(self, password : str) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| password | str | the password |

**Returns:** Whether password is the protection password of this VBA project

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

