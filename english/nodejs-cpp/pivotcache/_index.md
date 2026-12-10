---
title: PivotCache
second_title: Aspose.Cells for Node.js via C++ API Reference
description: Represents the memory cache for some PivotTable reports.
type: docs
url: /nodejs-cpp/pivotcache/
---

## PivotCache class

Represents the memory cache for some PivotTable reports.

```javascript
class PivotCache;
```

### Remarks
All data will be gathered into this cache,and the pivot table only get data from this cache,not directly access data source. If data source of some [PivotTable](../pivottable/)s are same, they will use a pivot cache.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| [autoRefresh](#autoRefresh--)| boolean | Gets or sets a value indicating whether the PivotTable refreshes automatically. |
| [dataSourceClean](#dataSourceClean--)| boolean | Gets or sets a value indicating whether to clear all existing records from the pivot cache before refresh. |
| [missingItemsLimit](#missingItemsLimit--)| number | Gets and sets the number of unused items to allow before discarding unused items. This value MUST be greater than -2 and less than 1048577. [PivotCacheMissingItemsLimitConst](../pivotcachemissingitemslimitconst/); |

## Methods

| Method | Description |
| --- | --- |
| [getAutoRefresh()](#getAutoRefresh--)| <b>@deprecated.</b> Please use the 'autoRefresh' property instead. Gets or sets a value indicating whether the PivotTable refreshes automatically. |
| [setAutoRefresh(boolean)](#setAutoRefresh-boolean-)| <b>@deprecated.</b> Please use the 'autoRefresh' property instead. Gets or sets a value indicating whether the PivotTable refreshes automatically. |
| [getDataSourceClean()](#getDataSourceClean--)| <b>@deprecated.</b> Please use the 'dataSourceClean' property instead. Gets or sets a value indicating whether to clear all existing records from the pivot cache before refresh. |
| [setDataSourceClean(boolean)](#setDataSourceClean-boolean-)| <b>@deprecated.</b> Please use the 'dataSourceClean' property instead. Gets or sets a value indicating whether to clear all existing records from the pivot cache before refresh. |
| [getMissingItemsLimit()](#getMissingItemsLimit--)| <b>@deprecated.</b> Please use the 'missingItemsLimit' property instead. Gets and sets the number of unused items to allow before discarding unused items. This value MUST be greater than -2 and less than 1048577. [PivotCacheMissingItemsLimitConst](../pivotcachemissingitemslimitconst/); |
| [setMissingItemsLimit(number)](#setMissingItemsLimit-number-)| <b>@deprecated.</b> Please use the 'missingItemsLimit' property instead. Gets and sets the number of unused items to allow before discarding unused items. This value MUST be greater than -2 and less than 1048577. [PivotCacheMissingItemsLimitConst](../pivotcachemissingitemslimitconst/); |
| [refresh(PivotTableRefreshOption)](#refresh-pivottablerefreshoption-)| Refreshes data from the data source and calculates data for the view of all pivottables which data source is this pivot cache. |
| [refresh()](#refresh--)| Refreshes data from the data source and calculates data for the view of all pivottables which data source is this pivot cache. |
| [getPivotTables()](#getPivotTables--)| Gets all pivot tables with this pivot cache. |
| [isNull()](#isNull--)| Checks whether the implementation object is null. |
| [getSourceType()](#getSourceType--)| Gets the [PivotTableSourceType](../pivottablesourcetype/). |
| [dispose()](#dispose--)| Release all resource. |


### autoRefresh {#autoRefresh--}

Gets or sets a value indicating whether the PivotTable refreshes automatically.

```javascript
autoRefresh : boolean;
```


**Remarks**

This property takes effect in Microsoft 365.

### dataSourceClean {#dataSourceClean--}

Gets or sets a value indicating whether to clear all existing records from the pivot cache before refresh.

```javascript
dataSourceClean : boolean;
```


**Remarks**

This property takes effect in Microsoft 365.

### missingItemsLimit {#missingItemsLimit--}

Gets and sets the number of unused items to allow before discarding unused items. This value MUST be greater than -2 and less than 1048577. [PivotCacheMissingItemsLimitConst](../pivotcachemissingitemslimitconst/);

```javascript
missingItemsLimit : number;
```


### getAutoRefresh() {#getAutoRefresh--}

<b>@deprecated.</b> Please use the 'autoRefresh' property instead. Gets or sets a value indicating whether the PivotTable refreshes automatically.

```javascript
getAutoRefresh() : boolean;
```


**Remarks**

This property takes effect in Microsoft 365.

### setAutoRefresh(boolean) {#setAutoRefresh-boolean-}

<b>@deprecated.</b> Please use the 'autoRefresh' property instead. Gets or sets a value indicating whether the PivotTable refreshes automatically.

```javascript
setAutoRefresh(value: boolean) : void;
```

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | The value to set. |

**Remarks**

This property takes effect in Microsoft 365.

### getDataSourceClean() {#getDataSourceClean--}

<b>@deprecated.</b> Please use the 'dataSourceClean' property instead. Gets or sets a value indicating whether to clear all existing records from the pivot cache before refresh.

```javascript
getDataSourceClean() : boolean;
```


**Remarks**

This property takes effect in Microsoft 365.

### setDataSourceClean(boolean) {#setDataSourceClean-boolean-}

<b>@deprecated.</b> Please use the 'dataSourceClean' property instead. Gets or sets a value indicating whether to clear all existing records from the pivot cache before refresh.

```javascript
setDataSourceClean(value: boolean) : void;
```

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | The value to set. |

**Remarks**

This property takes effect in Microsoft 365.

### getMissingItemsLimit() {#getMissingItemsLimit--}

<b>@deprecated.</b> Please use the 'missingItemsLimit' property instead. Gets and sets the number of unused items to allow before discarding unused items. This value MUST be greater than -2 and less than 1048577. [PivotCacheMissingItemsLimitConst](../pivotcachemissingitemslimitconst/);

```javascript
getMissingItemsLimit() : number;
```


### setMissingItemsLimit(number) {#setMissingItemsLimit-number-}

<b>@deprecated.</b> Please use the 'missingItemsLimit' property instead. Gets and sets the number of unused items to allow before discarding unused items. This value MUST be greater than -2 and less than 1048577. [PivotCacheMissingItemsLimitConst](../pivotcachemissingitemslimitconst/);

```javascript
setMissingItemsLimit(value: number) : void;
```

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | number | The value to set. |

### refresh(PivotTableRefreshOption) {#refresh-pivottablerefreshoption-}

Refreshes data from the data source and calculates data for the view of all pivottables which data source is this pivot cache.

```javascript
refresh(option: PivotTableRefreshOption) : PivotRefreshState;
```

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| option | [PivotTableRefreshOption](../pivottablerefreshoption/) | The options for refreshing data source of pivot table. |

**Returns**

[PivotRefreshState](../pivotrefreshstate/)

**Remarks**

It's better that you can simply call [Workbook.RefreshAll()](../workbook.refreshall()/) to refresh all pivot tables and charts in the file.

### refresh() {#refresh--}

Refreshes data from the data source and calculates data for the view of all pivottables which data source is this pivot cache.

```javascript
refresh() : PivotRefreshState;
```


**Returns**

[PivotRefreshState](../pivotrefreshstate/)

**Remarks**

If both table1 and table2 use this cache, the two table will calculated. It's better that you can simply call [Workbook.RefreshAll()](../workbook.refreshall()/) to refresh all pivot tables and charts in the file.

### getPivotTables() {#getPivotTables--}

Gets all pivot tables with this pivot cache.

```javascript
getPivotTables() : PivotTable[];
```


**Returns**

[PivotTable](../pivottable/)[]

### isNull() {#isNull--}

Checks whether the implementation object is null.

```javascript
isNull() : boolean;
```


### getSourceType() {#getSourceType--}

Gets the [PivotTableSourceType](../pivottablesourcetype/).

```javascript
getSourceType() : PivotTableSourceType;
```


**Returns**

[PivotTableSourceType](../pivottablesourcetype/)

### dispose() {#dispose--}

Release all resource.

```javascript
dispose() : void;
```



