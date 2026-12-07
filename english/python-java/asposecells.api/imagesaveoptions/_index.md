---
title: "ImageSaveOptions Class"
linktitle: "ImageSaveOptions"
articleTitle: "ImageSaveOptions"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.ImageSaveOptions class. Represents image save options. For advanced usage, please use WorkbookRender or SheetRender."
type: docs
weight: 3400
url: "/python-java/asposecells.api/imagesaveoptions/"
keywords: "ImageSaveOptions, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## ImageSaveOptions class

Represents image save options. For advanced usage, please use [WorkbookRender](../workbookrender/) or [SheetRender](../sheetrender/).

```python
class ImageSaveOptions : SaveOptions
```

## Constructors

| Name | Description |
| --- | --- |
| [ImageSaveOptions](#constructor)() | Initializes a new instance of the ImageSaveOptions class. |
| [ImageSaveOptions](#constructor_1)(int) | Initializes a new instance of the ImageSaveOptions class. |

## Methods

| Name | Description |
| --- | --- |
| [getCachedFileFolder](../../asposecells.api/saveoptions/#getcachedfilefolder)() | The folder for temporary files that may be used as data cache. |
| [getCheckExcelRestriction](../../asposecells.api/saveoptions/#getcheckexcelrestriction)() | Whether check restriction of excel file when user modify cells related objects. For example, excel does not allow inputting string value longer than 32K. When you input a value longer than 32K, it will be truncated. |
| [getClearData](../../asposecells.api/saveoptions/#getcleardata)() | Make the workbook empty after saving the file. |
| [getCreateDirectory](../../asposecells.api/saveoptions/#getcreatedirectory)() | If true and the directory does not exist, the directory will be automatically created before saving the file. |
| [getEncryptDocumentProperties](../../asposecells.api/saveoptions/#getencryptdocumentproperties)() | Indicates whether encrypt document properties when saving as .xls file. The default value is true. |
| [getImageOrPrintOptions](#getimageorprintoptions)() | Additional image creation options. |
| [getMergeAreas](../../asposecells.api/saveoptions/#getmergeareas)() | Indicates whether merge the areas of conditional formatting and validation before saving the file. |
| [getRefreshChartCache](../../asposecells.api/saveoptions/#getrefreshchartcache)() | Indicates whether to cache the latest data of the chart. |
| [getSaveFormat](../../asposecells.api/saveoptions/#getsaveformat)() | Gets the save file format. See SaveFormat |
| [getSortExternalNames](../../asposecells.api/saveoptions/#getsortexternalnames)() | Indicates whether sorting external defined names before saving file. |
| [getSortNames](../../asposecells.api/saveoptions/#getsortnames)() | Indicates whether sorting defined names before saving file. |
| [getStreamProvider](#getstreamprovider)() | Gets the IStreamProvider for exporting objects. |
| [getUpdateSmartArt](../../asposecells.api/saveoptions/#getupdatesmartart)() | Indicates whether updating smart art setting. The default value is false. |
| [getValidateMergedAreas](../../asposecells.api/saveoptions/#getvalidatemergedareas)() | Indicates whether validate merged cells before saving the file. |
| [getWarningCallback](../../asposecells.api/saveoptions/#getwarningcallback)() | Gets warning callback. |
| [setCachedFileFolder](../../asposecells.api/saveoptions/#setcachedfilefolder)(str) | The folder for temporary files that may be used as data cache. |
| [setCheckExcelRestriction](../../asposecells.api/saveoptions/#setcheckexcelrestriction)(bool) | Whether check restriction of excel file when user modify cells related objects. For example, excel does not allow inputting string value longer than 32K. When you input a value longer than 32K, it will be truncated. |
| [setClearData](../../asposecells.api/saveoptions/#setcleardata)(bool) | Make the workbook empty after saving the file. |
| [setCreateDirectory](../../asposecells.api/saveoptions/#setcreatedirectory)(bool) | If true and the directory does not exist, the directory will be automatically created before saving the file. |
| [setEncryptDocumentProperties](../../asposecells.api/saveoptions/#setencryptdocumentproperties)(bool) | Indicates whether encrypt document properties when saving as .xls file. The default value is true. |
| [setMergeAreas](../../asposecells.api/saveoptions/#setmergeareas)(bool) | Indicates whether merge the areas of conditional formatting and validation before saving the file. |
| [setRefreshChartCache](../../asposecells.api/saveoptions/#setrefreshchartcache)(bool) | Indicates whether to cache the latest data of the chart. |
| [setSortExternalNames](../../asposecells.api/saveoptions/#setsortexternalnames)(bool) | Indicates whether sorting external defined names before saving file. |
| [setSortNames](../../asposecells.api/saveoptions/#setsortnames)(bool) | Indicates whether sorting defined names before saving file. |
| [setStreamProvider](#setstreamprovider)(IStreamProvider) | Sets the IStreamProvider for exporting objects. |
| [setUpdateSmartArt](../../asposecells.api/saveoptions/#setupdatesmartart)(bool) | Indicates whether updating smart art setting. The default value is false. |
| [setValidateMergedAreas](../../asposecells.api/saveoptions/#setvalidatemergedareas)(bool) | Indicates whether validate merged cells before saving the file. |
| [setWarningCallback](../../asposecells.api/saveoptions/#setwarningcallback)(IWarningCallback) | Sets warning callback. |

### ImageSaveOptions() {#constructor}

Initializes a new instance of the ImageSaveOptions class.

### ImageSaveOptions(int) {#constructor_1}

Initializes a new instance of the ImageSaveOptions class.

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### getImageOrPrintOptions() {#getimageorprintoptions}

Additional image creation options.

```python
def getImageOrPrintOptions(self) -> ImageOrPrintOptions
```

**Returns:** [ImageOrPrintOptions](../../../asposecells.api/imageorprintoptions/)

### getStreamProvider() {#getstreamprovider}

Gets the IStreamProvider for exporting objects.

```python
def getStreamProvider(self) -> IStreamProvider
```

**Returns:** [IStreamProvider](../../../asposecells.api/istreamprovider/)

### setStreamProvider(IStreamProvider) {#setstreamprovider}

Sets the IStreamProvider for exporting objects.

```python
def setStreamProvider(self, value : IStreamProvider) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IStreamProvider |  |

**Returns:** None

### See Also

* class [SaveOptions](../saveoptions/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

