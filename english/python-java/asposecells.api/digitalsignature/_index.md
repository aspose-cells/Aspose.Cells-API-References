---
title: "DigitalSignature Class"
linktitle: "DigitalSignature"
articleTitle: "DigitalSignature"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.DigitalSignature class. Signature in file."
type: docs
weight: 1930
url: "/python-java/asposecells.api/digitalsignature/"
keywords: "DigitalSignature, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## DigitalSignature class

Signature in file.

```python
class DigitalSignature
```

## Constructors

| Name | Description |
| --- | --- |
| [DigitalSignature](#constructor)(KeyStore, str, str, DateTime) | Initializes a new instance of the DigitalSignature class. |

## Methods

| Name | Description |
| --- | --- |
| [getCertificate](#getcertificate)() | Certificate object that was used to sign the document. |
| [getComments](#getcomments)() | The purpose to signature. |
| [getId](#getid)() | Specifies a GUID which can be cross-referenced with the GUID of the signature line stored in the document content. Default value is Empty (all zeroes) Guid. |
| [getImage](#getimage)() | Specifies an image for the digital signature. Default value is null. |
| [getProviderId](#getproviderid)() | Specifies the class ID of the signature provider. Default value is Empty (all zeroes) Guid. |
| [getSignTime](#getsigntime)() | The time when the document was signed. |
| [getText](#gettext)() | Specifies the text of actual signature in the digital signature. Default value is Empty. |
| [getXAdESType](#getxadestype)() | XAdES type. Default value is None(XAdES is off). See XAdESType |
| [isValid](#isvalid)() | If this digital signature is valid and the document has not been tampered with, this value will be true. |
| [setCertificate](#setcertificate)(KeyStore) | Certificate object that was used to sign the document. |
| [setComments](#setcomments)(str) | The purpose to signature. |
| [setId](#setid)(UUID) | Specifies a GUID which can be cross-referenced with the GUID of the signature line stored in the document content. Default value is Empty (all zeroes) Guid. |
| [setImage](#setimage)(list[int]) | Specifies an image for the digital signature. Default value is null. |
| [setProviderId](#setproviderid)(UUID) | Specifies the class ID of the signature provider. Default value is Empty (all zeroes) Guid. |
| [setSignTime](#setsigntime)(DateTime) | The time when the document was signed. |
| [setText](#settext)(str) | Specifies the text of actual signature in the digital signature. Default value is Empty. |
| [setXAdESType](#setxadestype)(int) | XAdES type. Default value is None(XAdES is off). See XAdESType |

### DigitalSignature(KeyStore, str, str, DateTime) {#constructor}

Initializes a new instance of the DigitalSignature class.

| Parameter | Type | Description |
| --- | --- | --- |
| keyStore | KeyStore |  |
| value | str |  |
| value2 | str |  |
| dateTime | DateTime |  |

### getCertificate() {#getcertificate}

Certificate object that was used to sign the document.

```python
def getCertificate(self) -> KeyStore
```

**Returns:** KeyStore

### getComments() {#getcomments}

The purpose to signature.

```python
def getComments(self) -> str
```

**Returns:** str

### getId() {#getid}

Specifies a GUID which can be cross-referenced with the GUID of the signature line stored in the document content. Default value is Empty (all zeroes) Guid.

```python
def getId(self) -> java.util.UUID
```

**Returns:** UUID

### getImage() {#getimage}

Specifies an image for the digital signature. Default value is null.

```python
def getImage(self) -> list[int]
```

**Returns:** list[int]

### getProviderId() {#getproviderid}

Specifies the class ID of the signature provider. Default value is Empty (all zeroes) Guid.

```python
def getProviderId(self) -> java.util.UUID
```

**Returns:** UUID

### getSignTime() {#getsigntime}

The time when the document was signed.

```python
def getSignTime(self) -> DateTime
```

**Returns:** [DateTime](../../../asposecells.api/datetime/)

### getText() {#gettext}

Specifies the text of actual signature in the digital signature. Default value is Empty.

```python
def getText(self) -> str
```

**Returns:** str

### getXAdESType() {#getxadestype}

XAdES type. Default value is None(XAdES is off). See XAdESType

```python
def getXAdESType(self) -> int
```

**Returns:** int

### isValid() {#isvalid}

If this digital signature is valid and the document has not been tampered with, this value will be true.

```python
def isValid(self) -> bool
```

**Returns:** bool

### setCertificate(KeyStore) {#setcertificate}

Certificate object that was used to sign the document.

```python
def setCertificate(self, value : KeyStore) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | KeyStore |  |

**Returns:** None

### setComments(str) {#setcomments}

The purpose to signature.

```python
def setComments(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setId(UUID) {#setid}

Specifies a GUID which can be cross-referenced with the GUID of the signature line stored in the document content. Default value is Empty (all zeroes) Guid.

```python
def setId(self, value : java.util.UUID) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | UUID |  |

**Returns:** None

### setImage(list[int]) {#setimage}

Specifies an image for the digital signature. Default value is null.

```python
def setImage(self, value : list[int]) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | list[int] |  |

**Returns:** None

### setProviderId(UUID) {#setproviderid}

Specifies the class ID of the signature provider. Default value is Empty (all zeroes) Guid.

```python
def setProviderId(self, value : java.util.UUID) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | UUID |  |

**Returns:** None

### setSignTime(DateTime) {#setsigntime}

The time when the document was signed.

```python
def setSignTime(self, value : DateTime) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | DateTime |  |

**Returns:** None

### setText(str) {#settext}

Specifies the text of actual signature in the digital signature. Default value is Empty.

```python
def setText(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setXAdESType(int) {#setxadestype}

XAdES type. Default value is None(XAdES is off). See XAdESType

```python
def setXAdESType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

