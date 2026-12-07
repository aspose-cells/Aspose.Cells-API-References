---
title: "ChartSplitType Enum"
linktitle: "ChartSplitType"
articleTitle: "ChartSplitType"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.ChartSplitType enum. Represents the way the two sections of either a pie of pie chart or a bar of pie chart are split."
type: docs
weight: 910
url: "/python-java/asposecells.api/chartsplittype/"
product_version: "26.11"
---
## ChartSplitType enumeration

Represents the way the two sections of either a pie of pie chart or a bar of pie chart are split.

```python
enum ChartSplitType
```

### Values

| Name | Value | Description |
| --- | --- | --- |
| POSITION |  | Represents the data points. The data points shall be split between the pie and the second chart by putting the last split position of the data points in the second chart. |
| VALUE |  | Represents the data points shall be split between the pie and the second chart by putting the data points with value less than Split Position in the second chart. |
| PERCENT_VALUE |  | Represents the data points that shall be split between the pie and the second chart by putting the points with a percentage less than the Split Position percent in the second chart. |
| CUSTOM |  | Represents the data points shall be split between the pie and the second chart according to the Custom Split values. |
| AUTO |  | Represents the data points that shall be split using the default mechanism for this chart type. |

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

