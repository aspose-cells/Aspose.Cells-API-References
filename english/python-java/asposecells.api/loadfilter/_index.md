---
title: "LoadFilter Class"
linktitle: "LoadFilter"
articleTitle: "LoadFilter"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.LoadFilter class. Represents the filter that provides options for loading data when loading workbook from template."
type: docs
weight: 3850
url: "/python-java/asposecells.api/loadfilter/"
keywords: "LoadFilter, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## LoadFilter class

Represents the filter that provides options for loading data when loading workbook from template.

```python
class LoadFilter
```

## Constructors

| Name | Description |
| --- | --- |
| [LoadFilter](#constructor)() | Initializes a new instance of the LoadFilter class. |
| [LoadFilter](#constructor_1)(int) | Initializes a new instance of the LoadFilter class. |

## Methods

| Name | Description |
| --- | --- |
| [getLoadDataFilterOptions](#getloaddatafilteroptions)() | The filter options to denote what data should be loaded. See LoadDataFilterOptions |
| [getSheetsInLoadingOrder](#getsheetsinloadingorder)() | Specifies the sheets(indices) and order to be loaded. Default is null, that denotes to load all sheets in the default order in template file. If not null and some sheet's index is not in the returned array, then the sheet will not be loaded. |
| [setLoadDataFilterOptions](#setloaddatafilteroptions)(int) | The filter options to denote what data should be loaded. See LoadDataFilterOptions |
| [startSheet](#startsheet)(Worksheet) | Prepares filter options before loading given worksheet. User's implementation of LoadFilter can change the LoadDataFilterOptions here to denote how to load data for this worksheet. |

### LoadFilter() {#constructor}

Initializes a new instance of the LoadFilter class.

### LoadFilter(int) {#constructor_1}

Initializes a new instance of the LoadFilter class.

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### getLoadDataFilterOptions() {#getloaddatafilteroptions}

The filter options to denote what data should be loaded. See LoadDataFilterOptions

```python
def getLoadDataFilterOptions(self) -> int
```

**Returns:** int

### getSheetsInLoadingOrder() {#getsheetsinloadingorder}

Specifies the sheets(indices) and order to be loaded. Default is null, that denotes to load all sheets in the default order in template file. If not null and some sheet's index is not in the returned array, then the sheet will not be loaded.

```python
def getSheetsInLoadingOrder(self) -> list[int]
```

**Returns:** list[int]

### setLoadDataFilterOptions(int) {#setloaddatafilteroptions}

The filter options to denote what data should be loaded. See LoadDataFilterOptions

```python
def setLoadDataFilterOptions(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### startSheet(Worksheet) {#startsheet}

Prepares filter options before loading given worksheet. User's implementation of LoadFilter can change the LoadDataFilterOptions here to denote how to load data for this worksheet.

```python
def startSheet(self, sheet : Worksheet) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| sheet | Worksheet | The worksheet to be loaded. |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

