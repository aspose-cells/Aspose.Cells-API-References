---
title: "SignatureLine Class"
linktitle: "SignatureLine"
articleTitle: "SignatureLine"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.SignatureLine class. Represent the signature line."
type: docs
weight: 6630
url: "/python-java/asposecells.api/signatureline/"
keywords: "SignatureLine, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## SignatureLine class

Represent the signature line.

```python
class SignatureLine
```

## Constructors

| Name | Description |
| --- | --- |
| [SignatureLine](#constructor)() | Initializes a new instance of the SignatureLine class. |

## Methods

| Name | Description |
| --- | --- |
| [getAllowComments](#getallowcomments)() | Indicates whether comments could be attached. |
| [getEmail](#getemail)() | Gets the email of singer. |
| [getId](#getid)() | Gets identifier for this signature line. |
| [getInstructions](#getinstructions)() | Gets the text shown to user at signing time. |
| [getProviderId](#getproviderid)() | Gets the id of signature provider. |
| [getShowSignedDate](#getshowsigneddate)() | Indicates whether show signed date. |
| [getSignatureLineType](#getsignaturelinetype)() | Gets the signature type. Default - When the default value is set, the corresponding ProviderId value is fixed to {0000000000-0000-0000-0000-0000000000}. Stamp - When the value is Stamp, the corresponding ProviderId value is usually {000CD6A4-0000-0000-C000-000000000046}. Custom - When the value is Custom, the corresponding ProviderId value usually needs to be set by the user. it should be obtained from the documentation shipped with the provider. See SignatureType |
| [getSigner](#getsigner)() | Gets the signer. |
| [getTitle](#gettitle)() | Gets the title of singer. |
| [isLine](#isline)() | Indicates whether it is a signature line. |
| [setAllowComments](#setallowcomments)(bool) | Indicates whether comments could be attached. |
| [setEmail](#setemail)(str) | Sets the email of singer. |
| [setId](#setid)(UUID) | Sets identifier for this signature line. |
| [setInstructions](#setinstructions)(str) | Sets the text shown to user at signing time. |
| [setLine](#setline)(bool) | Indicates whether it is a signature line. |
| [setProviderId](#setproviderid)(UUID) | Sets the id of signature provider. |
| [setShowSignedDate](#setshowsigneddate)(bool) | Indicates whether show signed date. |
| [setSignatureLineType](#setsignaturelinetype)(int) | Sets the signature type. Default - When the default value is set, the corresponding ProviderId value is fixed to {0000000000-0000-0000-0000-0000000000}. Stamp - When the value is Stamp, the corresponding ProviderId value is usually {000CD6A4-0000-0000-C000-000000000046}. Custom - When the value is Custom, the corresponding ProviderId value usually needs to be set by the user. it should be obtained from the documentation shipped with the provider. See SignatureType |
| [setSigner](#setsigner)(str) | Sets the signer. |
| [setTitle](#settitle)(str) | Sets the title of singer. |

### SignatureLine() {#constructor}

Initializes a new instance of the SignatureLine class.

### getAllowComments() {#getallowcomments}

Indicates whether comments could be attached.

```python
def getAllowComments(self) -> bool
```

**Returns:** bool

### getEmail() {#getemail}

Gets the email of singer.

```python
def getEmail(self) -> str
```

**Returns:** str

### getId() {#getid}

Gets identifier for this signature line.

```python
def getId(self) -> java.util.UUID
```

**Returns:** UUID

### getInstructions() {#getinstructions}

Gets the text shown to user at signing time.

```python
def getInstructions(self) -> str
```

**Returns:** str

### getProviderId() {#getproviderid}

Gets the id of signature provider.

```python
def getProviderId(self) -> java.util.UUID
```

**Returns:** UUID

### getShowSignedDate() {#getshowsigneddate}

Indicates whether show signed date.

```python
def getShowSignedDate(self) -> bool
```

**Returns:** bool

### getSignatureLineType() {#getsignaturelinetype}

Gets the signature type. Default - When the default value is set, the corresponding ProviderId value is fixed to {0000000000-0000-0000-0000-0000000000}. Stamp - When the value is Stamp, the corresponding ProviderId value is usually {000CD6A4-0000-0000-C000-000000000046}. Custom - When the value is Custom, the corresponding ProviderId value usually needs to be set by the user. it should be obtained from the documentation shipped with the provider. See SignatureType

```python
def getSignatureLineType(self) -> int
```

**Returns:** int

### getSigner() {#getsigner}

Gets the signer.

```python
def getSigner(self) -> str
```

**Returns:** str

### getTitle() {#gettitle}

Gets the title of singer.

```python
def getTitle(self) -> str
```

**Returns:** str

### isLine() {#isline}

Indicates whether it is a signature line.

```python
def isLine(self) -> bool
```

**Returns:** bool

### setAllowComments(bool) {#setallowcomments}

Indicates whether comments could be attached.

```python
def setAllowComments(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setEmail(str) {#setemail}

Sets the email of singer.

```python
def setEmail(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setId(UUID) {#setid}

Sets identifier for this signature line.

```python
def setId(self, value : java.util.UUID) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | UUID |  |

**Returns:** None

### setInstructions(str) {#setinstructions}

Sets the text shown to user at signing time.

```python
def setInstructions(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setLine(bool) {#setline}

Indicates whether it is a signature line.

```python
def setLine(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setProviderId(UUID) {#setproviderid}

Sets the id of signature provider.

```python
def setProviderId(self, value : java.util.UUID) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | UUID |  |

**Returns:** None

### setShowSignedDate(bool) {#setshowsigneddate}

Indicates whether show signed date.

```python
def setShowSignedDate(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setSignatureLineType(int) {#setsignaturelinetype}

Sets the signature type. Default - When the default value is set, the corresponding ProviderId value is fixed to {0000000000-0000-0000-0000-0000000000}. Stamp - When the value is Stamp, the corresponding ProviderId value is usually {000CD6A4-0000-0000-C000-000000000046}. Custom - When the value is Custom, the corresponding ProviderId value usually needs to be set by the user. it should be obtained from the documentation shipped with the provider. See SignatureType

```python
def setSignatureLineType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setSigner(str) {#setsigner}

Sets the signer.

```python
def setSigner(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setTitle(str) {#settitle}

Sets the title of singer.

```python
def setTitle(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

