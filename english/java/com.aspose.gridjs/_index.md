---
title: com.aspose.gridjs
second_title: Aspose.Cells for Java API Reference
description: Provides simple apis to view or edit spreadsheet file through json operation.
type: docs
url: /java/com.aspose.gridjs/
---


Provides simple apis to view or edit spreadsheet file through json operation.


## Classes

| Class | Description |
| --- | --- |
| [CoWorkOperationType](../com.aspose.gridjs/coworkoperationtype) | Represents the action operation type in collabration mode.only available in java version now, will be available in .net/python version in future. |
| [CoWorkUserPermission](../com.aspose.gridjs/coworkuserpermission) | represent the user permission in collaboration mode.only available in java version now, will be available in .net/python version in future. |
| [Config](../com.aspose.gridjs/config) | Represents all the static settings for GridJs |
| [DefaultGridJsJsonCache](../com.aspose.gridjs/defaultgridjsjsoncache) | Default JSON cache implementation with two levels: an in-memory L1 cache with LRU eviction and TTL, and an optional on-disk L2 cache with gzip storage, TTL, and a size budget. |
| [GridAbstractCalculationEngine](../com.aspose.gridjs/gridabstractcalculationengine) | Represents user's custom calculation engine to extend the default calculation engine of Aspose.Cells. |
| [GridCacheForStream](../com.aspose.gridjs/gridcacheforstream) | This class contains the cache operations for GridJs. |
| [GridCalculationData](../com.aspose.gridjs/gridcalculationdata) | Represents the required data when calculating one function, such as function name, parameters, ...etc. |
| [GridCellException](../com.aspose.gridjs/gridcellexception) | The exception that is thrown when GridJs specified error occurs. |
| [GridExceptionType](../com.aspose.gridjs/gridexceptiontype) | Represents custom exception code for GridJs. |
| [GridInterruptMonitor](../com.aspose.gridjs/gridinterruptmonitor) | Represents all operator about the calculation interrupt. |
| [GridJsLogLevel](../com.aspose.gridjs/gridjsloglevel) | Specifies the log level for GridJs logging. |
| [GridJsLogRolling](../com.aspose.gridjs/gridjslogrolling) | Specifies the log file rolling strategy. |
| [GridJsLogger](../com.aspose.gridjs/gridjslogger) | Provides a lightweight logging system for GridJs server. |
| [GridJsOptions](../com.aspose.gridjs/gridjsoptions) | Represents all the load options for GridJs |
| [GridJsPermissionException](../com.aspose.gridjs/gridjspermissionexception) | represents permission exception in collaboration mode.only available in java version now, will be available in .net/python version in future. |
| [GridJsService](../com.aspose.gridjs/gridjsservice) | Provides the basic operation apis used in controller actions. |
| [GridJsWorkbook](../com.aspose.gridjs/gridjsworkbook) | Represents the main entry class for GridJs |
| [GridLoadFormat](../com.aspose.gridjs/gridloadformat) | Represents the load file format. |
| [GridReferredArea](../com.aspose.gridjs/gridreferredarea) | Represents a referred area by the formula. |
| [GridUpdateMonitor](../com.aspose.gridjs/gridupdatemonitor) | Monitor for user to track the change of update operation. |
| [GridWorkbookSettings](../com.aspose.gridjs/gridworkbooksettings) | Represents the settings of the workbook. |
| [JsonCacheOptions](../com.aspose.gridjs/jsoncacheoptions) | Configuration options for JSON caching in GridJs. |
| [OprMessageService](../com.aspose.gridjs/oprmessageservice) | This class provide all the operations for messages sync in Collaborative mode . |
| [SsrmBlockResult](../com.aspose.gridjs/ssrmblockresult) | One SSRM row block returned by [IGridJsService.\#ssrmBlockAsync(String,String,String,int)](../com.aspose.gridjs/igridjsservice\#ssrmBlockAsync-String-String-String-int-), carrying the gzip-compressed block payload together with the generation and version information the client needs to validate and place the block. |
| [SsrmEngine](../com.aspose.gridjs/ssrmengine) | The server-side row model (SSRM) engine. |
| [SsrmOptions](../com.aspose.gridjs/ssrmoptions) | Configures server-side row model behavior. |
| [SsrmQueueFullException](../com.aspose.gridjs/ssrmqueuefullexception) | Indicates that a builder demand queue has reached @CREF24\_. |
| [SsrmReadOnlyException](../com.aspose.gridjs/ssrmreadonlyexception) | Deterministic conflict returned by legacy workbook mutation APIs for SSRM-owned workbooks. |
| [SsrmSearchMatch](../com.aspose.gridjs/ssrmsearchmatch) | One search hit: the sheet, the absolute cell coordinate, the matched display text and the hit kind. |
| [SsrmSearchResult](../com.aspose.gridjs/ssrmsearchresult) | Result of a server-side SSRM search over the current generation. |
| [SsrmSearchSheet](../com.aspose.gridjs/ssrmsearchsheet) | A sheet participating in the search, with its display name and the generation that was scanned. |

## Interfaces

| Interface | Description |
| --- | --- |
| [CoWorkUserProvider](../com.aspose.gridjs/coworkuserprovider) | Represents the user provider inerface in collabration mode.only available in java version now, will be available in .net/python version in future. |
| [IGridJsChatModel](../com.aspose.gridjs/igridjschatmodel) | Performs one model call. |
| [IGridJsJsonCache](../com.aspose.gridjs/igridjsjsoncache) | JSON cache interface - customers implement specific storage and invalidation strategies |
| [IGridJsService](../com.aspose.gridjs/igridjsservice) | Reprensents the basic operation apis interface used in controller actions. |
| [ISsrmWorkbookAuthorizer](../com.aspose.gridjs/issrmworkbookauthorizer) | Defines host policy for workbook-level SSRM access. |
| [ITextTranslator](../com.aspose.gridjs/itexttranslator) | Defines a contract for text translation services used by GridJs. |
