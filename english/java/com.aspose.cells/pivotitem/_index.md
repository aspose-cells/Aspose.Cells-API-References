---
title: PivotItem
second_title: Aspose.Cells for Java API Reference
description: Represents a item in a PivotField report.
type: docs
url: /java/com.aspose.cells/pivotitem/
---

**Inheritance:**
java.lang.Object
```
public class PivotItem
```

Represents a item in a PivotField report.

**Example**

```
         Workbook book = new Workbook();
         Worksheet sheet = book.getWorksheets().get(0);
         Cells cells = sheet.getCells();
         cells.get(0, 0).setValue("fruit");
         cells.get(1, 0).setValue("grape");
         cells.get(2, 0).setValue("blueberry");
         cells.get(3, 0).setValue("kiwi");
         cells.get(4, 0).setValue("cherry");
         cells.get(5, 0).setValue("grape");
         cells.get(6, 0).setValue("blueberry");
         cells.get(7, 0).setValue("kiwi");
         cells.get(8, 0).setValue("cherry");
 
         cells.get(0, 1).setValue("year");
         cells.get(1, 1).setValue(2020);
         cells.get(2, 1).setValue(2020);
         cells.get(3, 1).setValue(2020);
         cells.get(4, 1).setValue(2020);
         cells.get(5, 1).setValue(2021);
         cells.get(6, 1).setValue(2021);
         cells.get(7, 1).setValue(2021);
         cells.get(8, 1).setValue(2021);
 
         cells.get(0, 2).setValue("amount");
         cells.get(1, 2).setValue(50);
         cells.get(2, 2).setValue(60);
         cells.get(3, 2).setValue(70);
         cells.get(4, 2).setValue(80);
         cells.get(5, 2).setValue(90);
         cells.get(6, 2).setValue(100);
         cells.get(7, 2).setValue(110);
         cells.get(8, 2).setValue(120);
 
         PivotTableCollection pivots = sheet.getPivotTables();
 
         PivotTable pivot = pivots.add("=Sheet1!A1:C9", "A12");
 
         pivot.addFieldToArea(PivotFieldType.ROW, "fruit");
         pivot.addFieldToArea(PivotFieldType.COLUMN, "year");
         pivot.addFieldToArea(PivotFieldType.DATA, "amount");
 
         pivot.setPivotTableStyleType(PivotTableStyleType.PIVOT_TABLE_STYLE_MEDIUM_10);
 
          //Change PivotField's attributes
         PivotField rowField = pivot.getRowFields().get(0);
         rowField.setDisplayName("custom display name");
 
         //Hide the first item
         PivotItem item = rowField.getPivotItems().get(0);          
         item.setHidden(true);
 
          pivot.calculateData();
 
         book.save("out.xlsx");
```
## Fields

