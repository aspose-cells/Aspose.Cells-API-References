---
title: "LowCodeSaveOptionsProviderOfAssembling Class"
linktitle: "LowCodeSaveOptionsProviderOfAssembling"
articleTitle: "LowCodeSaveOptionsProviderOfAssembling"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.LowCodeSaveOptionsProviderOfAssembling class. Implementation to provide save options which save split parts to files and the path of resultan..."
type: docs
weight: 3970
url: "/python-java/asposecells.api/lowcodesaveoptionsproviderofassembling/"
keywords: "LowCodeSaveOptionsProviderOfAssembling, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## LowCodeSaveOptionsProviderOfAssembling class

Implementation to provide save options which save split parts to files and the path of resultant file are named as(it may contains directories): LowCodeSaveOptionsProviderOfAssembling.getPathHeader()+LowCodeSaveOptionsProviderOfAssembling.getSheetPrefix()+SheetIndex(or SheetName) +LowCodeSaveOptionsProviderOfAssembling.getSplitPartPrefix()+SplitPartIndex+LowCodeSaveOptionsProviderOfAssembling.getPathTail().

```python
class LowCodeSaveOptionsProviderOfAssembling : AbstractLowCodeSaveOptionsProvider
```

## Constructors

| Name | Description |
| --- | --- |
| [LowCodeSaveOptionsProviderOfAssembling](#constructor)() | Initializes a new instance of the LowCodeSaveOptionsProviderOfAssembling class. |

## Methods

| Name | Description |
| --- | --- |
| [finish](../../asposecells.api/abstractlowcodesaveoptionsprovider/#finish)(LowCodeSaveOptions) | Releases resources after processing currently split part. |
| [getBuildPathWithSheetAlways](#getbuildpathwithsheetalways)() | Whether add sheet index or name to file path always. Default value is false, that is, when there is only one sheet, the sheet index(or name) and corresponding prefix will not be added to the file path. |
| [getBuildPathWithSplitPartAlways](#getbuildpathwithsplitpartalways)() | Whether add split part index to file path always. Default value is false, that is, when there is only one split part, the split part index and corresponding prefix will not be added to the file path. |
| [getPathHeader](#getpathheader)() | Header part(before added content of sheet and split part) of file path. |
| [getPathTail](#getpathtail)() | Tailing part(after sequence numbers) of file path. It should include extension of file name. |
| [getSaveOptions](#getsaveoptions)(SplitPartInfo) | Gets the save options from which to get the output settings for currently split part. |
| [getSaveOptionsTemplate](#getsaveoptionstemplate)() | The template for creating instance of save options in LowCodeSaveOptionsProviderOfAssembling.getSaveOptions(SplitPartInfo). |
| [getSheetIndexOffset](#getsheetindexoffset)() | Offset of sheet's index between what used in file path and its actual value(SplitPartInfo.getSheetIndex()). |
| [getSheetPrefix](#getsheetprefix)() | Prefix for the index of worksheet. |
| [getSplitPartIndexOffset](#getsplitpartindexoffset)() | Offset of split part's index between what used in file path and its actual value(SplitPartInfo.getPartIndex()). |
| [getSplitPartPrefix](#getsplitpartprefix)() | Prefix for the index of split part. |
| [getUseSheetName](#getusesheetname)() | Whether builds the file path with sheet name instead of sheet index. Default value is false. |
| [setBuildPathWithSheetAlways](#setbuildpathwithsheetalways)(bool) | Whether add sheet index or name to file path always. Default value is false, that is, when there is only one sheet, the sheet index(or name) and corresponding prefix will not be added to the file path. |
| [setBuildPathWithSplitPartAlways](#setbuildpathwithsplitpartalways)(bool) | Whether add split part index to file path always. Default value is false, that is, when there is only one split part, the split part index and corresponding prefix will not be added to the file path. |
| [setPathHeader](#setpathheader)(str) | Header part(before added content of sheet and split part) of file path. |
| [setPathTail](#setpathtail)(str) | Tailing part(after sequence numbers) of file path. It should include extension of file name. |
| [setSaveOptionsTemplate](#setsaveoptionstemplate)(LowCodeSaveOptions) | The template for creating instance of save options in LowCodeSaveOptionsProviderOfAssembling.getSaveOptions(SplitPartInfo). |
| [setSheetIndexOffset](#setsheetindexoffset)(int) | Offset of sheet's index between what used in file path and its actual value(SplitPartInfo.getSheetIndex()). |
| [setSheetPrefix](#setsheetprefix)(str) | Prefix for the index of worksheet. |
| [setSplitPartIndexOffset](#setsplitpartindexoffset)(int) | Offset of split part's index between what used in file path and its actual value(SplitPartInfo.getPartIndex()). |
| [setSplitPartPrefix](#setsplitpartprefix)(str) | Prefix for the index of split part. |
| [setUseSheetName](#setusesheetname)(bool) | Whether builds the file path with sheet name instead of sheet index. Default value is false. |

### LowCodeSaveOptionsProviderOfAssembling() {#constructor}

Initializes a new instance of the LowCodeSaveOptionsProviderOfAssembling class.

### getBuildPathWithSheetAlways() {#getbuildpathwithsheetalways}

Whether add sheet index or name to file path always. Default value is false, that is, when there is only one sheet, the sheet index(or name) and corresponding prefix will not be added to the file path.

```python
def getBuildPathWithSheetAlways(self) -> bool
```

**Returns:** bool

### getBuildPathWithSplitPartAlways() {#getbuildpathwithsplitpartalways}

Whether add split part index to file path always. Default value is false, that is, when there is only one split part, the split part index and corresponding prefix will not be added to the file path.

```python
def getBuildPathWithSplitPartAlways(self) -> bool
```

**Returns:** bool

### getPathHeader() {#getpathheader}

Header part(before added content of sheet and split part) of file path.

```python
def getPathHeader(self) -> str
```

**Returns:** str

### getPathTail() {#getpathtail}

Tailing part(after sequence numbers) of file path. It should include extension of file name.

```python
def getPathTail(self) -> str
```

**Returns:** str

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

The template for creating instance of save options in LowCodeSaveOptionsProviderOfAssembling.getSaveOptions(SplitPartInfo).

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

### getSheetPrefix() {#getsheetprefix}

Prefix for the index of worksheet.

```python
def getSheetPrefix(self) -> str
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

### getUseSheetName() {#getusesheetname}

Whether builds the file path with sheet name instead of sheet index. Default value is false.

```python
def getUseSheetName(self) -> bool
```

**Returns:** bool

### setBuildPathWithSheetAlways(bool) {#setbuildpathwithsheetalways}

Whether add sheet index or name to file path always. Default value is false, that is, when there is only one sheet, the sheet index(or name) and corresponding prefix will not be added to the file path.

```python
def setBuildPathWithSheetAlways(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setBuildPathWithSplitPartAlways(bool) {#setbuildpathwithsplitpartalways}

Whether add split part index to file path always. Default value is false, that is, when there is only one split part, the split part index and corresponding prefix will not be added to the file path.

```python
def setBuildPathWithSplitPartAlways(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setPathHeader(str) {#setpathheader}

Header part(before added content of sheet and split part) of file path.

```python
def setPathHeader(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setPathTail(str) {#setpathtail}

Tailing part(after sequence numbers) of file path. It should include extension of file name.

```python
def setPathTail(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setSaveOptionsTemplate(LowCodeSaveOptions) {#setsaveoptionstemplate}

The template for creating instance of save options in LowCodeSaveOptionsProviderOfAssembling.getSaveOptions(SplitPartInfo).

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

### setSheetPrefix(str) {#setsheetprefix}

Prefix for the index of worksheet.

```python
def setSheetPrefix(self, value : str) -> None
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

### setUseSheetName(bool) {#setusesheetname}

Whether builds the file path with sheet name instead of sheet index. Default value is false.

```python
def setUseSheetName(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### See Also

* class [AbstractLowCodeSaveOptionsProvider](../abstractlowcodesaveoptionsprovider/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

