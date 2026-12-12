---
title: "SaveOptions Class"
linktitle: "SaveOptions"
articleTitle: "SaveOptions"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.SaveOptions class. Represents all save options"
type: docs
weight: 6200
url: "/python-java/asposecells.api/saveoptions/"
keywords: "SaveOptions, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## SaveOptions class

Represents all save options

```python
class SaveOptions
```

## Methods

| Name | Description |
| --- | --- |
| [getCachedFileFolder](#getcachedfilefolder)() | The folder for temporary files that may be used as data cache. |
| [getCheckExcelRestriction](#getcheckexcelrestriction)() | Whether check restriction of excel file when user modify cells related objects. For example, excel does not allow inputting string value longer than 32K. When you input a value longer than 32K, it will be truncated. |
| [getClearData](#getcleardata)() | Make the workbook empty after saving the file. |
| [getCreateDirectory](#getcreatedirectory)() | If true and the directory does not exist, the directory will be automatically created before saving the file. |
| [getEncryptDocumentProperties](#getencryptdocumentproperties)() | Indicates whether encrypt document properties when saving as .xls file. The default value is true. |
| [getMergeAreas](#getmergeareas)() | Indicates whether merge the areas of conditional formatting and validation before saving the file. |
| [getRefreshChartCache](#getrefreshchartcache)() | Indicates whether to cache the latest data of the chart. |
| [getSaveFormat](#getsaveformat)() | Gets the save file format. See SaveFormat |
| [getSortExternalNames](#getsortexternalnames)() | Indicates whether sorting external defined names before saving file. |
| [getSortNames](#getsortnames)() | Indicates whether sorting defined names before saving file. |
| [getUpdateSmartArt](#getupdatesmartart)() | Indicates whether updating smart art setting. The default value is false. |
| [getValidateMergedAreas](#getvalidatemergedareas)() | Indicates whether validate merged cells before saving the file. |
| [getWarningCallback](#getwarningcallback)() | Gets warning callback. |
| [setCachedFileFolder](#setcachedfilefolder)(str) | The folder for temporary files that may be used as data cache. |
| [setCheckExcelRestriction](#setcheckexcelrestriction)(bool) | Whether check restriction of excel file when user modify cells related objects. For example, excel does not allow inputting string value longer than 32K. When you input a value longer than 32K, it will be truncated. |
| [setClearData](#setcleardata)(bool) | Make the workbook empty after saving the file. |
| [setCreateDirectory](#setcreatedirectory)(bool) | If true and the directory does not exist, the directory will be automatically created before saving the file. |
| [setEncryptDocumentProperties](#setencryptdocumentproperties)(bool) | Indicates whether encrypt document properties when saving as .xls file. The default value is true. |
| [setMergeAreas](#setmergeareas)(bool) | Indicates whether merge the areas of conditional formatting and validation before saving the file. |
| [setRefreshChartCache](#setrefreshchartcache)(bool) | Indicates whether to cache the latest data of the chart. |
| [setSortExternalNames](#setsortexternalnames)(bool) | Indicates whether sorting external defined names before saving file. |
| [setSortNames](#setsortnames)(bool) | Indicates whether sorting defined names before saving file. |
| [setUpdateSmartArt](#setupdatesmartart)(bool) | Indicates whether updating smart art setting. The default value is false. |
| [setValidateMergedAreas](#setvalidatemergedareas)(bool) | Indicates whether validate merged cells before saving the file. |
| [setWarningCallback](#setwarningcallback)(IWarningCallback) | Sets warning callback. |

### getCachedFileFolder() {#getcachedfilefolder}

The folder for temporary files that may be used as data cache.

```python
def getCachedFileFolder(self) -> str
```

**Returns:** str

### getCheckExcelRestriction() {#getcheckexcelrestriction}

Whether check restriction of excel file when user modify cells related objects. For example, excel does not allow inputting string value longer than 32K. When you input a value longer than 32K, it will be truncated.

```python
def getCheckExcelRestriction(self) -> bool
```

**Returns:** bool

### getClearData() {#getcleardata}

Make the workbook empty after saving the file.

```python
def getClearData(self) -> bool
```

**Returns:** bool

### getCreateDirectory() {#getcreatedirectory}

If true and the directory does not exist, the directory will be automatically created before saving the file.

```python
def getCreateDirectory(self) -> bool
```

**Returns:** bool

### getEncryptDocumentProperties() {#getencryptdocumentproperties}

Indicates whether encrypt document properties when saving as .xls file. The default value is true.

```python
def getEncryptDocumentProperties(self) -> bool
```

**Returns:** bool

### getMergeAreas() {#getmergeareas}

Indicates whether merge the areas of conditional formatting and validation before saving the file.

```python
def getMergeAreas(self) -> bool
```

**Returns:** bool

### getRefreshChartCache() {#getrefreshchartcache}

Indicates whether to cache the latest data of the chart.

```python
def getRefreshChartCache(self) -> bool
```

**Returns:** bool

### getSaveFormat() {#getsaveformat}

Gets the save file format. See SaveFormat

```python
def getSaveFormat(self) -> int
```

**Returns:** int

### getSortExternalNames() {#getsortexternalnames}

Indicates whether sorting external defined names before saving file.

```python
def getSortExternalNames(self) -> bool
```

**Returns:** bool

### getSortNames() {#getsortnames}

Indicates whether sorting defined names before saving file.

```python
def getSortNames(self) -> bool
```

**Returns:** bool

### getUpdateSmartArt() {#getupdatesmartart}

Indicates whether updating smart art setting. The default value is false.

```python
def getUpdateSmartArt(self) -> bool
```

**Returns:** bool

### getValidateMergedAreas() {#getvalidatemergedareas}

Indicates whether validate merged cells before saving the file.

```python
def getValidateMergedAreas(self) -> bool
```

**Returns:** bool

### getWarningCallback() {#getwarningcallback}

Gets warning callback.

```python
def getWarningCallback(self) -> IWarningCallback
```

**Returns:** [IWarningCallback](../../../asposecells.api/iwarningcallback/)

### setCachedFileFolder(str) {#setcachedfilefolder}

The folder for temporary files that may be used as data cache.

```python
def setCachedFileFolder(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setCheckExcelRestriction(bool) {#setcheckexcelrestriction}

Whether check restriction of excel file when user modify cells related objects. For example, excel does not allow inputting string value longer than 32K. When you input a value longer than 32K, it will be truncated.

```python
def setCheckExcelRestriction(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setClearData(bool) {#setcleardata}

Make the workbook empty after saving the file.

```python
def setClearData(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setCreateDirectory(bool) {#setcreatedirectory}

If true and the directory does not exist, the directory will be automatically created before saving the file.

```python
def setCreateDirectory(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setEncryptDocumentProperties(bool) {#setencryptdocumentproperties}

Indicates whether encrypt document properties when saving as .xls file. The default value is true.

```python
def setEncryptDocumentProperties(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setMergeAreas(bool) {#setmergeareas}

Indicates whether merge the areas of conditional formatting and validation before saving the file.

```python
def setMergeAreas(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setRefreshChartCache(bool) {#setrefreshchartcache}

Indicates whether to cache the latest data of the chart.

```python
def setRefreshChartCache(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setSortExternalNames(bool) {#setsortexternalnames}

Indicates whether sorting external defined names before saving file.

```python
def setSortExternalNames(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setSortNames(bool) {#setsortnames}

Indicates whether sorting defined names before saving file.

```python
def setSortNames(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setUpdateSmartArt(bool) {#setupdatesmartart}

Indicates whether updating smart art setting. The default value is false.

```python
def setUpdateSmartArt(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setValidateMergedAreas(bool) {#setvalidatemergedareas}

Indicates whether validate merged cells before saving the file.

```python
def setValidateMergedAreas(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setWarningCallback(IWarningCallback) {#setwarningcallback}

Sets warning callback.

```python
def setWarningCallback(self, value : IWarningCallback) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IWarningCallback |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

