---
title: "Encoding Class"
linktitle: "Encoding"
articleTitle: "Encoding"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.Encoding class. Represents a character encoding."
type: docs
weight: 2140
url: "/python-java/asposecells.api/encoding/"
keywords: "Encoding, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## Encoding class

Represents a character encoding.

```python
class Encoding
```

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Any) | Determines whether the specified Object is equal to the current instance. |
| [equals](#equals_1)(Encoding) | Determines whether the specified Encoding object is equal to the current instance. |
| [getASCII](#getascii)() | Gets an encoding for the ASCII (7-bit) character set. |
| [getBigEndianUnicode](#getbigendianunicode)() | Gets an encoding for the UTF-16 format using the big endian byte order. |
| [getDefault](#getdefault)() | Gets an encoding for the operating system's current ANSI code page. |
| [getEncoding](#getencoding)(int) | Returns the encoding associated with the specified code page identifier. |
| [getEncoding](#getencoding_1)(str) | Returns an encoding associated with the specified charset name. |
| [getEncoding](#getencoding_2)(Charset) | Returns an encoding associated with the specified charset object. |
| [getUTF7](#getutf7)() | Gets an encoding for the UTF-7 format. |
| [getUTF8](#getutf8)() | Gets an encoding for the UTF-8 format. |
| [getUTF8NoBOM](#getutf8nobom)() | Gets an encoding for the UTF-8 format without the UTF-8 identifier. |
| [getUnicode](#getunicode)() | Gets an encoding for the UTF-16 format using the little endian byte order. |

### equals(Any) {#equals}

Determines whether the specified Object is equal to the current instance.

```python
def equals(self, o : Any) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| o | Any | The Object to compare with the current instance. |

**Returns:** true if value is an instance of Encoding and is equal to the current instance; otherwise, false.

### equals(Encoding) {#equals_1}

Determines whether the specified Encoding object is equal to the current instance.

```python
def equals(self, other : Encoding) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| other | Encoding | The Encoding object to compare with the current instance. |

**Returns:** true if value is equal to the current instance; otherwise, false.

### getASCII() {#getascii}

Gets an encoding for the ASCII (7-bit) character set.

```python
def getASCII(self) -> Encoding
```

**Returns:** [Encoding](../../../asposecells.api/encoding/)

### getBigEndianUnicode() {#getbigendianunicode}

Gets an encoding for the UTF-16 format using the big endian byte order.

```python
def getBigEndianUnicode(self) -> Encoding
```

**Returns:** [Encoding](../../../asposecells.api/encoding/)

### getDefault() {#getdefault}

Gets an encoding for the operating system's current ANSI code page.

```python
def getDefault(self) -> Encoding
```

**Returns:** [Encoding](../../../asposecells.api/encoding/)

### getEncoding(int) {#getencoding}

Returns the encoding associated with the specified code page identifier.

```python
def getEncoding(self, codePage : int) -> Encoding
```

| Parameter | Type | Description |
| --- | --- | --- |
| codePage | int | The code page identifier of the preferred encoding. -or- 0, to use the default encoding. |

**Returns:** The Encoding object associated with the specified code page.

### getEncoding(str) {#getencoding_1}

Returns an encoding associated with the specified charset name.

```python
def getEncoding(self, charsetName : str) -> Encoding
```

| Parameter | Type | Description |
| --- | --- | --- |
| charsetName | str | specified charset name |

**Returns:** The Encoding object associated with the specified charset name.

### getEncoding(Charset) {#getencoding_2}

Returns an encoding associated with the specified charset object.

```python
def getEncoding(self, charset : Charset) -> Encoding
```

| Parameter | Type | Description |
| --- | --- | --- |
| charset | Charset | specified charset object |

**Returns:** The Encoding object associated with the specified charset object.

### getUTF7() {#getutf7}

Gets an encoding for the UTF-7 format.

```python
def getUTF7(self) -> Encoding
```

**Returns:** [Encoding](../../../asposecells.api/encoding/)

### getUTF8() {#getutf8}

Gets an encoding for the UTF-8 format.

```python
def getUTF8(self) -> Encoding
```

**Returns:** [Encoding](../../../asposecells.api/encoding/)

### getUTF8NoBOM() {#getutf8nobom}

Gets an encoding for the UTF-8 format without the UTF-8 identifier.

```python
def getUTF8NoBOM(self) -> Encoding
```

**Returns:** [Encoding](../../../asposecells.api/encoding/)

### getUnicode() {#getunicode}

Gets an encoding for the UTF-16 format using the little endian byte order.

```python
def getUnicode(self) -> Encoding
```

**Returns:** [Encoding](../../../asposecells.api/encoding/)

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

