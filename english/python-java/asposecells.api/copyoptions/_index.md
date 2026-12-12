---
title: "CopyOptions Class"
linktitle: "CopyOptions"
articleTitle: "CopyOptions"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.CopyOptions class. Represents the copy options."
type: docs
weight: 1420
url: "/python-java/asposecells.api/copyoptions/"
keywords: "CopyOptions, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## CopyOptions class

Represents the copy options.

```python
class CopyOptions
```

## Constructors

| Name | Description |
| --- | --- |
| [CopyOptions](#constructor)() | Initializes a new instance of the CopyOptions class. |

## Methods

| Name | Description |
| --- | --- |
| [getColumnCharacterWidth](#getcolumncharacterwidth)() | Indicates whether copying column width in unit of characters. |
| [getCopyInvalidFormulasAsValues](#getcopyinvalidformulasasvalues)() | If the formula is not valid for the dest destination, only copy values. |
| [getCopyNames](#getcopynames)() | Indicates whether copying the names. |
| [getExtendToAdjacentRange](#getextendtoadjacentrange)() | Indicates whether extend ranges when copying the range to adjacent range. |
| [getKeepMacros](#getkeepmacros)() | Indicates whether keeping macros; |
| [getReferToDestinationSheet](#getrefertodestinationsheet)() | When copying the range in the same file and the chart refers to the source sheet, False means the copied chart's data source will not be changed. True means the copied chart's data source refers to the destination sheet. |
| [getReferToSheetWithSameName](#getrefertosheetwithsamename)() | In ms excel, when copying formulas which refer to other worksheets while copying a worksheet to another one, the copied formulas should refer to source workbook. However, for some situations user may need the copied formulas refer to worksheets with the same name in the same workbook, such as when those worksheets have been copied before this copy operation, then this property should be kept as true. |
| [getUpdateInvalidReferencesToTargetSheet](#getupdateinvalidreferencestotargetsheet)() | Indicates whether to refer to target worksheet if the referred worksheet is not copied. |
| [setColumnCharacterWidth](#setcolumncharacterwidth)(bool) | Indicates whether copying column width in unit of characters. |
| [setCopyInvalidFormulasAsValues](#setcopyinvalidformulasasvalues)(bool) | If the formula is not valid for the dest destination, only copy values. |
| [setCopyNames](#setcopynames)(bool) | Indicates whether copying the names. |
| [setExtendToAdjacentRange](#setextendtoadjacentrange)(bool) | Indicates whether extend ranges when copying the range to adjacent range. |
| [setKeepMacros](#setkeepmacros)(bool) | Indicates whether keeping macros; |
| [setReferToDestinationSheet](#setrefertodestinationsheet)(bool) | When copying the range in the same file and the chart refers to the source sheet, False means the copied chart's data source will not be changed. True means the copied chart's data source refers to the destination sheet. |
| [setReferToSheetWithSameName](#setrefertosheetwithsamename)(bool) | In ms excel, when copying formulas which refer to other worksheets while copying a worksheet to another one, the copied formulas should refer to source workbook. However, for some situations user may need the copied formulas refer to worksheets with the same name in the same workbook, such as when those worksheets have been copied before this copy operation, then this property should be kept as true. |
| [setUpdateInvalidReferencesToTargetSheet](#setupdateinvalidreferencestotargetsheet)(bool) | Indicates whether to refer to target worksheet if the referred worksheet is not copied. |

### CopyOptions() {#constructor}

Initializes a new instance of the CopyOptions class.

### getColumnCharacterWidth() {#getcolumncharacterwidth}

Indicates whether copying column width in unit of characters.

```python
def getColumnCharacterWidth(self) -> bool
```

**Returns:** bool

### getCopyInvalidFormulasAsValues() {#getcopyinvalidformulasasvalues}

If the formula is not valid for the dest destination, only copy values.

```python
def getCopyInvalidFormulasAsValues(self) -> bool
```

**Returns:** bool

### getCopyNames() {#getcopynames}

Indicates whether copying the names.

```python
def getCopyNames(self) -> bool
```

**Returns:** bool

### getExtendToAdjacentRange() {#getextendtoadjacentrange}

Indicates whether extend ranges when copying the range to adjacent range.

```python
def getExtendToAdjacentRange(self) -> bool
```

**Returns:** bool

### getKeepMacros() {#getkeepmacros}

Indicates whether keeping macros;

```python
def getKeepMacros(self) -> bool
```

**Returns:** bool

### getReferToDestinationSheet() {#getrefertodestinationsheet}

When copying the range in the same file and the chart refers to the source sheet, False means the copied chart's data source will not be changed. True means the copied chart's data source refers to the destination sheet.

```python
def getReferToDestinationSheet(self) -> bool
```

**Returns:** bool

### getReferToSheetWithSameName() {#getrefertosheetwithsamename}

In ms excel, when copying formulas which refer to other worksheets while copying a worksheet to another one, the copied formulas should refer to source workbook. However, for some situations user may need the copied formulas refer to worksheets with the same name in the same workbook, such as when those worksheets have been copied before this copy operation, then this property should be kept as true.

```python
def getReferToSheetWithSameName(self) -> bool
```

**Returns:** bool

### getUpdateInvalidReferencesToTargetSheet() {#getupdateinvalidreferencestotargetsheet}

Indicates whether to refer to target worksheet if the referred worksheet is not copied.

```python
def getUpdateInvalidReferencesToTargetSheet(self) -> bool
```

**Returns:** bool

### setColumnCharacterWidth(bool) {#setcolumncharacterwidth}

Indicates whether copying column width in unit of characters.

```python
def setColumnCharacterWidth(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setCopyInvalidFormulasAsValues(bool) {#setcopyinvalidformulasasvalues}

If the formula is not valid for the dest destination, only copy values.

```python
def setCopyInvalidFormulasAsValues(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setCopyNames(bool) {#setcopynames}

Indicates whether copying the names.

```python
def setCopyNames(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setExtendToAdjacentRange(bool) {#setextendtoadjacentrange}

Indicates whether extend ranges when copying the range to adjacent range.

```python
def setExtendToAdjacentRange(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setKeepMacros(bool) {#setkeepmacros}

Indicates whether keeping macros;

```python
def setKeepMacros(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setReferToDestinationSheet(bool) {#setrefertodestinationsheet}

When copying the range in the same file and the chart refers to the source sheet, False means the copied chart's data source will not be changed. True means the copied chart's data source refers to the destination sheet.

```python
def setReferToDestinationSheet(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setReferToSheetWithSameName(bool) {#setrefertosheetwithsamename}

In ms excel, when copying formulas which refer to other worksheets while copying a worksheet to another one, the copied formulas should refer to source workbook. However, for some situations user may need the copied formulas refer to worksheets with the same name in the same workbook, such as when those worksheets have been copied before this copy operation, then this property should be kept as true.

```python
def setReferToSheetWithSameName(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setUpdateInvalidReferencesToTargetSheet(bool) {#setupdateinvalidreferencestotargetsheet}

Indicates whether to refer to target worksheet if the referred worksheet is not copied.

```python
def setUpdateInvalidReferencesToTargetSheet(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

