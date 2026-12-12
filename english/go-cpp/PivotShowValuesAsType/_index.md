---
title: PivotShowValuesAsType Enum 
linktitle: PivotShowValuesAsType
second_title: Aspose.Cells for Go via C++ API Reference
description: 'PivotShowValuesAsType enum. Encapsulates the object that represents pivotshowvaluesastype in Go.'
type: docs
weight: 200
url: /go-cpp/pivotshowvaluesastype/
---

## PivotShowValuesAsType Enum

Represents the calculation type for the "Show Values As" feature of pivot field values.

```go

type PivotShowValuesAsType int32


```

## Fields

| Field | Description |
| --- | --- |
|[Normal](./normal/) | Represents raw value, no custom calculation. | 
|[DifferenceFrom](./differencefrom/) | Shows the value as the difference from a specified base item. | 
|[PercentageOf](./percentageof/) | Shows the value as a percentage of a specified base item. | 
|[PercentageDifferenceFrom](./percentagedifferencefrom/) | Shows the value as percentage difference from a specified base item. | 
|[RunningTotalIn](./runningtotalin/) | Shows the value as a running total along the specified base field. | 
|[PercentageOfRow](./percentageofrow/) | Shows the value as percentage of the row total. | 
|[PercentageOfColumn](./percentageofcolumn/) | Shows the value as percentage of the column total. | 
|[PercentageOfTotal](./percentageoftotal/) | Shows the value as percentage of the grand total. | 
|[Index](./index/) | Index calculation: (Cell Value × Grand Total of Grand Totals) / (Row Grand Total × Column Grand Total). | 
|[PercentageOfParentRowTotal](./percentageofparentrowtotal/) | Shows the value as percentage of its parent row item total. | 
|[PercentageOfParentColumnTotal](./percentageofparentcolumntotal/) | Shows the value as percentage of its parent column item total. | 
|[PercentageOfParentTotal](./percentageofparenttotal/) | Shows the value as percentage of its parent item total in the specified base field. | 
|[PercentageOfRunningTotalIn](./percentageofrunningtotalin/) | Shows the value as percentage running total along the specified base field. | 
|[RankSmallestToLargest](./ranksmallesttolargest/) | Ranks values from smallest to largest within the specified base field. | 
|[RankLargestToSmallest](./ranklargesttosmallest/) | Ranks values from largest to smallest within the specified base field. | 