| Field | Description |
| --- | --- |
| [ALL_PAGE_ITEMS_INDEX](#ALL-PAGE-ITEMS-INDEX) | Select-all sentinel index of page items (0x7FFD, not a valid index) for xls file. |
| [PAGE_FILTER_ALL_ITEMS](#PAGE-FILTER-ALL-ITEMS) | Special marker for the page filter. |
## Methods

| Method | Description |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getDateTimeValue()](#getDateTimeValue--) | Gets the date time value of the pivot item If the value is null ,it will return DateTime.MinValue |
| [getDoubleValue()](#getDoubleValue--) | Gets the double value of the pivot item If the value is null or not number ,it will return 0 |
| [getFormula()](#getFormula--) | Gets the formula of this calculated item. |
| [getIndex()](#getIndex--) | Gets the index of the pivot item in cache field. |
| [getName()](#getName--) | Gets the name of the pivot item. |
| [getPosition()](#getPosition--) | Specifying the index of this item in all the PivotItems of the field. |
| [getPositionInSameParentNode()](#getPositionInSameParentNode--) | Specifying the position index in the PivotItems under the same parent node. |
| [getStringValue()](#getStringValue--) | Gets the string value of the pivot item If the value is null, it will return "" |
| [getValue()](#getValue--) | Gets the value of the pivot item |
| [hashCode()](#hashCode--) |  |
| [hide(boolean value)](#hide-boolean-) | Sets whether the pivot item is hidden. |
| [isCalculatedItem()](#isCalculatedItem--) | Indicates whether this pivot item is a calculated formula item. |
| [isDetailHidden()](#isDetailHidden--) | Gets whether the detail of this pivot item is hidden. |
| [isFormula()](#isFormula--) | Indicates whether this pivot item is a calculated formula item. |
| [isHidden()](#isHidden--) | Gets whether the pivot item is hidden. |
| [isHideDetail()](#isHideDetail--) | Gets whether the pivot item hides detail. |
| [isMissing()](#isMissing--) | Indicates whether the item was removed from the data source. |
| [move(int offset)](#move-int-) | Moves the item up or down in the pivot field |
| [move(int offset, boolean isSameParent)](#move-int-boolean-) | Moves the item up or down |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setDetailHidden(boolean value)](#setDetailHidden-boolean-) | Sets whether the detail of this pivot item is hidden. |
| [setFormula(boolean value)](#setFormula-boolean-) | Indicates whether this pivot item is a calculated formula item. |
| [setHidden(boolean value)](#setHidden-boolean-) | Sets whether the pivot item is hidden. |
| [setHideDetail(boolean value)](#setHideDetail-boolean-) | Sets whether the pivot item hides detail. |
| [setIndex(int value)](#setIndex-int-) | Gets the index of the pivot item in cache field. |
| [setName(String value)](#setName-java.lang.String-) | Gets the name of the pivot item. |
| [setPosition(int value)](#setPosition-int-) | Specifying the index of this item in all the PivotItems of the field. |
| [setPositionInSameParentNode(int value)](#setPositionInSameParentNode-int-) | Specifying the position index in the PivotItems under the same parent node. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### ALL_PAGE_ITEMS_INDEX {#ALL-PAGE-ITEMS-INDEX}
```
public static final int ALL_PAGE_ITEMS_INDEX
```


Select-all sentinel index of page items (0x7FFD, not a valid index) for xls file.

**Remarks**

NOTE: This property is now obsolete. Instead, please use PivotItem.PageFilterAllItems constant instead. This method will be removed 12 months later since November 2026. Aspose apologizes for any inconvenience you may have experienced.

### PAGE_FILTER_ALL_ITEMS {#PAGE-FILTER-ALL-ITEMS}
```
public static final int PAGE_FILTER_ALL_ITEMS
```


Special marker for the page filter. If multi-item selection is enabled, this marker means multiple entries are selected. If multi-item selection is disabled, this marker means all entries are selected.

**Remarks**

Multi-item selection works since Excel 2007.

### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getDateTimeValue() {#getDateTimeValue--}
```
public DateTime getDateTimeValue()
```


Gets the date time value of the pivot item If the value is null ,it will return DateTime.MinValue

**Returns:**
[DateTime](../../com.aspose.cells/datetime)
### getDoubleValue() {#getDoubleValue--}
```
public double getDoubleValue()
```


Gets the double value of the pivot item If the value is null or not number ,it will return 0

**Returns:**
double
### getFormula() {#getFormula--}
```
public String getFormula()
```


Gets the formula of this calculated item. Only works when this item is a calculated item.

**Returns:**
java.lang.String - 
### getIndex() {#getIndex--}
```
public int getIndex()
```


Gets the index of the pivot item in cache field.

**Remarks**

NOTE: This property is now obsolete. Instead, please use PivotItem.Position property . This method will be removed 6 months later since August 2026. Aspose apologizes for any inconvenience you may have experienced.

**Returns:**
int
### getName() {#getName--}
```
public String getName()
```


Gets the name of the pivot item.

**Returns:**
java.lang.String
### getPosition() {#getPosition--}
```
public int getPosition()
```


Specifying the index of this item in all the PivotItems of the field.

**Returns:**
int
### getPositionInSameParentNode() {#getPositionInSameParentNode--}
```
public int getPositionInSameParentNode()
```


Specifying the position index in the PivotItems under the same parent node.

**Remarks**

NOTE: This method is now obsolete. Instead, please use PivotTable.MoveItem(PivotFieldType, string[],bool,int) method instead. This method will be removed 12 months later since November 2026. Aspose apologizes for any inconvenience you may have experienced.

**Returns:**
int
### getStringValue() {#getStringValue--}
```
public String getStringValue()
```


Gets the string value of the pivot item If the value is null, it will return ""

**Returns:**
java.lang.String
### getValue() {#getValue--}
```
public Object getValue()
```


Gets the value of the pivot item

**Returns:**
java.lang.Object
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### hide(boolean value) {#hide-boolean-}
```
public void hide(boolean value)
```


Sets whether the pivot item is hidden.

**Remarks**

NOTE: This member is now obsolete. Instead, please use Aspose.Cells.Pivot.PivotItem.IsHidden property. This property will be removed 12 months later since JANUARY 2012. Aspose apologizes for any inconvenience you may have experienced.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean |  |

### isCalculatedItem() {#isCalculatedItem--}
```
public boolean isCalculatedItem()
```


Indicates whether this pivot item is a calculated formula item.

**Returns:**
boolean
### isDetailHidden() {#isDetailHidden--}
```
public boolean isDetailHidden()
```


Gets whether the detail of this pivot item is hidden.

**Returns:**
boolean
### isFormula() {#isFormula--}
```
public boolean isFormula()
```


Indicates whether this pivot item is a calculated formula item.

**Remarks**

NOTE: This property is now obsolete. Instead, please use PivotItem.IsCalculatedItem property instead. This property will be removed 12 months later since November 2024. Aspose apologizes for any inconvenience you may have experienced.

**Returns:**
boolean
### isHidden() {#isHidden--}
```
public boolean isHidden()
```


Gets whether the pivot item is hidden.

**Returns:**
boolean
### isHideDetail() {#isHideDetail--}
```
public boolean isHideDetail()
```


Gets whether the pivot item hides detail.

**Remarks**

NOTE: This property is now obsolete. Instead, please use PivotItem.IsDetailHidden property instead. This property will be removed 12 months later since November 2024. Aspose apologizes for any inconvenience you may have experienced.

**Returns:**
boolean
### isMissing() {#isMissing--}
```
public boolean isMissing()
```


Indicates whether the item was removed from the data source.

**Remarks**

True means this value has been removed from the data source.

**Returns:**
boolean
### move(int offset) {#move-int-}
```
public void move(int offset)
```


Moves the item up or down in the pivot field

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| offset | int | The number of moving up or down. Move the item up if this is less than zero; Move the item down if this is greater than zero. |

### move(int offset, boolean isSameParent) {#move-int-boolean-}
```
public void move(int offset, boolean isSameParent)
```


Moves the item up or down

**Remarks**

NOTE: This method is now obsolete. Instead, please use PivotTable.MoveItem(PivotFieldType, string[],bool,int) or PivotItem.Move(int) method instead. This method will be removed 12 months later since November 2026. Aspose apologizes for any inconvenience you may have experienced.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| offset | int | The number of moving up or down. Move the item up if this is less than zero; Move the item down if this is greater than zero. |
| isSameParent | boolean | Specifying whether moving operation is in the same parent node or not |

### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### setDetailHidden(boolean value) {#setDetailHidden-boolean-}
```
public void setDetailHidden(boolean value)
```


Sets whether the detail of this pivot item is hidden.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean |  |

### setFormula(boolean value) {#setFormula-boolean-}
```
public void setFormula(boolean value)
```


Indicates whether this pivot item is a calculated formula item.

**Remarks**

NOTE: This property is now obsolete. Instead, please use PivotItem.IsCalculatedItem property instead. This property will be removed 12 months later since November 2024. Aspose apologizes for any inconvenience you may have experienced.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean |  |

### setHidden(boolean value) {#setHidden-boolean-}
```
public void setHidden(boolean value)
```


Sets whether the pivot item is hidden.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean |  |

### setHideDetail(boolean value) {#setHideDetail-boolean-}
```
public void setHideDetail(boolean value)
```


Sets whether the pivot item hides detail.

**Remarks**

NOTE: This property is now obsolete. Instead, please use PivotItem.IsDetailHidden property instead. This property will be removed 12 months later since November 2024. Aspose apologizes for any inconvenience you may have experienced.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean |  |

### setIndex(int value) {#setIndex-int-}
```
public void setIndex(int value)
```


Gets the index of the pivot item in cache field.

**Remarks**

NOTE: This property is now obsolete. Instead, please use PivotItem.Position property . This method will be removed 6 months later since August 2026. Aspose apologizes for any inconvenience you may have experienced.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### setName(String value) {#setName-java.lang.String-}
```
public void setName(String value)
```


Gets the name of the pivot item.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String |  |

### setPosition(int value) {#setPosition-int-}
```
public void setPosition(int value)
```


Specifying the index of this item in all the PivotItems of the field.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### setPositionInSameParentNode(int value) {#setPositionInSameParentNode-int-}
```
public void setPositionInSameParentNode(int value)
```


Specifying the position index in the PivotItems under the same parent node.

**Remarks**

NOTE: This method is now obsolete. Instead, please use PivotTable.MoveItem(PivotFieldType, string[],bool,int) method instead. This method will be removed 12 months later since November 2026. Aspose apologizes for any inconvenience you may have experienced.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### wait() {#wait--}
```
public final void wait()
```




### wait(long arg0) {#wait-long-}
```
public final native void wait(long arg0)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

