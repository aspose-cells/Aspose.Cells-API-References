---
title: "PivotGlobalizationSettings Class"
linktitle: "PivotGlobalizationSettings"
articleTitle: "PivotGlobalizationSettings"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.PivotGlobalizationSettings class. Represents the globalization settings for pivot tables."
type: docs
weight: 5210
url: "/python-java/asposecells.api/pivotglobalizationsettings/"
keywords: "PivotGlobalizationSettings, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## PivotGlobalizationSettings class

Represents the globalization settings for pivot tables.

```python
class PivotGlobalizationSettings
```

## Constructors

| Name | Description |
| --- | --- |
| [PivotGlobalizationSettings](#constructor)() | Initializes a new instance of the PivotGlobalizationSettings class. |

## Methods

| Name | Description |
| --- | --- |
| [getFormatOfDayGroup](#getformatofdaygroup)() | Gets the number format of pivot day group. Only used when grouping the pivot field by days. The default vaule is "d-MMM"; |
| [getNameOfDataField](#getnameofdatafield)(int, str) | Gets the display name of data pivot field. The default format is "Sum Of Field". |
| [getShortTextOf12Months](#getshorttextof12months)() | Gets all short formatted string of 12 months. |
| [getTextOf24Hours](#gettextof24hours)() | Gets all local formatted string of 24 hours. The default value is 12 AM, 1 AM, 2 AM, 3 AM, 4 AM, 5 AM, 6 AM, 7 AM, 8 AM, 9 AM, 10 AM, 11 AM, 12 PM, 1 PM, 2 PM, 3 PM, 4 PM, 5 PM, 6 PM, 7 PM, 8 PM, 9 PM, 10 PM, 11 PM. |
| [getTextOf4Quarters](#gettextof4quarters)() | Gets the local text of 4 Quarters. |
| [getTextOf4Quaters](#gettextof4quaters)() | :deprecated: Use PivotGlobalizationSettings.GetTextOf4Quarters() method instead. |
| [getTextOfAll](#gettextofall)() | Gets the text of "(All)" label in the PivotTable. |
| [getTextOfAllPeriods](#gettextofallperiods)() | Gets the localized text of "All Periods". |
| [getTextOfColumnLabels](#gettextofcolumnlabels)() | Gets the text of "Column Labels" label in the PivotTable. |
| [getTextOfDataFieldHeader](#gettextofdatafieldheader)() | Gets the the text of the value area field header in the PivotTable. |
| [getTextOfDays](#gettextofdays)() | Gets the local text of "Days". |
| [getTextOfEmptyData](#gettextofemptydata)() | Gets the text of "(blank)" label in the PivotTable. |
| [getTextOfGrandTotal](#gettextofgrandtotal)() | Gets the text of "Grand Total" label in the PivotTable. |
| [getTextOfHours](#gettextofhours)() | Gets the local text of "Hours". |
| [getTextOfMinutes](#gettextofminutes)() | Gets the local text of "Minutes". |
| [getTextOfMonths](#gettextofmonths)() | Gets the local text of "Months". |
| [getTextOfMultipleItems](#gettextofmultipleitems)() | Gets the text of "(Multiple Items)" label in the PivotTable. |
| [getTextOfOr](#gettextofor)() | Gets all local formatted string of "or". |
| [getTextOfProtectedName](#gettextofprotectedname)(str) | Gets the text for specified protected name. |
| [getTextOfProtection](#gettextofprotection)() | :deprecated: Use PivotGlobalizationSettings.GetTextOfProtectedName(string) method instead. |
| [getTextOfQuarters](#gettextofquarters)() | Get the local text of "Quarters". |
| [getTextOfRange](#gettextofrange)() | Gets the local text of "Range" |
| [getTextOfRowLabels](#gettextofrowlabels)() | Gets the text of "Row Labels" label in the PivotTable. |
| [getTextOfSeconds](#gettextofseconds)() | Gets the local text of "Seconds" |
| [getTextOfSubTotal](#gettextofsubtotal)(int) | Gets the text of PivotFieldSubtotalType type in the PivotTable. |
| [getTextOfTotal](#gettextoftotal)() | Gets the text of "Total" label in the PivotTable. You need to override this method when the PivotTable contains two or more PivotFields in the data area. |
| [getTextOfYears](#gettextofyears)() | Gets the local text of "Years". |

### PivotGlobalizationSettings() {#constructor}

Initializes a new instance of the PivotGlobalizationSettings class.

### getFormatOfDayGroup() {#getformatofdaygroup}

Gets the number format of pivot day group. Only used when grouping the pivot field by days. The default vaule is "d-MMM";

```python
def getFormatOfDayGroup(self) -> str
```

**Returns:** str

### getNameOfDataField(int, str) {#getnameofdatafield}

Gets the display name of data pivot field. The default format is "Sum Of Field".

```python
def getNameOfDataField(self, function : int, name : str) -> str
```

| Parameter | Type | Description |
| --- | --- | --- |
| function | int | ConsolidationFunction. The function is used to summarize values of pivot field. |
| name | str | The original name of the pivot field. |

**Returns:** str

### getShortTextOf12Months() {#getshorttextof12months}

Gets all short formatted string of 12 months.

```python
def getShortTextOf12Months(self) -> list[str]
```

**Returns:** list[str]

### getTextOf24Hours() {#gettextof24hours}

Gets all local formatted string of 24 hours. The default value is 12 AM, 1 AM, 2 AM, 3 AM, 4 AM, 5 AM, 6 AM, 7 AM, 8 AM, 9 AM, 10 AM, 11 AM, 12 PM, 1 PM, 2 PM, 3 PM, 4 PM, 5 PM, 6 PM, 7 PM, 8 PM, 9 PM, 10 PM, 11 PM.

```python
def getTextOf24Hours(self) -> list[str]
```

**Returns:** list[str]

### getTextOf4Quarters() {#gettextof4quarters}

Gets the local text of 4 Quarters.

```python
def getTextOf4Quarters(self) -> list[str]
```

**Returns:** list[str]

### getTextOf4Quaters() {#gettextof4quaters}

:deprecated: Use PivotGlobalizationSettings.GetTextOf4Quarters() method instead.

```python
def getTextOf4Quaters(self) -> list[str]
```

**Returns:** list[str]

### getTextOfAll() {#gettextofall}

Gets the text of "(All)" label in the PivotTable.

```python
def getTextOfAll(self) -> str
```

**Returns:** str

### getTextOfAllPeriods() {#gettextofallperiods}

Gets the localized text of "All Periods".

```python
def getTextOfAllPeriods(self) -> str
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

### getTextOfDays() {#gettextofdays}

Gets the local text of "Days".

```python
def getTextOfDays(self) -> str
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

### getTextOfHours() {#gettextofhours}

Gets the local text of "Hours".

```python
def getTextOfHours(self) -> str
```

**Returns:** str

### getTextOfMinutes() {#gettextofminutes}

Gets the local text of "Minutes".

```python
def getTextOfMinutes(self) -> str
```

**Returns:** str

### getTextOfMonths() {#gettextofmonths}

Gets the local text of "Months".

```python
def getTextOfMonths(self) -> str
```

**Returns:** str

### getTextOfMultipleItems() {#gettextofmultipleitems}

Gets the text of "(Multiple Items)" label in the PivotTable.

```python
def getTextOfMultipleItems(self) -> str
```

**Returns:** str

### getTextOfOr() {#gettextofor}

Gets all local formatted string of "or".

```python
def getTextOfOr(self) -> str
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

### getTextOfProtection() {#gettextofprotection}

:deprecated: Use PivotGlobalizationSettings.GetTextOfProtectedName(string) method instead.

```python
def getTextOfProtection(self) -> str
```

**Returns:** str

### getTextOfQuarters() {#gettextofquarters}

Get the local text of "Quarters".

```python
def getTextOfQuarters(self) -> str
```

**Returns:** str

### getTextOfRange() {#gettextofrange}

Gets the local text of "Range"

```python
def getTextOfRange(self) -> str
```

**Returns:** str

### getTextOfRowLabels() {#gettextofrowlabels}

Gets the text of "Row Labels" label in the PivotTable.

```python
def getTextOfRowLabels(self) -> str
```

**Returns:** str

### getTextOfSeconds() {#gettextofseconds}

Gets the local text of "Seconds"

```python
def getTextOfSeconds(self) -> str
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

### getTextOfYears() {#gettextofyears}

Gets the local text of "Years".

```python
def getTextOfYears(self) -> str
```

**Returns:** str

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

