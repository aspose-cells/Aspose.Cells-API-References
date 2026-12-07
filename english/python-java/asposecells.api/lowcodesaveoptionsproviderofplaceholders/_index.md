---
title: "LowCodeSaveOptionsProviderOfPlaceHolders Class"
linktitle: "LowCodeSaveOptionsProviderOfPlaceHolders"
articleTitle: "LowCodeSaveOptionsProviderOfPlaceHolders"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.LowCodeSaveOptionsProviderOfPlaceHolders class. Implementation to provide save options which save split parts to files and the path of result..."
type: docs
weight: 3980
url: "/python-java/asposecells.api/lowcodesaveoptionsproviderofplaceholders/"
keywords: "LowCodeSaveOptionsProviderOfPlaceHolders, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## LowCodeSaveOptionsProviderOfPlaceHolders class

Implementation to provide save options which save split parts to files and the path of resultant file are defined with placeholders.

```python
class LowCodeSaveOptionsProviderOfPlaceHolders : AbstractLowCodeSaveOptionsProvider
```

## Constructors

| Name | Description |
| --- | --- |
| [LowCodeSaveOptionsProviderOfPlaceHolders](#constructor)(str) | Initializes a new instance of the LowCodeSaveOptionsProviderOfPlaceHolders class. |

## Methods

| Name | Description |
| --- | --- |
| [finish](../../asposecells.api/abstractlowcodesaveoptionsprovider/#finish)(LowCodeSaveOptions) | Releases resources after processing currently split part. |
| [getBuildPathWithSheetAlways](#getbuildpathwithsheetalways)() | Whether add sheet index or name to file path always. Default value is false, that is, when there is only one sheet, the sheet index and name and corresponding prefix(LowCodeSaveOptionsProviderOfPlaceHolders.getSheetNamePrefix()) will not be added to the file path. |
| [getBuildPathWithSplitPartAlways](#getbuildpathwithsplitpartalways)() | Whether add split part index to file path always. Default value is false, that is, when there is only one split part, the split part index and corresponding prefix(LowCodeSaveOptionsProviderOfPlaceHolders.getSplitPartPrefix()) will not be added to the file path. |
| [getSaveOptions](#getsaveoptions)(SplitPartInfo) | Gets the save options from which to get the output settings for currently split part. |
| [getSaveOptionsTemplate](#getsaveoptionstemplate)() | The template for creating instance of save options in LowCodeSaveOptionsProviderOfPlaceHolders.getSaveOptions(SplitPartInfo). |
| [getSheetIndexOffset](#getsheetindexoffset)() | Offset of sheet's index between what used in file path and its actual value(SplitPartInfo.getSheetIndex()). |
| [getSheetIndexPrefix](#getsheetindexprefix)() | Prefix for the index of worksheet. |
| [getSheetNamePrefix](#getsheetnameprefix)() | Prefix for the index of worksheet. |
| [getSplitPartIndexOffset](#getsplitpartindexoffset)() | Offset of split part's index between what used in file path and its actual value(SplitPartInfo.getPartIndex()). |
| [getSplitPartPrefix](#getsplitpartprefix)() | Prefix for the index of split part. |
| [setBuildPathWithSheetAlways](#setbuildpathwithsheetalways)(bool) | Whether add sheet index or name to file path always. Default value is false, that is, when there is only one sheet, the sheet index and name and corresponding prefix(LowCodeSaveOptionsProviderOfPlaceHolders.getSheetNamePrefix()) will not be added to the file path. |
| [setBuildPathWithSplitPartAlways](#setbuildpathwithsplitpartalways)(bool) | Whether add split part index to file path always. Default value is false, that is, when there is only one split part, the split part index and corresponding prefix(LowCodeSaveOptionsProviderOfPlaceHolders.getSplitPartPrefix()) will not be added to the file path. |
| [setSaveOptionsTemplate](#setsaveoptionstemplate)(LowCodeSaveOptions) | The template for creating instance of save options in LowCodeSaveOptionsProviderOfPlaceHolders.getSaveOptions(SplitPartInfo). |
| [setSheetIndexOffset](#setsheetindexoffset)(int) | Offset of sheet's index between what used in file path and its actual value(SplitPartInfo.getSheetIndex()). |
| [setSheetIndexPrefix](#setsheetindexprefix)(str) | Prefix for the index of worksheet. |
| [setSheetNamePrefix](#setsheetnameprefix)(str) | Prefix for the index of worksheet. |
| [setSplitPartIndexOffset](#setsplitpartindexoffset)(int) | Offset of split part's index between what used in file path and its actual value(SplitPartInfo.getPartIndex()). |
| [setSplitPartPrefix](#setsplitpartprefix)(str) | Prefix for the index of split part. |

### LowCodeSaveOptionsProviderOfPlaceHolders(str) {#constructor}

Initializes a new instance of the LowCodeSaveOptionsProviderOfPlaceHolders class.

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

### getBuildPathWithSheetAlways() {#getbuildpathwithsheetalways}

Whether add sheet index or name to file path always. Default value is false, that is, when there is only one sheet, the sheet index and name and corresponding prefix(LowCodeSaveOptionsProviderOfPlaceHolders.getSheetNamePrefix()) will not be added to the file path.

```python
def getBuildPathWithSheetAlways(self) -> bool
```

**Returns:** bool

### getBuildPathWithSplitPartAlways() {#getbuildpathwithsplitpartalways}

Whether add split part index to file path always. Default value is false, that is, when there is only one split part, the split part index and corresponding prefix(LowCodeSaveOptionsProviderOfPlaceHolders.getSplitPartPrefix()) will not be added to the file path.

```python
def getBuildPathWithSplitPartAlways(self) -> bool
```

**Returns:** bool

### getSaveOptions(SplitPartInfo) {#getsaveoptions}

Gets the save options from which to get the output settings for currently split part.

```python
def getSaveOptions(self, part : SplitPartInfo) -> LowCodeSaveOptions
```

| Parameter | Type | Description |
| --- | --- | --- |
| part | SplitPartInfo |  |

**Returns:** [LowCodeSaveOptions](../../../asposecells.api/lowcodesaveoptions/)

### getSaveOptionsTemplate() {#getsaveoptionstemplate}

The template for creating instance of save options in LowCodeSaveOptionsProviderOfPlaceHolders.getSaveOptions(SplitPartInfo).

```python
def getSaveOptionsTemplate(self) -> LowCodeSaveOptions
```

**Returns:** [LowCodeSaveOptions](../../../asposecells.api/lowcodesaveoptions/)

### getSheetIndexOffset() {#getsheetindexoffset}

Offset of sheet's index between what used in file path and its actual value(SplitPartInfo.getSheetIndex()).

```python
def getSheetIndexOffset(self) -> int
```

**Returns:** int

### getSheetIndexPrefix() {#getsheetindexprefix}

Prefix for the index of worksheet.

```python
def getSheetIndexPrefix(self) -> str
```

**Returns:** str

### getSheetNamePrefix() {#getsheetnameprefix}

Prefix for the index of worksheet.

```python
def getSheetNamePrefix(self) -> str
```

**Returns:** str

### getSplitPartIndexOffset() {#getsplitpartindexoffset}

Offset of split part's index between what used in file path and its actual value(SplitPartInfo.getPartIndex()).

```python
def getSplitPartIndexOffset(self) -> int
```

**Returns:** int

### getSplitPartPrefix() {#getsplitpartprefix}

Prefix for the index of split part.

```python
def getSplitPartPrefix(self) -> str
```

**Returns:** str

### setBuildPathWithSheetAlways(bool) {#setbuildpathwithsheetalways}

Whether add sheet index or name to file path always. Default value is false, that is, when there is only one sheet, the sheet index and name and corresponding prefix(LowCodeSaveOptionsProviderOfPlaceHolders.getSheetNamePrefix()) will not be added to the file path.

```python
def setBuildPathWithSheetAlways(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setBuildPathWithSplitPartAlways(bool) {#setbuildpathwithsplitpartalways}

Whether add split part index to file path always. Default value is false, that is, when there is only one split part, the split part index and corresponding prefix(LowCodeSaveOptionsProviderOfPlaceHolders.getSplitPartPrefix()) will not be added to the file path.

```python
def setBuildPathWithSplitPartAlways(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setSaveOptionsTemplate(LowCodeSaveOptions) {#setsaveoptionstemplate}

The template for creating instance of save options in LowCodeSaveOptionsProviderOfPlaceHolders.getSaveOptions(SplitPartInfo).

```python
def setSaveOptionsTemplate(self, value : LowCodeSaveOptions) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | LowCodeSaveOptions |  |

**Returns:** None

### setSheetIndexOffset(int) {#setsheetindexoffset}

Offset of sheet's index between what used in file path and its actual value(SplitPartInfo.getSheetIndex()).

```python
def setSheetIndexOffset(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setSheetIndexPrefix(str) {#setsheetindexprefix}

Prefix for the index of worksheet.

```python
def setSheetIndexPrefix(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setSheetNamePrefix(str) {#setsheetnameprefix}

Prefix for the index of worksheet.

```python
def setSheetNamePrefix(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setSplitPartIndexOffset(int) {#setsplitpartindexoffset}

Offset of split part's index between what used in file path and its actual value(SplitPartInfo.getPartIndex()).

```python
def setSplitPartIndexOffset(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setSplitPartPrefix(str) {#setsplitpartprefix}

Prefix for the index of split part.

```python
def setSplitPartPrefix(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### See Also

* class [AbstractLowCodeSaveOptionsProvider](../abstractlowcodesaveoptionsprovider/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

