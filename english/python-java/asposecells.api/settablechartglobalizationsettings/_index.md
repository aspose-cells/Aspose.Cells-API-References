---
title: "SettableChartGlobalizationSettings Class"
linktitle: "SettableChartGlobalizationSettings"
articleTitle: "SettableChartGlobalizationSettings"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.SettableChartGlobalizationSettings class. Implementation of PivotGlobalizationSettings that supports user to set/change pre-defined texts."
type: docs
weight: 6350
url: "/python-java/asposecells.api/settablechartglobalizationsettings/"
keywords: "SettableChartGlobalizationSettings, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## SettableChartGlobalizationSettings class

Implementation of [PivotGlobalizationSettings](../pivotglobalizationsettings/) that supports user to set/change pre-defined texts.

```python
class SettableChartGlobalizationSettings : ChartGlobalizationSettings
```

## Constructors

| Name | Description |
| --- | --- |
| [SettableChartGlobalizationSettings](#constructor)() | Initializes a new instance of the SettableChartGlobalizationSettings class. |

## Methods

| Name | Description |
| --- | --- |
| [getAxisTitleName](#getaxistitlename)() | Gets the name of Title for Axis. |
| [getAxisUnitName](#getaxisunitname)(int) | Gets the Name of Axis Unit. |
| [getChartTitleName](#getcharttitlename)() | Gets the name of Chart Title. |
| [getLegendDecreaseName](#getlegenddecreasename)() | Gets the name of Decrease for Legend. |
| [getLegendIncreaseName](#getlegendincreasename)() | Gets the name of increase for Legend. |
| [getLegendTotalName](#getlegendtotalname)() | Gets the name of Total for Legend. |
| [getOtherName](#getothername)() | Gets the name of "Other" labels for Chart. |
| [getSeriesName](#getseriesname)() | Gets the name of Series in the Chart. |
| [setAxisTitleName](#setaxistitlename)(str) | Sets the name of Title for Axis. |
| [setAxisUnitName](#setaxisunitname)(int, str) | Sets the Name of Axis Unit. |
| [setChartTitleName](#setcharttitlename)(str) | Sets the name of Chart Title. |
| [setLegendDecreaseName](#setlegenddecreasename)(str) | Sets the name of Decrease for Legend. |
| [setLegendIncreaseName](#setlegendincreasename)(str) | Sets the name of increase for Legend. |
| [setLegendTotalName](#setlegendtotalname)(str) | Sets the name of Total for Legend. |
| [setOtherName](#setothername)(str) | Sets the name of "Other" labels for Chart. |
| [setSeriesName](#setseriesname)(str) | Sets the name of Series in the Chart. |

### SettableChartGlobalizationSettings() {#constructor}

Initializes a new instance of the SettableChartGlobalizationSettings class.

### getAxisTitleName() {#getaxistitlename}

Gets the name of Title for Axis.

```python
def getAxisTitleName(self) -> str
```

**Returns:** str

### getAxisUnitName(int) {#getaxisunitname}

Gets the Name of Axis Unit.

```python
def getAxisUnitName(self, type : int) -> str
```

| Parameter | Type | Description |
| --- | --- | --- |
| type | int |  |

**Returns:** str

### getChartTitleName() {#getcharttitlename}

Gets the name of Chart Title.

```python
def getChartTitleName(self) -> str
```

**Returns:** str

### getLegendDecreaseName() {#getlegenddecreasename}

Gets the name of Decrease for Legend.

```python
def getLegendDecreaseName(self) -> str
```

**Returns:** str

### getLegendIncreaseName() {#getlegendincreasename}

Gets the name of increase for Legend.

```python
def getLegendIncreaseName(self) -> str
```

**Returns:** str

### getLegendTotalName() {#getlegendtotalname}

Gets the name of Total for Legend.

```python
def getLegendTotalName(self) -> str
```

**Returns:** str

### getOtherName() {#getothername}

Gets the name of "Other" labels for Chart.

```python
def getOtherName(self) -> str
```

**Returns:** str

### getSeriesName() {#getseriesname}

Gets the name of Series in the Chart.

```python
def getSeriesName(self) -> str
```

**Returns:** str

### setAxisTitleName(str) {#setaxistitlename}

Sets the name of Title for Axis.

```python
def setAxisTitleName(self, name : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str | local dependent name |

**Returns:** None

### setAxisUnitName(int, str) {#setaxisunitname}

Sets the Name of Axis Unit.

```python
def setAxisUnitName(self, type : int, name : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| type | int | DisplayUnitType. The unit type for displaying axis labels. |
| name | str | local dependent name |

**Returns:** None

### setChartTitleName(str) {#setcharttitlename}

Sets the name of Chart Title.

```python
def setChartTitleName(self, name : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str | local dependent name |

**Returns:** None

### setLegendDecreaseName(str) {#setlegenddecreasename}

Sets the name of Decrease for Legend.

```python
def setLegendDecreaseName(self, name : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str | local dependent name |

**Returns:** None

### setLegendIncreaseName(str) {#setlegendincreasename}

Sets the name of increase for Legend.

```python
def setLegendIncreaseName(self, name : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str | local dependent name |

**Returns:** None

### setLegendTotalName(str) {#setlegendtotalname}

Sets the name of Total for Legend.

```python
def setLegendTotalName(self, name : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str | local dependent name |

**Returns:** None

### setOtherName(str) {#setothername}

Sets the name of "Other" labels for Chart.

```python
def setOtherName(self, name : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str | local dependent name |

**Returns:** None

### setSeriesName(str) {#setseriesname}

Sets the name of Series in the Chart.

```python
def setSeriesName(self, name : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str | local dependent name |

**Returns:** None

### See Also

* class [ChartGlobalizationSettings](../chartglobalizationsettings/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

