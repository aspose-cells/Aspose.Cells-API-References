---
title: "Metered Class"
linktitle: "Metered"
articleTitle: "Metered"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.Metered class. Provides methods to set metered key."
type: docs
weight: 4150
url: "/python-java/asposecells.api/metered/"
keywords: "Metered, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## Metered class

Provides methods to set metered key.

```python
class Metered
```

## Constructors

| Name | Description |
| --- | --- |
| [Metered](#constructor)() | Initializes a new instance of the Metered class. |

## Methods

| Name | Description |
| --- | --- |
| [getConsumptionCredit](#getconsumptioncredit)() | Gets consumption credit |
| [getConsumptionQuantity](#getconsumptionquantity)() | Gets consumption file size |
| [getProductName](#getproductname)() | Gets product name |
| [isMeteredLicensed](#ismeteredlicensed)() | Check whether metered is licensed |
| [setMeteredKey](#setmeteredkey)(str, str) | Sets metered public and private key. If you purchase metered license, when start application, this API should be called, normally, this is enough. However, if always fail to upload consumption data and exceed 24 hours, the license will be set to evaluation status, to avoid such case, you should regularly check the license status, if it is evaluation status, call this API again. |

### Metered() {#constructor}

Initializes a new instance of the Metered class.

### getConsumptionCredit() {#getconsumptioncredit}

Gets consumption credit

```python
def getConsumptionCredit(self) -> float
```

**Returns:** float

### getConsumptionQuantity() {#getconsumptionquantity}

Gets consumption file size

```python
def getConsumptionQuantity(self) -> float
```

**Returns:** float

### getProductName() {#getproductname}

Gets product name

```python
def getProductName(self) -> str
```

**Returns:** str

### isMeteredLicensed() {#ismeteredlicensed}

Check whether metered is licensed

```python
def isMeteredLicensed(self) -> bool
```

**Returns:** bool

### setMeteredKey(str, str) {#setmeteredkey}

Sets metered public and private key. If you purchase metered license, when start application, this API should be called, normally, this is enough. However, if always fail to upload consumption data and exceed 24 hours, the license will be set to evaluation status, to avoid such case, you should regularly check the license status, if it is evaluation status, call this API again.

```python
def setMeteredKey(self, publicKey : str, privateKey : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| publicKey | str | public key |
| privateKey | str | private key |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

