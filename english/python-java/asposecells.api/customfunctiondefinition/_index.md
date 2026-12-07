---
title: "CustomFunctionDefinition Class"
linktitle: "CustomFunctionDefinition"
articleTitle: "CustomFunctionDefinition"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.CustomFunctionDefinition class. Definition of custom function for calculating with user's custom engine."
type: docs
weight: 1490
url: "/python-java/asposecells.api/customfunctiondefinition/"
keywords: "CustomFunctionDefinition, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## CustomFunctionDefinition class

Definition of custom function for calculating with user's custom engine.

```python
class CustomFunctionDefinition
```

## Constructors

| Name | Description |
| --- | --- |
| [CustomFunctionDefinition](#constructor)() | Initializes a new instance of the CustomFunctionDefinition class. |

## Methods

| Name | Description |
| --- | --- |
| [getArrayModeParameters](#getarraymodeparameters)(str) | Gets the indices of given custom function's parameters that need to be calculated in array mode. |

### CustomFunctionDefinition() {#constructor}

Initializes a new instance of the CustomFunctionDefinition class.

### getArrayModeParameters(str) {#getarraymodeparameters}

Gets the indices of given custom function's parameters that need to be calculated in array mode.

```python
def getArrayModeParameters(self, functionName : str) -> list[int]
```

| Parameter | Type | Description |
| --- | --- | --- |
| functionName | str | Name of the custom function. |

**Returns:** Indices of the parameters that need to be calculated in array mode for given custom function. Default is null, there is no parameter which needs to be calculated in array mode for the custom function.

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

