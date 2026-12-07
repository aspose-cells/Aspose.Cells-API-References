---
title: "AbstractLowCodeProtectionProvider Class"
linktitle: "AbstractLowCodeProtectionProvider"
articleTitle: "AbstractLowCodeProtectionProvider"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.AbstractLowCodeProtectionProvider class. Implementation to provide protection settings"
type: docs
weight: 90
url: "/python-java/asposecells.api/abstractlowcodeprotectionprovider/"
keywords: "AbstractLowCodeProtectionProvider, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## AbstractLowCodeProtectionProvider class

Implementation to provide protection settings

```python
class AbstractLowCodeProtectionProvider
```

## Constructors

| Name | Description |
| --- | --- |
| [AbstractLowCodeProtectionProvider](#constructor)() | Initializes a new instance of the AbstractLowCodeProtectionProvider class. |

## Methods

| Name | Description |
| --- | --- |
| [getOpenPassword](#getopenpassword)() | Gets the password to open spreadsheet file. |
| [getWorkbookPassword](#getworkbookpassword)() | Gets the password to protect the workbook with specified protection type. |
| [getWorkbookProtectionType](#getworkbookprotectiontype)() | Gets the protection type to protect the workbook. |
| [getWorksheetPassword](#getworksheetpassword)(str) | Gets the password to protect the specified worksheet. |
| [getWorksheetProtectionType](#getworksheetprotectiontype)(str) | Gets the protection type to protect the specified worksheet. |
| [getWritePassword](#getwritepassword)() | Gets the password to modify spreadsheet file. |

### AbstractLowCodeProtectionProvider() {#constructor}

Initializes a new instance of the AbstractLowCodeProtectionProvider class.

### getOpenPassword() {#getopenpassword}

Gets the password to open spreadsheet file.

```python
def getOpenPassword(self) -> str
```

**Returns:** str

### getWorkbookPassword() {#getworkbookpassword}

Gets the password to protect the workbook with specified protection type.

```python
def getWorkbookPassword(self) -> str
```

**Returns:** str

### getWorkbookProtectionType() {#getworkbookprotectiontype}

Gets the protection type to protect the workbook.

```python
def getWorkbookProtectionType(self) -> int
```

**Returns:** int

### getWorksheetPassword(str) {#getworksheetpassword}

Gets the password to protect the specified worksheet.

```python
def getWorksheetPassword(self, sheetName : str) -> str
```

| Parameter | Type | Description |
| --- | --- | --- |
| sheetName | str |  |

**Returns:** str

### getWorksheetProtectionType(str) {#getworksheetprotectiontype}

Gets the protection type to protect the specified worksheet.

```python
def getWorksheetProtectionType(self, sheetName : str) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| sheetName | str |  |

**Returns:** int

### getWritePassword() {#getwritepassword}

Gets the password to modify spreadsheet file.

```python
def getWritePassword(self) -> str
```

**Returns:** str

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

