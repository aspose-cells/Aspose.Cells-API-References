---
title: "ConditionalFormattingValue Class"
linktitle: "ConditionalFormattingValue"
articleTitle: "ConditionalFormattingValue"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.ConditionalFormattingValue class. Describes the values of the interpolation points in a gradient scale, dataBar or iconSet."
type: docs
weight: 1190
url: "/python-java/asposecells.api/conditionalformattingvalue/"
keywords: "ConditionalFormattingValue, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## ConditionalFormattingValue class

Describes the values of the interpolation points in a gradient scale, dataBar or iconSet.

```python
class ConditionalFormattingValue
```

## Methods

| Name | Description |
| --- | --- |
| [getType](#gettype)() | Gets the type of this conditional formatting value object. Setting the type to FormatConditionValueType.Min or FormatConditionValueType.Max will auto set "Value" to null. See FormatConditionValueType |
| [getValue](#getvalue)() | Gets the value of this conditional formatting value object. It should be used in conjunction with Type. |
| [isGTE](#isgte)() | Gets the Greater Than Or Equal flag. Use only for icon sets, determines whether this threshold value uses the greater than or equal to operator. 'false' indicates 'greater than' is used instead of 'greater than or equal to'. Default value is true. |
| [setGTE](#setgte)(bool) | Sets the Greater Than Or Equal flag. Use only for icon sets, determines whether this threshold value uses the greater than or equal to operator. 'false' indicates 'greater than' is used instead of 'greater than or equal to'. Default value is true. |
| [setType](#settype)(int) | Sets the type of this conditional formatting value object. Setting the type to FormatConditionValueType.Min or FormatConditionValueType.Max will auto set "Value" to null. See FormatConditionValueType |
| [setValue](#setvalue)(Any) | Sets the value of this conditional formatting value object. It should be used in conjunction with Type. |

### getType() {#gettype}

Gets the type of this conditional formatting value object. Setting the type to FormatConditionValueType.Min or FormatConditionValueType.Max will auto set "Value" to null. See FormatConditionValueType

```python
def getType(self) -> int
```

**Returns:** int

### getValue() {#getvalue}

Gets the value of this conditional formatting value object. It should be used in conjunction with Type.

```python
def getValue(self) -> Any
```

**Returns:** Any

### isGTE() {#isgte}

Gets the Greater Than Or Equal flag. Use only for icon sets, determines whether this threshold value uses the greater than or equal to operator. 'false' indicates 'greater than' is used instead of 'greater than or equal to'. Default value is true.

```python
def isGTE(self) -> bool
```

**Returns:** bool

### setGTE(bool) {#setgte}

Sets the Greater Than Or Equal flag. Use only for icon sets, determines whether this threshold value uses the greater than or equal to operator. 'false' indicates 'greater than' is used instead of 'greater than or equal to'. Default value is true.

```python
def setGTE(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setType(int) {#settype}

Sets the type of this conditional formatting value object. Setting the type to FormatConditionValueType.Min or FormatConditionValueType.Max will auto set "Value" to null. See FormatConditionValueType

```python
def setType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setValue(Any) {#setvalue}

Sets the value of this conditional formatting value object. It should be used in conjunction with Type.

```python
def setValue(self, value : Any) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Any |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

