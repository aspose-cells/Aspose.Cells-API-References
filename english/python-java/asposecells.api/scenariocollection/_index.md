---
title: "ScenarioCollection Class"
linktitle: "ScenarioCollection"
articleTitle: "ScenarioCollection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.ScenarioCollection class. Represents the list of scenarios."
type: docs
weight: 6220
url: "/python-java/asposecells.api/scenariocollection/"
keywords: "ScenarioCollection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## ScenarioCollection class

Represents the list of scenarios.

```python
class ScenarioCollection : CollectionBase
```

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(str) | Adds a scenario. |
| [add](../../asposecells.api/collectionbase/#add)(Any) | Adds an item to the CollectionBase instance. |
| [clear](../../asposecells.api/collectionbase/#clear)() | Removes all objects from the CollectionBase instance. |
| [contains](../../asposecells.api/collectionbase/#contains)(Any) | Return whether instance contains this object |
| [get](#get)(int) | Gets the Scenario object by the index. |
| [getActiveIndex](#getactiveindex)() | Gets which scenario is selected. |
| [getCount](../../asposecells.api/collectionbase/#getcount)() | Gets the number of elements contained in the CollectionBase instance. |
| [getLastSelected](#getlastselected)() | Indicates which scenario was last selected by the user to be run/shown. |
| [indexOf](../../asposecells.api/collectionbase/#indexof)(Any) | Determines the index of a specific item in the CollectionBase instance. |
| [iterator](../../asposecells.api/collectionbase/#iterator)() | Returns an enumerator that iterates through the CollectionBase instance. |
| [removeAt](../../asposecells.api/collectionbase/#removeat)(int) | Removes the item at the specified index. |
| [setActiveIndex](#setactiveindex)(int) | Sets which scenario is selected. |
| [setLastSelected](#setlastselected)(int) | Indicates which scenario was last selected by the user to be run/shown. |

### add(str) {#add}

Adds a scenario.

```python
def add(self, name : str) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | str | The name of scenario. |

**Returns:** The index in the list of scenarios.

### get(int) {#get}

Gets the Scenario object by the index.

```python
def get(self, index : int) -> Scenario
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The specific index in the list. |

**Returns:** [Scenario](../../../asposecells.api/scenario/)

### getActiveIndex() {#getactiveindex}

Gets which scenario is selected.

```python
def getActiveIndex(self) -> int
```

**Returns:** int

### getLastSelected() {#getlastselected}

Indicates which scenario was last selected by the user to be run/shown.

```python
def getLastSelected(self) -> int
```

**Returns:** int

### setActiveIndex(int) {#setactiveindex}

Sets which scenario is selected.

```python
def setActiveIndex(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setLastSelected(int) {#setlastselected}

Indicates which scenario was last selected by the user to be run/shown.

```python
def setLastSelected(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### See Also

* class [CollectionBase](../collectionbase/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

