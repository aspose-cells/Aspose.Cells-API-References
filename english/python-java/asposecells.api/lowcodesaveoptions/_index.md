---
title: "LowCodeSaveOptions Class"
linktitle: "LowCodeSaveOptions"
articleTitle: "LowCodeSaveOptions"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.LowCodeSaveOptions class. Options for saving generated results in low code way."
type: docs
weight: 3960
url: "/python-java/asposecells.api/lowcodesaveoptions/"
keywords: "LowCodeSaveOptions, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## LowCodeSaveOptions class

Options for saving generated results in low code way.

```python
class LowCodeSaveOptions
```

## Constructors

| Name | Description |
| --- | --- |
| [LowCodeSaveOptions](#constructor)() | Initializes a new instance of the LowCodeSaveOptions class. |

## Methods

| Name | Description |
| --- | --- |
| [getOutputFile](#getoutputfile)() | Gets the file(with path if needed) for saving the generated data. When setting this property with value other than null or empty string, LowCodeSaveOptions.getOutputStream() will be ignored. |
| [getOutputStream](#getoutputstream)() | Gets the Stream for writing the generated data to. When setting this property with value other than null, LowCodeSaveOptions.getOutputFile() will be ignored. |
| [getSaveFormat](#getsaveformat)() | Gets the save format for the output. Generally, for specific process in low code way, only some specific formats are allowed. Please specify the correct format for corresponding process, otherwise unexpected result or even exception may be caused. See SaveFormat |
| [setOutputFile](#setoutputfile)(str) | Sets the file(with path if needed) for saving the generated data. When setting this property with value other than null or empty string, LowCodeSaveOptions.getOutputStream() will be ignored. |
| [setOutputStream](#setoutputstream)(InputStream) | Sets the Stream for writing the generated data to. When setting this property with value other than null, LowCodeSaveOptions.getOutputFile() will be ignored. |
| [setSaveFormat](#setsaveformat)(int) | Sets the save format for the output. Generally, for specific process in low code way, only some specific formats are allowed. Please specify the correct format for corresponding process, otherwise unexpected result or even exception may be caused. See SaveFormat |

### LowCodeSaveOptions() {#constructor}

Initializes a new instance of the LowCodeSaveOptions class.

### getOutputFile() {#getoutputfile}

Gets the file(with path if needed) for saving the generated data. When setting this property with value other than null or empty string, LowCodeSaveOptions.getOutputStream() will be ignored.

```python
def getOutputFile(self) -> str
```

**Returns:** str

### getOutputStream() {#getoutputstream}

Gets the Stream for writing the generated data to. When setting this property with value other than null, LowCodeSaveOptions.getOutputFile() will be ignored.

```python
def getOutputStream(self) -> java.io.InputStream
```

**Returns:** [InputStream](https://docs.oracle.com/javase/8/docs/api/java/io/InputStream.html)

### getSaveFormat() {#getsaveformat}

Gets the save format for the output. Generally, for specific process in low code way, only some specific formats are allowed. Please specify the correct format for corresponding process, otherwise unexpected result or even exception may be caused. See SaveFormat

```python
def getSaveFormat(self) -> int
```

**Returns:** int

### setOutputFile(str) {#setoutputfile}

Sets the file(with path if needed) for saving the generated data. When setting this property with value other than null or empty string, LowCodeSaveOptions.getOutputStream() will be ignored.

```python
def setOutputFile(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setOutputStream(InputStream) {#setoutputstream}

Sets the Stream for writing the generated data to. When setting this property with value other than null, LowCodeSaveOptions.getOutputFile() will be ignored.

```python
def setOutputStream(self, value : java.io.InputStream) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | InputStream |  |

**Returns:** None

### setSaveFormat(int) {#setsaveformat}

Sets the save format for the output. Generally, for specific process in low code way, only some specific formats are allowed. Please specify the correct format for corresponding process, otherwise unexpected result or even exception may be caused. See SaveFormat

```python
def setSaveFormat(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

