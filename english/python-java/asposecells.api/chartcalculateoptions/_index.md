---
title: "ChartCalculateOptions Class"
linktitle: "ChartCalculateOptions"
articleTitle: "ChartCalculateOptions"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.ChartCalculateOptions class. Represents the options for calculating a chart."
type: docs
weight: 790
url: "/python-java/asposecells.api/chartcalculateoptions/"
keywords: "ChartCalculateOptions, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## ChartCalculateOptions class

Represents the options for calculating a chart.

```python
class ChartCalculateOptions
```

## Constructors

| Name | Description |
| --- | --- |
| [ChartCalculateOptions](#constructor)() | Initializes a new instance of the ChartCalculateOptions class. |

## Methods

| Name | Description |
| --- | --- |
| [getUpdateAllPoints](#getupdateallpoints)() | Whether update all data points when performing the chart calculation. Default: False. When you want to get the value for each data point in the chart specifically, set it to true. If this parameter is set to True, the new data points may be generated when chart is calculated. This could make the Excel file larger. |
| [setUpdateAllPoints](#setupdateallpoints)(bool) | Whether update all data points when performing the chart calculation. Default: False. When you want to get the value for each data point in the chart specifically, set it to true. If this parameter is set to True, the new data points may be generated when chart is calculated. This could make the Excel file larger. |

### ChartCalculateOptions() {#constructor}

Initializes a new instance of the ChartCalculateOptions class.

### getUpdateAllPoints() {#getupdateallpoints}

Whether update all data points when performing the chart calculation. Default: False. When you want to get the value for each data point in the chart specifically, set it to true. If this parameter is set to True, the new data points may be generated when chart is calculated. This could make the Excel file larger.

```python
def getUpdateAllPoints(self) -> bool
```

**Returns:** bool

### setUpdateAllPoints(bool) {#setupdateallpoints}

Whether update all data points when performing the chart calculation. Default: False. When you want to get the value for each data point in the chart specifically, set it to true. If this parameter is set to True, the new data points may be generated when chart is calculated. This could make the Excel file larger.

```python
def setUpdateAllPoints(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

