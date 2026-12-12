---
title: PivotTableRefreshOption Class 
linktitle: PivotTableRefreshOption
second_title: Aspose.Cells for Go via C++ API Reference
description: 'PivotTableRefreshOption class. Encapsulates the object that represents pivottablerefreshoption in Go.'
type: docs
weight: 200
url: /go-cpp/pivottablerefreshoption/
---

## PivotTableRefreshOption class

Represents the options of refreshing data source of the pivot table.

```go

type PivotTableRefreshOption struct  {
	ptr unsafe.Pointer
}

```
## Constructors

| Method | Description |
| --- | --- |
|[NewPivotTableRefreshOption](./newpivottablerefreshoption/) | Represents the options of refreshing data source of the pivot table. | 

## Methods

| Method | Description |
| --- | --- |
|[IsNull](./isnull/) | Checks whether the implementation object is nullptr. | 
|[GetReserveMissingPivotItemType](./getreservemissingpivotitemtype/) | Represents how to reserve missing pivot items. | 
|[SetReserveMissingPivotItemType](./setreservemissingpivotitemtype/) | Represents how to reserve missing pivot items. | 
|[IsKeepOriginalOrder](./iskeeporiginalorder/) | Indicates whether to keep pivot items' original order as old data source. | 
|[SetIsKeepOriginalOrder](./setiskeeporiginalorder/) | Indicates whether to keep pivot items' original order as old data source. | 
|[GetKeepCachedLocalGroupData](./getkeepcachedlocalgroupdata/) | Indicates whether to keep cached local group data if the maximum and minimum values remain unchanged.The default value is false which means refreshing group with local setting. | 
|[SetKeepCachedLocalGroupData](./setkeepcachedlocalgroupdata/) | Indicates whether to keep cached local group data if the maximum and minimum values remain unchanged.The default value is false which means refreshing group with local setting. | 
|[GetSignificantDigitsType](./getsignificantdigitstype/) | Gets and sets the type of significant digits for outputting numericvalues in this workbook. Default value is CellsHelper.SignificantDigitsType. | 
|[SetSignificantDigitsType](./setsignificantdigitstype/) | Gets and sets the type of significant digits for outputting numericvalues in this workbook. Default value is CellsHelper.SignificantDigitsType. | 
