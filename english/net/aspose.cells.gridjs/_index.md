---
title: Aspose.Cells.GridJs
second_title: Aspose.Cells for .NET API Reference
description: The Aspose.Cells.GridJs namespace encapsulates all classes of GridJs providing simple APIs for viewing or editing spreadsheet files through JSON operations
type: docs
url: /net/aspose.cells.gridjs/
---
The **Aspose.Cells.GridJs** namespace encapsulates all classes of GridJs, providing simple APIs for viewing or editing spreadsheet files through JSON operations.

## Classes

| Class | Description |
| --- | --- |
| [Config](./config/) | Represents all the static settings for GridJs |
| [DefaultGridJsJsonCache](./defaultgridjsjsoncache/) | Default JSON cache implementation with two levels: an in-memory L1 cache with LRU eviction and TTL, and an optional on-disk L2 cache with gzip storage, TTL, and a size budget. |
| [GridAbstractCalculationEngine](./gridabstractcalculationengine/) | Represents user's custom calculation engine to extend the default calculation engine of Aspose.Cells. |
| [GridCacheForStream](./gridcacheforstream/) | This class contains the cache operations for GridJs. User shall implement his own business logic for storage based on it.. |
| [GridCalculationData](./gridcalculationdata/) | Represents the required data when calculating one function, such as function name, parameters, ...etc. |
| [GridCellException](./gridcellexception/) | The exception that is thrown when GridJs specified error occurs. |
| [GridInterruptMonitor](./gridinterruptmonitor/) | Represents all operator about the calculation interrupt. |
| [GridJsChatControllerBase](./gridjschatcontrollerbase/) |  |
| [GridJsControllerBase](./gridjscontrollerbase/) |  |
| [GridJsLogger](./gridjslogger/) | Provides a lightweight logging system for GridJs server. Supports console and file output with configurable log levels. Default level is None. In DEBUG build, the default level is Debug (outputs all messages). Supports log file rolling by day/week/month. |
| [GridJsOptions](./gridjsoptions/) | Represents all the load options for GridJs |
| [GridJsPermissionException](./gridjspermissionexception/) | represents permission exception in collaboration mode.only available in java version now, will be available in .net/python version in future. |
| [GridJsService](./gridjsservice/) | Provides the basic operation apis used in controller actions. |
| [GridJsWorkbook](./gridjsworkbook/) | Represents the main entry class for GridJs |
| [GridReferredArea](./gridreferredarea/) | Represents a referred area by the formula. |
| [GridUpdateMonitor](./gridupdatemonitor/) | Monitor for user to track the change of update operation. |
| [GridWorkbookSettings](./gridworkbooksettings/) | Represents the settings of the workbook. |
| [JsonCacheOptions](./jsoncacheoptions/) | Configuration options for JSON caching in GridJs. Controls both memory (L1) and disk (L2) cache behavior. |
| [OprMessageService](./oprmessageservice/) | This class provide all the operations for messages sync in Collaborative mode . |
| [SsrmBlockResult](./ssrmblockresult/) | One SSRM row block returned by [`SsrmBlockAsync`](../aspose.cells.gridjs/igridjsservice/ssrmblockasync/), carrying the gzip-compressed block payload together with the generation and version information the client needs to validate and place the block. |
| [SsrmEngine](./ssrmengine/) | The server-side row model (SSRM) engine. SSRM stores large worksheets as gzip-compressed row blocks on disk so the grid can load, search and edit them without keeping the whole sheet in memory. The engine is a process-wide singleton shared by all GridJs services; it shuts down automatically when the process exits, and [`Shutdown`](../aspose.cells.gridjs/ssrmengine/shutdown/) can be called earlier from the host application's stop hook to release builder tasks and workbook handles deterministically. |
| [SsrmOptions](./ssrmoptions/) | Configures server-side row model behavior. SSRM is disabled when [`BlockRowSize`](../aspose.cells.gridjs/ssrmoptions/blockrowsize/) is below [`MinBlockRowSize`](../aspose.cells.gridjs/ssrmoptions/minblockrowsize/) or [`IsWasm`](../aspose.cells.gridjs/config/iswasm/) is enabled. |
| [SsrmQueueFullException](./ssrmqueuefullexception/) | Indicates that a builder demand queue has reached [`MaxQueuedTasksPerBuilder`](../aspose.cells.gridjs/ssrmoptions/maxqueuedtasksperbuilder/). The HTTP layer maps this exception to status 429 so clients can back off and retry. |
| [SsrmReadOnlyException](./ssrmreadonlyexception/) | Deterministic conflict returned by legacy workbook mutation APIs for SSRM-owned workbooks. |
| [SsrmSearchMatch](./ssrmsearchmatch/) | One search hit: the sheet, the absolute cell coordinate, the matched display text and the hit kind. |
| [SsrmSearchResult](./ssrmsearchresult/) | Result of a server-side SSRM search over the current generation. |
| [SsrmSearchSheet](./ssrmsearchsheet/) | A sheet participating in the search, with its display name and the generation that was scanned. |
## Interfaces

| Interface | Description |
| --- | --- |
| [CoWorkUserProvider](./coworkuserprovider/) | Represents the user provider inerface in collabration mode.only available in java version now, will be available in .net/python version in future. Customer application can implement this interface to provide the user information. |
| [IGridJsChatModel](./igridjschatmodel/) | Performs one model call. Returns the assistant message as JSON, preserving tool call IDs. |
| [IGridJsJsonCache](./igridjsjsoncache/) | JSON cache interface - customers implement specific storage and invalidation strategies |
| [IGridJsService](./igridjsservice/) | Reprensents the basic operation apis interface used in controller actions. |
| [ISsrmWorkbookAuthorizer](./issrmworkbookauthorizer/) | Defines host policy for workbook-level SSRM access. Implement this interface whenever a user provider is configured. |
| [ITextTranslator](./itexttranslator/) | Defines a contract for text translation services used by GridJs. Consumers implement this interface to provide translation of worksheet cell strings into a specified target language. The implementation is injected into GridJsWorkbook and GridJsService to enable language localization of sheet data. |
## Enumeration

| Enumeration | Description |
| --- | --- |
| [CoWorkOperationType](./coworkoperationtype/) | Represents the action operation type in collabration mode.only available in java version now, will be available in .net/python version in future. |
| [CoWorkUserPermission](./coworkuserpermission/) | represent the user permission in collaboration mode.only available in java version now, will be available in .net/python version in future. |
| [GridExceptionType](./gridexceptiontype/) | Represents custom exception code for GridJs. |
| [GridJsLogLevel](./gridjsloglevel/) | Specifies the log level for GridJs logging. |
| [GridJsLogRolling](./gridjslogrolling/) | Specifies the log file rolling strategy. |
| [GridLoadFormat](./gridloadformat/) | Represents the load file format. |


