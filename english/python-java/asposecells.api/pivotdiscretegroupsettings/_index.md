---
title: "PivotDiscreteGroupSettings Class"
linktitle: "PivotDiscreteGroupSettings"
articleTitle: "PivotDiscreteGroupSettings"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.PivotDiscreteGroupSettings class. Rrepsents the discrete group of pivot field"
type: docs
weight: 5050
url: "/python-java/asposecells.api/pivotdiscretegroupsettings/"
keywords: "PivotDiscreteGroupSettings, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## PivotDiscreteGroupSettings class

Rrepsents the discrete group of pivot field

```python
class PivotDiscreteGroupSettings : PivotFieldGroupSettings
```

## Methods

| Name | Description |
| --- | --- |
| [getDiscreteItems](#getdiscreteitems)() | Gets the discrete items. |
| [getItems](#getitems)() | :deprecated: Use PivotField.GroupBy(DiscreteGroupItem[], bool) method instead. |
| [getType](#gettype)() | Gets the group type. See PivotFieldGroupType |

### getDiscreteItems() {#getdiscreteitems}

Gets the discrete items.

```python
def getDiscreteItems(self) -> list[DiscreteGroupItem]
```

**Returns:** list[DiscreteGroupItem]

### getItems() {#getitems}

:deprecated: Use PivotField.GroupBy(DiscreteGroupItem[], bool) method instead.

```python
def getItems(self) -> list[CustomPiovtFieldGroupItem]
```

**Returns:** list[CustomPiovtFieldGroupItem]

### getType() {#gettype}

Gets the group type. See PivotFieldGroupType

```python
def getType(self) -> int
```

**Returns:** int

### See Also

* class [PivotFieldGroupSettings](../pivotfieldgroupsettings/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

