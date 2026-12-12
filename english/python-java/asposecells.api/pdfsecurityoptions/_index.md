---
title: "PdfSecurityOptions Class"
linktitle: "PdfSecurityOptions"
articleTitle: "PdfSecurityOptions"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.PdfSecurityOptions class. Options for encrypting and access permissions for a PDF document. PDF/A does not allow security setting."
type: docs
weight: 4860
url: "/python-java/asposecells.api/pdfsecurityoptions/"
keywords: "PdfSecurityOptions, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## PdfSecurityOptions class

Options for encrypting and access permissions for a PDF document. PDF/A does not allow security setting.

```python
class PdfSecurityOptions
```

## Constructors

| Name | Description |
| --- | --- |
| [PdfSecurityOptions](#constructor)() | Initializes a new instance of the PdfSecurityOptions class. |

## Methods

| Name | Description |
| --- | --- |
| [getAccessibilityExtractContent](#getaccessibilityextractcontent)() | Indicates whether to allow to extract text and graphics (in support of accessibility to users with disabilities or for other purposes). |
| [getAnnotationsPermission](#getannotationspermission)() | Indicates whether to allow to add or modify text annotations, fill in interactive form fields. |
| [getAssembleDocumentPermission](#getassembledocumentpermission)() | Indicates whether to allow to assemble the document (insert, rotate, or delete pages and create bookmarks or thumbnail images), even if PdfSecurityOptions.getModifyDocumentPermission() is clear. |
| [getExtractContentPermission](#getextractcontentpermission)() | Indicates whether to allow to copy or otherwise extract text and graphics from the document by operations other than that controlled by PdfSecurityOptions.getAccessibilityExtractContent(). |
| [getExtractContentPermissionObsolete](#getextractcontentpermissionobsolete)() | :deprecated: Use ExtractContentPermission property instead. |
| [getFillFormsPermission](#getfillformspermission)() | Indicates whether to allow to fill in existing interactive form fields (including signature fields), even if PdfSecurityOptions.getModifyDocumentPermission() is clear. |
| [getFullQualityPrintPermission](#getfullqualityprintpermission)() | Indicates whether to allow to print the document to a representation from which a faithful digital copy of the PDF content could be generated. |
| [getModifyDocumentPermission](#getmodifydocumentpermission)() | Indicates whether to allow to modify the contents of the document by operations other than those controlled by PdfSecurityOptions.getAnnotationsPermission(), PdfSecurityOptions.getFillFormsPermission() and PdfSecurityOptions.getAssembleDocumentPermission(). |
| [getOwnerPassword](#getownerpassword)() | Gets the owner password for the encrypted PDF document. |
| [getPrintPermission](#getprintpermission)() | Indicates whether to allow to print the document. |
| [getUserPassword](#getuserpassword)() | Gets the user password required for opening the encrypted PDF document. |
| [setAccessibilityExtractContent](#setaccessibilityextractcontent)(bool) | Indicates whether to allow to extract text and graphics (in support of accessibility to users with disabilities or for other purposes). |
| [setAnnotationsPermission](#setannotationspermission)(bool) | Indicates whether to allow to add or modify text annotations, fill in interactive form fields. |
| [setAssembleDocumentPermission](#setassembledocumentpermission)(bool) | Indicates whether to allow to assemble the document (insert, rotate, or delete pages and create bookmarks or thumbnail images), even if PdfSecurityOptions.getModifyDocumentPermission() is clear. |
| [setExtractContentPermission](#setextractcontentpermission)(bool) | Indicates whether to allow to copy or otherwise extract text and graphics from the document by operations other than that controlled by PdfSecurityOptions.getAccessibilityExtractContent(). |
| [setExtractContentPermissionObsolete](#setextractcontentpermissionobsolete)(bool) | :deprecated: Use ExtractContentPermission property instead. |
| [setFillFormsPermission](#setfillformspermission)(bool) | Indicates whether to allow to fill in existing interactive form fields (including signature fields), even if PdfSecurityOptions.getModifyDocumentPermission() is clear. |
| [setFullQualityPrintPermission](#setfullqualityprintpermission)(bool) | Indicates whether to allow to print the document to a representation from which a faithful digital copy of the PDF content could be generated. |
| [setModifyDocumentPermission](#setmodifydocumentpermission)(bool) | Indicates whether to allow to modify the contents of the document by operations other than those controlled by PdfSecurityOptions.getAnnotationsPermission(), PdfSecurityOptions.getFillFormsPermission() and PdfSecurityOptions.getAssembleDocumentPermission(). |
| [setOwnerPassword](#setownerpassword)(str) | Sets the owner password for the encrypted PDF document. |
| [setPrintPermission](#setprintpermission)(bool) | Indicates whether to allow to print the document. |
| [setUserPassword](#setuserpassword)(str) | Sets the user password required for opening the encrypted PDF document. |

### PdfSecurityOptions() {#constructor}

Initializes a new instance of the PdfSecurityOptions class.

### getAccessibilityExtractContent() {#getaccessibilityextractcontent}

Indicates whether to allow to extract text and graphics (in support of accessibility to users with disabilities or for other purposes).

```python
def getAccessibilityExtractContent(self) -> bool
```

**Returns:** bool

### getAnnotationsPermission() {#getannotationspermission}

Indicates whether to allow to add or modify text annotations, fill in interactive form fields.

```python
def getAnnotationsPermission(self) -> bool
```

**Returns:** bool

### getAssembleDocumentPermission() {#getassembledocumentpermission}

Indicates whether to allow to assemble the document (insert, rotate, or delete pages and create bookmarks or thumbnail images), even if PdfSecurityOptions.getModifyDocumentPermission() is clear.

```python
def getAssembleDocumentPermission(self) -> bool
```

**Returns:** bool

### getExtractContentPermission() {#getextractcontentpermission}

Indicates whether to allow to copy or otherwise extract text and graphics from the document by operations other than that controlled by PdfSecurityOptions.getAccessibilityExtractContent().

```python
def getExtractContentPermission(self) -> bool
```

**Returns:** bool

### getExtractContentPermissionObsolete() {#getextractcontentpermissionobsolete}

:deprecated: Use ExtractContentPermission property instead.

```python
def getExtractContentPermissionObsolete(self) -> bool
```

**Returns:** bool

### getFillFormsPermission() {#getfillformspermission}

Indicates whether to allow to fill in existing interactive form fields (including signature fields), even if PdfSecurityOptions.getModifyDocumentPermission() is clear.

```python
def getFillFormsPermission(self) -> bool
```

**Returns:** bool

### getFullQualityPrintPermission() {#getfullqualityprintpermission}

Indicates whether to allow to print the document to a representation from which a faithful digital copy of the PDF content could be generated.

```python
def getFullQualityPrintPermission(self) -> bool
```

**Returns:** bool

### getModifyDocumentPermission() {#getmodifydocumentpermission}

Indicates whether to allow to modify the contents of the document by operations other than those controlled by PdfSecurityOptions.getAnnotationsPermission(), PdfSecurityOptions.getFillFormsPermission() and PdfSecurityOptions.getAssembleDocumentPermission().

```python
def getModifyDocumentPermission(self) -> bool
```

**Returns:** bool

### getOwnerPassword() {#getownerpassword}

Gets the owner password for the encrypted PDF document.

```python
def getOwnerPassword(self) -> str
```

**Returns:** str

### getPrintPermission() {#getprintpermission}

Indicates whether to allow to print the document.

```python
def getPrintPermission(self) -> bool
```

**Returns:** bool

### getUserPassword() {#getuserpassword}

Gets the user password required for opening the encrypted PDF document.

```python
def getUserPassword(self) -> str
```

**Returns:** str

### setAccessibilityExtractContent(bool) {#setaccessibilityextractcontent}

Indicates whether to allow to extract text and graphics (in support of accessibility to users with disabilities or for other purposes).

```python
def setAccessibilityExtractContent(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setAnnotationsPermission(bool) {#setannotationspermission}

Indicates whether to allow to add or modify text annotations, fill in interactive form fields.

```python
def setAnnotationsPermission(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setAssembleDocumentPermission(bool) {#setassembledocumentpermission}

Indicates whether to allow to assemble the document (insert, rotate, or delete pages and create bookmarks or thumbnail images), even if PdfSecurityOptions.getModifyDocumentPermission() is clear.

```python
def setAssembleDocumentPermission(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setExtractContentPermission(bool) {#setextractcontentpermission}

Indicates whether to allow to copy or otherwise extract text and graphics from the document by operations other than that controlled by PdfSecurityOptions.getAccessibilityExtractContent().

```python
def setExtractContentPermission(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setExtractContentPermissionObsolete(bool) {#setextractcontentpermissionobsolete}

:deprecated: Use ExtractContentPermission property instead.

```python
def setExtractContentPermissionObsolete(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setFillFormsPermission(bool) {#setfillformspermission}

Indicates whether to allow to fill in existing interactive form fields (including signature fields), even if PdfSecurityOptions.getModifyDocumentPermission() is clear.

```python
def setFillFormsPermission(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setFullQualityPrintPermission(bool) {#setfullqualityprintpermission}

Indicates whether to allow to print the document to a representation from which a faithful digital copy of the PDF content could be generated.

```python
def setFullQualityPrintPermission(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setModifyDocumentPermission(bool) {#setmodifydocumentpermission}

Indicates whether to allow to modify the contents of the document by operations other than those controlled by PdfSecurityOptions.getAnnotationsPermission(), PdfSecurityOptions.getFillFormsPermission() and PdfSecurityOptions.getAssembleDocumentPermission().

```python
def setModifyDocumentPermission(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setOwnerPassword(str) {#setownerpassword}

Sets the owner password for the encrypted PDF document.

```python
def setOwnerPassword(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setPrintPermission(bool) {#setprintpermission}

Indicates whether to allow to print the document.

```python
def setPrintPermission(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setUserPassword(str) {#setuserpassword}

Sets the user password required for opening the encrypted PDF document.

```python
def setUserPassword(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

