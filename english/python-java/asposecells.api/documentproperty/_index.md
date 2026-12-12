---
title: "DocumentProperty Class"
linktitle: "DocumentProperty"
articleTitle: "DocumentProperty"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.DocumentProperty class. Represents a custom or built-in document property."
type: docs
weight: 2000
url: "/python-java/asposecells.api/documentproperty/"
keywords: "DocumentProperty, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## DocumentProperty class

Represents a custom or built-in document property.

```python
class DocumentProperty
```

## Methods

| Name | Description |
| --- | --- |
| [getName](#getname)() | Returns the name of the property. |
| [getSource](#getsource)() | The linked content source. |
| [getType](#gettype)() | Gets the data type of the property. See PropertyType |
| [getValue](#getvalue)() | Gets the value of the property. |
| [isGeneratedName](#isgeneratedname)() | Returns true if this property does not have a name in the OLE2 storage and a unique name was generated only for the public API. |
| [isLinkedToContent](#islinkedtocontent)() | Indicates whether this property is linked to content |
| [setValue](#setvalue)(Any) | Sets the value of the property. |
| [toBool](#tobool)() | Returns the property value as bool. |
| [toDateTime](#todatetime)() | Returns the property value as DateTime in local timezone. |
| [toDouble](#todouble)() | Returns the property value as double. |
| [toInt](#toint)() | Returns the property value as integer. |
| [toString](#tostring)() | Returns the property value as a string. |

### getName() {#getname}

Returns the name of the property.

```python
def getName(self) -> str
```

**Returns:** str

### getSource() {#getsource}

The linked content source.

```python
def getSource(self) -> str
```

**Returns:** str

### getType() {#gettype}

Gets the data type of the property. See PropertyType

```python
def getType(self) -> int
```

**Returns:** int

### getValue() {#getvalue}

Gets the value of the property.

```python
def getValue(self) -> Any
```

**Returns:** Any

### isGeneratedName() {#isgeneratedname}

Returns true if this property does not have a name in the OLE2 storage and a unique name was generated only for the public API.

```python
def isGeneratedName(self) -> bool
```

**Returns:** bool

### isLinkedToContent() {#islinkedtocontent}

Indicates whether this property is linked to content

```python
def isLinkedToContent(self) -> bool
```

**Returns:** bool

### setValue(Any) {#setvalue}

Sets the value of the property.

```python
def setValue(self, value : Any) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Any |  |

**Returns:** None

### toBool() {#tobool}

Returns the property value as bool.

```python
def toBool(self) -> bool
```

**Returns:** bool

### toDateTime() {#todatetime}

Returns the property value as DateTime in local timezone.

```python
def toDateTime(self) -> DateTime
```

**Returns:** [DateTime](../../../asposecells.api/datetime/)

### toDouble() {#todouble}

Returns the property value as double.

```python
def toDouble(self) -> float
```

**Returns:** float

### toInt() {#toint}

Returns the property value as integer.

```python
def toInt(self) -> int
```

**Returns:** int

### toString() {#tostring}

Returns the property value as a string.

```python
def toString(self) -> str
```

**Returns:** str

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

