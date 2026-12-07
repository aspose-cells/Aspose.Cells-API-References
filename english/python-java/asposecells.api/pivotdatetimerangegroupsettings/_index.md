---
title: "PivotDateTimeRangeGroupSettings Class"
linktitle: "PivotDateTimeRangeGroupSettings"
articleTitle: "PivotDateTimeRangeGroupSettings"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.PivotDateTimeRangeGroupSettings class. Represents the field grouped by date time range."
type: docs
weight: 5040
url: "/python-java/asposecells.api/pivotdatetimerangegroupsettings/"
keywords: "PivotDateTimeRangeGroupSettings, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## PivotDateTimeRangeGroupSettings class

Represents the field grouped by date time range.

```python
class PivotDateTimeRangeGroupSettings : PivotFieldGroupSettings
```

## Methods

| Name | Description |
| --- | --- |
| [getEnd](#getend)() | Gets the end date time of the group. |
| [getGroupByTypes](#getgroupbytypes)() | Gets the types of grouping by date time. See PivotGroupByType |
| [getInterval](#getinterval)() | Gets the internal of the group. |
| [getStart](#getstart)() | Gets the start date time of the group. |
| [getType](#gettype)() | Gets the data time group type. See PivotFieldGroupType |
| [isGroupedBy](#isgroupedby)(int) | Check whether the field is grouped by the type. |

### getEnd() {#getend}

Gets the end date time of the group.

```python
def getEnd(self) -> DateTime
```

**Returns:** [DateTime](../../../asposecells.api/datetime/)

### getGroupByTypes() {#getgroupbytypes}

Gets the types of grouping by date time. See PivotGroupByType

```python
def getGroupByTypes(self) -> list[int]
```

**Returns:** list[int]

### getInterval() {#getinterval}

Gets the internal of the group.

```python
def getInterval(self) -> float
```

**Returns:** float

### getStart() {#getstart}

Gets the start date time of the group.

```python
def getStart(self) -> DateTime
```

**Returns:** [DateTime](../../../asposecells.api/datetime/)

### getType() {#gettype}

Gets the data time group type. See PivotFieldGroupType

```python
def getType(self) -> int
```

**Returns:** int

### isGroupedBy(int) {#isgroupedby}

Check whether the field is grouped by the type.

```python
def isGroupedBy(self, type : int) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| type | int | PivotGroupByType. The group type |

**Returns:** bool

### See Also

* class [PivotFieldGroupSettings](../pivotfieldgroupsettings/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

