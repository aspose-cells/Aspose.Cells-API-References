---
title: "Protection Class"
linktitle: "Protection"
articleTitle: "Protection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.Protection class. Represents the various types of protection options available for a worksheet."
type: docs
weight: 5740
url: "/python-java/asposecells.api/protection/"
keywords: "Protection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## Protection class

Represents the various types of protection options available for a worksheet.

```python
class Protection
```

## Methods

| Name | Description |
| --- | --- |
| [copy](#copy)(Protection) | Copy protection info. |
| [getAllowDeletingColumn](#getallowdeletingcolumn)() | Represents if the deletion of columns is allowed on a protected worksheet. |
| [getAllowDeletingRow](#getallowdeletingrow)() | Represents if the deletion of rows is allowed on a protected worksheet. |
| [getAllowEditingContent](#getalloweditingcontent)() | Represents if the user is allowed to edit contents of locked cells on a protected worksheet. |
| [getAllowEditingObject](#getalloweditingobject)() | Represents if the user is allowed to manipulate drawing objects on a protected worksheet. |
| [getAllowEditingScenario](#getalloweditingscenario)() | Represents if the user is allowed to edit scenarios on a protected worksheet. |
| [getAllowFiltering](#getallowfiltering)() | Represents if the user is allowed to make use of an AutoFilter that was created before the sheet was protected. |
| [getAllowFormattingCell](#getallowformattingcell)() | Represents if the formatting of cells is allowed on a protected worksheet. |
| [getAllowFormattingColumn](#getallowformattingcolumn)() | Represents if the formatting of columns is allowed on a protected worksheet |
| [getAllowFormattingRow](#getallowformattingrow)() | Represents if the formatting of rows is allowed on a protected worksheet |
| [getAllowInsertingColumn](#getallowinsertingcolumn)() | Represents if the insertion of columns is allowed on a protected worksheet |
| [getAllowInsertingHyperlink](#getallowinsertinghyperlink)() | Represents if the insertion of hyperlinks is allowed on a protected worksheet |
| [getAllowInsertingRow](#getallowinsertingrow)() | Represents if the insertion of rows is allowed on a protected worksheet |
| [getAllowSelectingLockedCell](#getallowselectinglockedcell)() | Represents if the user is allowed to select locked cells on a protected worksheet. |
| [getAllowSelectingUnlockedCell](#getallowselectingunlockedcell)() | Represents if the user is allowed to select unlocked cells on a protected worksheet. |
| [getAllowSorting](#getallowsorting)() | Represents if the sorting option is allowed on a protected worksheet. |
| [getAllowUsingPivotTable](#getallowusingpivottable)() | Represents if the user is allowed to manipulate pivot tables on a protected worksheet. |
| [getPassword](#getpassword)() | Represents the password to protect the worksheet. |
| [getPasswordHash](#getpasswordhash)() | Gets the hash of current password. |
| [isProtectedWithPassword](#isprotectedwithpassword)() | Indicates whether the worksheets is protected with password. |
| [setAllowDeletingColumn](#setallowdeletingcolumn)(bool) | Represents if the deletion of columns is allowed on a protected worksheet. |
| [setAllowDeletingRow](#setallowdeletingrow)(bool) | Represents if the deletion of rows is allowed on a protected worksheet. |
| [setAllowEditingContent](#setalloweditingcontent)(bool) | Represents if the user is allowed to edit contents of locked cells on a protected worksheet. |
| [setAllowEditingObject](#setalloweditingobject)(bool) | Represents if the user is allowed to manipulate drawing objects on a protected worksheet. |
| [setAllowEditingScenario](#setalloweditingscenario)(bool) | Represents if the user is allowed to edit scenarios on a protected worksheet. |
| [setAllowFiltering](#setallowfiltering)(bool) | Represents if the user is allowed to make use of an AutoFilter that was created before the sheet was protected. |
| [setAllowFormattingCell](#setallowformattingcell)(bool) | Represents if the formatting of cells is allowed on a protected worksheet. |
| [setAllowFormattingColumn](#setallowformattingcolumn)(bool) | Represents if the formatting of columns is allowed on a protected worksheet |
| [setAllowFormattingRow](#setallowformattingrow)(bool) | Represents if the formatting of rows is allowed on a protected worksheet |
| [setAllowInsertingColumn](#setallowinsertingcolumn)(bool) | Represents if the insertion of columns is allowed on a protected worksheet |
| [setAllowInsertingHyperlink](#setallowinsertinghyperlink)(bool) | Represents if the insertion of hyperlinks is allowed on a protected worksheet |
| [setAllowInsertingRow](#setallowinsertingrow)(bool) | Represents if the insertion of rows is allowed on a protected worksheet |
| [setAllowSelectingLockedCell](#setallowselectinglockedcell)(bool) | Represents if the user is allowed to select locked cells on a protected worksheet. |
| [setAllowSelectingUnlockedCell](#setallowselectingunlockedcell)(bool) | Represents if the user is allowed to select unlocked cells on a protected worksheet. |
| [setAllowSorting](#setallowsorting)(bool) | Represents if the sorting option is allowed on a protected worksheet. |
| [setAllowUsingPivotTable](#setallowusingpivottable)(bool) | Represents if the user is allowed to manipulate pivot tables on a protected worksheet. |
| [setPassword](#setpassword)(str) | Represents the password to protect the worksheet. |
| [verifyPassword](#verifypassword)(str) | Verifies password. |

### copy(Protection) {#copy}

Copy protection info.

```python
def copy(self, source : Protection) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| source | Protection |  |

**Returns:** None

### getAllowDeletingColumn() {#getallowdeletingcolumn}

Represents if the deletion of columns is allowed on a protected worksheet.

```python
def getAllowDeletingColumn(self) -> bool
```

**Returns:** bool

### getAllowDeletingRow() {#getallowdeletingrow}

Represents if the deletion of rows is allowed on a protected worksheet.

```python
def getAllowDeletingRow(self) -> bool
```

**Returns:** bool

### getAllowEditingContent() {#getalloweditingcontent}

Represents if the user is allowed to edit contents of locked cells on a protected worksheet.

```python
def getAllowEditingContent(self) -> bool
```

**Returns:** bool

### getAllowEditingObject() {#getalloweditingobject}

Represents if the user is allowed to manipulate drawing objects on a protected worksheet.

```python
def getAllowEditingObject(self) -> bool
```

**Returns:** bool

### getAllowEditingScenario() {#getalloweditingscenario}

Represents if the user is allowed to edit scenarios on a protected worksheet.

```python
def getAllowEditingScenario(self) -> bool
```

**Returns:** bool

### getAllowFiltering() {#getallowfiltering}

Represents if the user is allowed to make use of an AutoFilter that was created before the sheet was protected.

```python
def getAllowFiltering(self) -> bool
```

**Returns:** bool

### getAllowFormattingCell() {#getallowformattingcell}

Represents if the formatting of cells is allowed on a protected worksheet.

```python
def getAllowFormattingCell(self) -> bool
```

**Returns:** bool

### getAllowFormattingColumn() {#getallowformattingcolumn}

Represents if the formatting of columns is allowed on a protected worksheet

```python
def getAllowFormattingColumn(self) -> bool
```

**Returns:** bool

### getAllowFormattingRow() {#getallowformattingrow}

Represents if the formatting of rows is allowed on a protected worksheet

```python
def getAllowFormattingRow(self) -> bool
```

**Returns:** bool

### getAllowInsertingColumn() {#getallowinsertingcolumn}

Represents if the insertion of columns is allowed on a protected worksheet

```python
def getAllowInsertingColumn(self) -> bool
```

**Returns:** bool

### getAllowInsertingHyperlink() {#getallowinsertinghyperlink}

Represents if the insertion of hyperlinks is allowed on a protected worksheet

```python
def getAllowInsertingHyperlink(self) -> bool
```

**Returns:** bool

### getAllowInsertingRow() {#getallowinsertingrow}

Represents if the insertion of rows is allowed on a protected worksheet

```python
def getAllowInsertingRow(self) -> bool
```

**Returns:** bool

### getAllowSelectingLockedCell() {#getallowselectinglockedcell}

Represents if the user is allowed to select locked cells on a protected worksheet.

```python
def getAllowSelectingLockedCell(self) -> bool
```

**Returns:** bool

### getAllowSelectingUnlockedCell() {#getallowselectingunlockedcell}

Represents if the user is allowed to select unlocked cells on a protected worksheet.

```python
def getAllowSelectingUnlockedCell(self) -> bool
```

**Returns:** bool

### getAllowSorting() {#getallowsorting}

Represents if the sorting option is allowed on a protected worksheet.

```python
def getAllowSorting(self) -> bool
```

**Returns:** bool

### getAllowUsingPivotTable() {#getallowusingpivottable}

Represents if the user is allowed to manipulate pivot tables on a protected worksheet.

```python
def getAllowUsingPivotTable(self) -> bool
```

**Returns:** bool

### getPassword() {#getpassword}

Represents the password to protect the worksheet.

```python
def getPassword(self) -> str
```

**Returns:** str

### getPasswordHash() {#getpasswordhash}

Gets the hash of current password.

```python
def getPasswordHash(self) -> int
```

**Returns:** int

### isProtectedWithPassword() {#isprotectedwithpassword}

Indicates whether the worksheets is protected with password.

```python
def isProtectedWithPassword(self) -> bool
```

**Returns:** bool

### setAllowDeletingColumn(bool) {#setallowdeletingcolumn}

Represents if the deletion of columns is allowed on a protected worksheet.

```python
def setAllowDeletingColumn(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setAllowDeletingRow(bool) {#setallowdeletingrow}

Represents if the deletion of rows is allowed on a protected worksheet.

```python
def setAllowDeletingRow(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setAllowEditingContent(bool) {#setalloweditingcontent}

Represents if the user is allowed to edit contents of locked cells on a protected worksheet.

```python
def setAllowEditingContent(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setAllowEditingObject(bool) {#setalloweditingobject}

Represents if the user is allowed to manipulate drawing objects on a protected worksheet.

```python
def setAllowEditingObject(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setAllowEditingScenario(bool) {#setalloweditingscenario}

Represents if the user is allowed to edit scenarios on a protected worksheet.

```python
def setAllowEditingScenario(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setAllowFiltering(bool) {#setallowfiltering}

Represents if the user is allowed to make use of an AutoFilter that was created before the sheet was protected.

```python
def setAllowFiltering(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setAllowFormattingCell(bool) {#setallowformattingcell}

Represents if the formatting of cells is allowed on a protected worksheet.

```python
def setAllowFormattingCell(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setAllowFormattingColumn(bool) {#setallowformattingcolumn}

Represents if the formatting of columns is allowed on a protected worksheet

```python
def setAllowFormattingColumn(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setAllowFormattingRow(bool) {#setallowformattingrow}

Represents if the formatting of rows is allowed on a protected worksheet

```python
def setAllowFormattingRow(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setAllowInsertingColumn(bool) {#setallowinsertingcolumn}

Represents if the insertion of columns is allowed on a protected worksheet

```python
def setAllowInsertingColumn(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setAllowInsertingHyperlink(bool) {#setallowinsertinghyperlink}

Represents if the insertion of hyperlinks is allowed on a protected worksheet

```python
def setAllowInsertingHyperlink(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setAllowInsertingRow(bool) {#setallowinsertingrow}

Represents if the insertion of rows is allowed on a protected worksheet

```python
def setAllowInsertingRow(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setAllowSelectingLockedCell(bool) {#setallowselectinglockedcell}

Represents if the user is allowed to select locked cells on a protected worksheet.

```python
def setAllowSelectingLockedCell(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setAllowSelectingUnlockedCell(bool) {#setallowselectingunlockedcell}

Represents if the user is allowed to select unlocked cells on a protected worksheet.

```python
def setAllowSelectingUnlockedCell(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setAllowSorting(bool) {#setallowsorting}

Represents if the sorting option is allowed on a protected worksheet.

```python
def setAllowSorting(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setAllowUsingPivotTable(bool) {#setallowusingpivottable}

Represents if the user is allowed to manipulate pivot tables on a protected worksheet.

```python
def setAllowUsingPivotTable(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setPassword(str) {#setpassword}

Represents the password to protect the worksheet.

```python
def setPassword(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### verifyPassword(str) {#verifypassword}

Verifies password.

```python
def verifyPassword(self, password : str) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| password | str | The password. |

**Returns:** bool

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

