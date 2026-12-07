---
title: "StreamProviderOptions Class"
linktitle: "StreamProviderOptions"
articleTitle: "StreamProviderOptions"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.StreamProviderOptions class. Represents the stream options."
type: docs
weight: 7050
url: "/python-java/asposecells.api/streamprovideroptions/"
keywords: "StreamProviderOptions, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## StreamProviderOptions class

Represents the stream options.

```python
class StreamProviderOptions
```

## Constructors

| Name | Description |
| --- | --- |
| [StreamProviderOptions](#constructor)(int, str) | Initializes a new instance of the StreamProviderOptions class. |
| [StreamProviderOptions](#constructor_1)() | Initializes a new instance of the StreamProviderOptions class. |

## Methods

| Name | Description |
| --- | --- |
| [getCustomPath](#getcustompath)() | The user custom path(URL) saved in generated html file for the referred source. If not defined by user, DefaultPath will be used. For example, the sheet data will be saved by user to d:/sheet001.htm, the url used in the main html file should be "d:/sheet001.htm" or other valid relative path that can be accessed by the main html file. |
| [getDefaultPath](#getdefaultpath)() | The default path(URL) saved in generated html file for the referred source. For example, the sheet data saved in xxx_files/sheet001.htm, the url used in the main html file should be like "src="xxx_files/sheet001.htm"" |
| [getInputStream](#getinputstream)() | Gets the input stream to get data. |
| [getResourceLoadingType](#getresourceloadingtype)() | Gets the type of loading resource. See ResourceLoadingType |
| [getStream](#getstream)() | Gets the output stream to write saved data. |
| [setCustomPath](#setcustompath)(str) | The user custom path(URL) saved in generated html file for the referred source. If not defined by user, DefaultPath will be used. For example, the sheet data will be saved by user to d:/sheet001.htm, the url used in the main html file should be "d:/sheet001.htm" or other valid relative path that can be accessed by the main html file. |
| [setInputStream](#setinputstream)(InputStream) | Sets the input stream to get data. |
| [setResourceLoadingType](#setresourceloadingtype)(int) | Sets the type of loading resource. See ResourceLoadingType |
| [setStream](#setstream)(OutputStream) | Sets the output stream to write saved data. |

### StreamProviderOptions(int, str) {#constructor}

Initializes a new instance of the StreamProviderOptions class.

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |
| value2 | str |  |

### StreamProviderOptions() {#constructor_1}

Initializes a new instance of the StreamProviderOptions class.

### getCustomPath() {#getcustompath}

The user custom path(URL) saved in generated html file for the referred source. If not defined by user, DefaultPath will be used. For example, the sheet data will be saved by user to d:/sheet001.htm, the url used in the main html file should be "d:/sheet001.htm" or other valid relative path that can be accessed by the main html file.

```python
def getCustomPath(self) -> str
```

**Returns:** str

### getDefaultPath() {#getdefaultpath}

The default path(URL) saved in generated html file for the referred source. For example, the sheet data saved in xxx_files/sheet001.htm, the url used in the main html file should be like "src="xxx_files/sheet001.htm""

```python
def getDefaultPath(self) -> str
```

**Returns:** str

### getInputStream() {#getinputstream}

Gets the input stream to get data.

```python
def getInputStream(self) -> InputStream
```

**Returns:** [InputStream](https://docs.oracle.com/javase/8/docs/api/java/io/InputStream.html)

### getResourceLoadingType() {#getresourceloadingtype}

Gets the type of loading resource. See ResourceLoadingType

```python
def getResourceLoadingType(self) -> int
```

**Returns:** int

### getStream() {#getstream}

Gets the output stream to write saved data.

```python
def getStream(self) -> OutputStream
```

**Returns:** [OutputStream](https://docs.oracle.com/javase/8/docs/api/java/io/OutputStream.html)

### setCustomPath(str) {#setcustompath}

The user custom path(URL) saved in generated html file for the referred source. If not defined by user, DefaultPath will be used. For example, the sheet data will be saved by user to d:/sheet001.htm, the url used in the main html file should be "d:/sheet001.htm" or other valid relative path that can be accessed by the main html file.

```python
def setCustomPath(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setInputStream(InputStream) {#setinputstream}

Sets the input stream to get data.

```python
def setInputStream(self, value : InputStream) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | InputStream |  |

**Returns:** None

### setResourceLoadingType(int) {#setresourceloadingtype}

Sets the type of loading resource. See ResourceLoadingType

```python
def setResourceLoadingType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setStream(OutputStream) {#setstream}

Sets the output stream to write saved data.

```python
def setStream(self, value : OutputStream) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | OutputStream |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

