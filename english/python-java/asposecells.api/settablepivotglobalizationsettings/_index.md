---
title: "SettablePivotGlobalizationSettings Class"
linktitle: "SettablePivotGlobalizationSettings"
articleTitle: "SettablePivotGlobalizationSettings"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.SettablePivotGlobalizationSettings class. Implementation of PivotGlobalizationSettings that supports user to set/change pre-defined texts."
type: docs
weight: 6370
url: "/python-java/asposecells.api/settablepivotglobalizationsettings/"
keywords: "SettablePivotGlobalizationSettings, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## SettablePivotGlobalizationSettings class

Implementation of [PivotGlobalizationSettings](../pivotglobalizationsettings/) that supports user to set/change pre-defined texts.

```python
class SettablePivotGlobalizationSettings : PivotGlobalizationSettings
```

## Constructors

| Name | Description |
| --- | --- |
| [SettablePivotGlobalizationSettings](#constructor)() | Initializes a new instance of the SettablePivotGlobalizationSettings class. |

## Methods

| Name | Description |
| --- | --- |
| [getFormatOfDayGroup](../../asposecells.api/pivotglobalizationsettings/#getformatofdaygroup)() | Gets the number format of pivot day group. Only used when grouping the pivot field by days. The default vaule is "d-MMM"; |
| [getNameOfDataField](../../asposecells.api/pivotglobalizationsettings/#getnameofdatafield)(int, str) | Gets the display name of data pivot field. The default format is "Sum Of Field". |
| [getShortTextOf12Months](../../asposecells.api/pivotglobalizationsettings/#getshorttextof12months)() | Gets all short formatted string of 12 months. |
| [getTextOf24Hours](../../asposecells.api/pivotglobalizationsettings/#gettextof24hours)() | Gets all local formatted string of 24 hours. The default value is 12 AM, 1 AM, 2 AM, 3 AM, 4 AM, 5 AM, 6 AM, 7 AM, 8 AM, 9 AM, 10 AM, 11 AM, 12 PM, 1 PM, 2 PM, 3 PM, 4 PM, 5 PM, 6 PM, 7 PM, 8 PM, 9 PM, 10 PM, 11 PM. |
| [getTextOf4Quarters](../../asposecells.api/pivotglobalizationsettings/#gettextof4quarters)() | Gets the local text of 4 Quarters. |
| [getTextOf4Quaters](../../asposecells.api/pivotglobalizationsettings/#gettextof4quaters)() | :deprecated: Use PivotGlobalizationSettings.GetTextOf4Quarters() method instead. |
| [getTextOfAll](#gettextofall)() | Gets the text of "(All)" label in the PivotTable. |
| [getTextOfAllPeriods](../../asposecells.api/pivotglobalizationsettings/#gettextofallperiods)() | Gets the localized text of "All Periods". |
| [getTextOfColumnLabels](#gettextofcolumnlabels)() | Gets the text of "Column Labels" label in the PivotTable. |
| [getTextOfDataFieldHeader](#gettextofdatafieldheader)() | Gets the the text of the value area field header in the PivotTable. |
| [getTextOfDays](../../asposecells.api/pivotglobalizationsettings/#gettextofdays)() | Gets the local text of "Days". |
| [getTextOfEmptyData](#gettextofemptydata)() | Gets the text of "(blank)" label in the PivotTable. |
| [getTextOfGrandTotal](#gettextofgrandtotal)() | Gets the text of "Grand Total" label in the PivotTable. |
| [getTextOfHours](../../asposecells.api/pivotglobalizationsettings/#gettextofhours)() | Gets the local text of "Hours". |
| [getTextOfMinutes](../../asposecells.api/pivotglobalizationsettings/#gettextofminutes)() | Gets the local text of "Minutes". |
| [getTextOfMonths](../../asposecells.api/pivotglobalizationsettings/#gettextofmonths)() | Gets the local text of "Months". |
| [getTextOfMultipleItems](#gettextofmultipleitems)() | Gets the text of "(Multiple Items)" label in the PivotTable. |
| [getTextOfOr](../../asposecells.api/pivotglobalizationsettings/#gettextofor)() | Gets all local formatted string of "or". |
| [getTextOfProtectedName](#gettextofprotectedname)(str) | Gets the text for specified protected name. |
| [getTextOfProtection](../../asposecells.api/pivotglobalizationsettings/#gettextofprotection)() | :deprecated: Use PivotGlobalizationSettings.GetTextOfProtectedName(string) method instead. |
| [getTextOfQuarters](../../asposecells.api/pivotglobalizationsettings/#gettextofquarters)() | Get the local text of "Quarters". |
| [getTextOfRange](../../asposecells.api/pivotglobalizationsettings/#gettextofrange)() | Gets the local text of "Range" |
| [getTextOfRowLabels](#gettextofrowlabels)() | Gets the text of "Row Labels" label in the PivotTable. |
| [getTextOfSeconds](../../asposecells.api/pivotglobalizationsettings/#gettextofseconds)() | Gets the local text of "Seconds" |
| [getTextOfSubTotal](#gettextofsubtotal)(int) | Gets the text of PivotFieldSubtotalType type in the PivotTable. |
| [getTextOfTotal](#gettextoftotal)() | Gets the text of "Total" label in the PivotTable. You need to override this method when the PivotTable contains two or more PivotFields in the data area. |
| [getTextOfYears](../../asposecells.api/pivotglobalizationsettings/#gettextofyears)() | Gets the local text of "Years". |
| [setTextOfAll](#settextofall)(str) | Sets the text of "(All)" label in the PivotTable. |
| [setTextOfColumnLabels](#settextofcolumnlabels)(str) | Gets the text of "Column Labels" label in the PivotTable. |
| [setTextOfDataFieldHeader](#settextofdatafieldheader)(str) | Sets the the text of the value area field header in the PivotTable. |
| [setTextOfEmptyData](#settextofemptydata)(str) | Sets the text of "(blank)" label in the PivotTable. |
| [setTextOfGrandTotal](#settextofgrandtotal)(str) | Sets the text of "Grand Total" label in the PivotTable. |
| [setTextOfMultipleItems](#settextofmultipleitems)(str) | Sets the text of "(Multiple Items)" label in the PivotTable. |
| [setTextOfProtectedName](#settextofprotectedname)(str, str) | Sets the text for specific protected name. |
| [setTextOfRowLabels](#settextofrowlabels)(str) | Sets the text of "Row Labels" label in the PivotTable. |
| [setTextOfSubTotal](#settextofsubtotal)(int, str) | Sets the text of PivotFieldSubtotalType type in the PivotTable. |
| [setTextOfTotal](#settextoftotal)(str) | Sets the text of "Total" label in the PivotTable. |

### SettablePivotGlobalizationSettings() {#constructor}

Initializes a new instance of the SettablePivotGlobalizationSettings class.

### getTextOfAll() {#gettextofall}

Gets the text of "(All)" label in the PivotTable.

```python
def getTextOfAll(self) -> str
```

**Returns:** str

### getTextOfColumnLabels() {#gettextofcolumnlabels}

Gets the text of "Column Labels" label in the PivotTable.

```python
def getTextOfColumnLabels(self) -> str
```

**Returns:** str

### getTextOfDataFieldHeader() {#gettextofdatafieldheader}

Gets the the text of the value area field header in the PivotTable.

```python
def getTextOfDataFieldHeader(self) -> str
```

**Returns:** str

### getTextOfEmptyData() {#gettextofemptydata}

Gets the text of "(blank)" label in the PivotTable.

```python
def getTextOfEmptyData(self) -> str
```

**Returns:** str

### getTextOfGrandTotal() {#gettextofgrandtotal}

Gets the text of "Grand Total" label in the PivotTable.

```python
def getTextOfGrandTotal(self) -> str
```

**Returns:** str

### getTextOfMultipleItems() {#gettextofmultipleitems}

Gets the text of "(Multiple Items)" label in the PivotTable.

```python
def getTextOfMultipleItems(self) -> str
```

**Returns:** str

### getTextOfProtectedName(str) {#gettextofprotectedname}

Gets the text for specified protected name.

```python
def getTextOfProtectedName(self, protectedName : str) -> str
```

| Parameter | Type | Description |
| --- | --- | --- |
| protectedName | str | The protected name in PivotTable. |

**Returns:** The local prorected names of PivotTable.

### getTextOfRowLabels() {#gettextofrowlabels}

Gets the text of "Row Labels" label in the PivotTable.

```python
def getTextOfRowLabels(self) -> str
```

**Returns:** str

### getTextOfSubTotal(int) {#gettextofsubtotal}

Gets the text of PivotFieldSubtotalType type in the PivotTable.

```python
def getTextOfSubTotal(self, subTotalType : int) -> str
```

| Parameter | Type | Description |
| --- | --- | --- |
| subTotalType | int | PivotFieldSubtotalType. The PivotFieldSubtotalType |

**Returns:** The text of given type

### getTextOfTotal() {#gettextoftotal}

Gets the text of "Total" label in the PivotTable. You need to override this method when the PivotTable contains two or more PivotFields in the data area.

```python
def getTextOfTotal(self) -> str
```

**Returns:** str

### setTextOfAll(str) {#settextofall}

Sets the text of "(All)" label in the PivotTable.

```python
def setTextOfAll(self, text : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| text | str | custom text |

**Returns:** None

### setTextOfColumnLabels(str) {#settextofcolumnlabels}

Gets the text of "Column Labels" label in the PivotTable.

```python
def setTextOfColumnLabels(self, text : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| text | str | The text of column labels |

**Returns:** None

### setTextOfDataFieldHeader(str) {#settextofdatafieldheader}

Sets the the text of the value area field header in the PivotTable.

```python
def setTextOfDataFieldHeader(self, text : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| text | str | The text of data field header name |

**Returns:** None

### setTextOfEmptyData(str) {#settextofemptydata}

Sets the text of "(blank)" label in the PivotTable.

```python
def setTextOfEmptyData(self, text : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| text | str | The text of empty data |

**Returns:** None

### setTextOfGrandTotal(str) {#settextofgrandtotal}

Sets the text of "Grand Total" label in the PivotTable.

```python
def setTextOfGrandTotal(self, text : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| text | str | custom text |

**Returns:** None

### setTextOfMultipleItems(str) {#settextofmultipleitems}

Sets the text of "(Multiple Items)" label in the PivotTable.

```python
def setTextOfMultipleItems(self, text : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| text | str | custom text |

**Returns:** None

### setTextOfProtectedName(str, str) {#settextofprotectedname}

Sets the text for specific protected name.

```python
def setTextOfProtectedName(self, protectedName : str, text : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| protectedName | str | The protected name in PivotTable. |
| text | str | The local prorected names of PivotTable. |

**Returns:** None

### setTextOfRowLabels(str) {#settextofrowlabels}

Sets the text of "Row Labels" label in the PivotTable.

```python
def setTextOfRowLabels(self, text : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| text | str | The text of row labels |

**Returns:** None

### setTextOfSubTotal(int, str) {#settextofsubtotal}

Sets the text of PivotFieldSubtotalType type in the PivotTable.

```python
def setTextOfSubTotal(self, subTotalType : int, text : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| subTotalType | int | PivotFieldSubtotalType. The PivotFieldSubtotalType |
| text | str | The text of given type |

**Returns:** None

### setTextOfTotal(str) {#settextoftotal}

Sets the text of "Total" label in the PivotTable.

```python
def setTextOfTotal(self, text : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| text | str | custom text |

**Returns:** None

### See Also

* class [PivotGlobalizationSettings](../pivotglobalizationsettings/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

