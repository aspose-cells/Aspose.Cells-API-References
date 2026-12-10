---
title: SsrmEngine
second_title: Aspose.Cells for Java API Reference
description: The server-side row model SSRM engine.
type: docs
url: /java/com.aspose.gridjs/ssrmengine/
---

**Inheritance:**
java.lang.Object
```
public final class SsrmEngine
```

The server-side row model (SSRM) engine. SSRM stores large worksheets as gzip-compressed row blocks on disk so the grid can load, search and edit them without keeping the whole sheet in memory. The engine is a process-wide singleton shared by all GridJs services; it shuts down automatically when the process exits, and [shutdown()](../../com.aspose.gridjs/ssrmengine\#shutdown--) can be called earlier from the host application's stop hook to release builder tasks and workbook handles deterministically.
## Constructors

| Constructor | Description |
| --- | --- |
| [SsrmEngine()](#SsrmEngine--) |  |
## Methods

| Method | Description |
| --- | --- |
| [applyOperationsAsync(String uid, String sheetId, String opsJson)](#applyOperationsAsync-java.lang.String-java.lang.String-java.lang.String-) | Applies a batch of edit operations (cell values, row/column structure, widths, visibility, sorting) to an SSRM sheet and returns the operation result JSON with the new generation and version information. |
| [assertLegacyWorkbookWriteAllowed(String uid)](#assertLegacyWorkbookWriteAllowed-java.lang.String-) | Guards legacy whole-workbook mutation APIs: throws @CREF17\_ when the workbook is SSRM-owned and the call does not originate from the SSRM edit path. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [evictLingering()](#evictLingering--) | Evict Builders past the linger window (port of toy EvictLingering). |
| [getClass()](#getClass--) |  |
| [getOrCreate()](#getOrCreate--) | Gets the process-wide SSRM engine instance, creating it on first use. |
| [getStatus(String uid, String sheetId)](#getStatus-java.lang.String-java.lang.String-) | Returns a diagnostic JSON document describing the SSRM state of one sheet: current and historical generations, block readiness and builder activity. |
| [hashCode()](#hashCode--) |  |
| [initAsync(String uid, String sheetId, String locale)](#initAsync-java.lang.String-java.lang.String-java.lang.String-) | Initializes SSRM for one sheet and returns the init response JSON (generation id, sheet metadata and the first row blocks). |
| [isEnabled()](#isEnabled--) | Returns whether SSRM is enabled for this process. |
| [isWorkbookSsrm(String uid)](#isWorkbookSsrm-java.lang.String-) | Returns whether the workbook identified by this uid is served by SSRM, either through a live in-memory context or through block data already persisted on disk. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [readBlockAsync(String uid, String sheetId, String generationId, int blockIdx)](#readBlockAsync-java.lang.String-java.lang.String-java.lang.String-int-) | Reads one gzip-compressed row block of a sheet. |
| [searchAsync(String uid, String sheetId, String generationId, String queryText, String lookin, String within, String searchBy, boolean isCaseSense, boolean matchWhole, int maxResults)](#searchAsync-java.lang.String-java.lang.String-java.lang.String-java.lang.String-java.lang.String-java.lang.String-java.lang.String-boolean-boolean-int-) | Runs an Excel-style search over the sheet blocks of the requested generation and returns the ordered matches. |
| [shutdown()](#shutdown--) | Shuts the engine down: stops background maintenance, cancels and disposes all block builders and releases their workbook handles. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### SsrmEngine() {#SsrmEngine--}
```
public SsrmEngine()
```


### applyOperationsAsync(String uid, String sheetId, String opsJson) {#applyOperationsAsync-java.lang.String-java.lang.String-java.lang.String-}
```
public Future applyOperationsAsync(String uid, String sheetId, String opsJson)
```


Applies a batch of edit operations (cell values, row/column structure, widths, visibility, sorting) to an SSRM sheet and returns the operation result JSON with the new generation and version information. Edits are serialized per sheet and checked against an optimistic data version so concurrent writers cannot silently overwrite each other; small changes are committed immediately, while larger batches commit in the background and the response reports the pending state. Throws [SsrmQueueFullException](../../com.aspose.gridjs/ssrmqueuefullexception) (HTTP 429) when the write queue is saturated.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| uid | java.lang.String | The workbook uid. |
| sheetId | java.lang.String | The sheet id, e.g. "s0". |
| opsJson | java.lang.String | The operations batch JSON, e.g. \{"ops":[\{"type":"setCell","r":0,"c":0,"v":"x"\}],"expectedDataVersion":-1\}. |

**Returns:**
java.util.concurrent.Future - A JSON string describing the committed generation and versions.
### assertLegacyWorkbookWriteAllowed(String uid) {#assertLegacyWorkbookWriteAllowed-java.lang.String-}
```
public static void assertLegacyWorkbookWriteAllowed(String uid)
```


Guards legacy whole-workbook mutation APIs: throws @CREF17\_ when the workbook is SSRM-owned and the call does not originate from the SSRM edit path. SSRM workbooks must be modified through [applyOperationsAsync(String,String,String)](../../com.aspose.gridjs/ssrmengine\#applyOperationsAsync-String-String-String-).

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| uid | java.lang.String | The workbook uid being mutated. |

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
### evictLingering() {#evictLingering--}
```
public void evictLingering()
```


Evict Builders past the linger window (port of toy EvictLingering). Called by warmup-gated polling and Shutdown.

**Remarks**

Controller decision R1 (carried forward from the Task 11 review): the predicate has three states, with a unified time basis of SsrmBuilder.IdleSince as the silent anchor \\u9225?the final Task 11 implementation puts the linger wait inside RunAsync (waiting while state=Working, only timing out to Idle -> exit), so Idle is transient and the brief skeleton's "only pick State==Idle" never matches. Three states: 1) Spawned AND Token.IsCancellationRequested: lingering after cancellation (RunGatedAsync's pre-check exits silently / canceled before Task.Run was even scheduled); 2) Idle: transient state after a linger timeout exit; 3) Draining: RunAsync has exited but the registration remains (the Workbook is still held on the normal path); DisposeNow is needed to release it and remove it from \_builders. A non-cancelled Spawned is a legitimate gated builder waiting for a warmup slot and must not be evicted.

### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getOrCreate() {#getOrCreate--}
```
public static SsrmEngine getOrCreate()
```


Gets the process-wide SSRM engine instance, creating it on first use. Existing block data on disk is recovered automatically.

**Returns:**
[SsrmEngine](../../com.aspose.gridjs/ssrmengine) - The process-wide SSRM engine instance.
### getStatus(String uid, String sheetId) {#getStatus-java.lang.String-java.lang.String-}
```
public String getStatus(String uid, String sheetId)
```


Returns a diagnostic JSON document describing the SSRM state of one sheet: current and historical generations, block readiness and builder activity. Returns `{"empty":true}` when the sheet has no SSRM state.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| uid | java.lang.String | The workbook uid. |
| sheetId | java.lang.String | The sheet id, e.g. "s0". |

**Returns:**
java.lang.String - A diagnostic JSON document describing the SSRM state of the sheet, or `{"empty":true}` when the sheet has no SSRM state.
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### initAsync(String uid, String sheetId, String locale) {#initAsync-java.lang.String-java.lang.String-java.lang.String-}
```
public Future initAsync(String uid, String sheetId, String locale)
```


Initializes SSRM for one sheet and returns the init response JSON (generation id, sheet metadata and the first row blocks). When the workbook content has not changed since a previous init, the existing generation is reused and no rebuild happens; concurrent init requests for the same sheet are coalesced into a single execution. Throws [SsrmQueueFullException](../../com.aspose.gridjs/ssrmqueuefullexception) when the build queue is saturated (HTTP 429).

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| uid | java.lang.String | The workbook uid. |
| sheetId | java.lang.String | The sheet id, e.g. "s0". |
| locale | java.lang.String | Optional locale used for localized cell display values. |

**Returns:**
java.util.concurrent.Future - A JSON string with the generation id, metadata and first blocks.
### isEnabled() {#isEnabled--}
```
public static boolean isEnabled()
```


Returns whether SSRM is enabled for this process. SSRM is enabled when [SsrmOptions.getBlockRowSize()](../../com.aspose.gridjs/ssrmoptions\#getBlockRowSize--) is at least [SsrmOptions.MIN\_BLOCK\_ROW\_SIZE](../../com.aspose.gridjs/ssrmoptions\#MIN-BLOCK-ROW-SIZE) and the application is not running in WASM mode.

**Returns:**
boolean - `true` if SSRM is enabled; otherwise, `false`.
### isWorkbookSsrm(String uid) {#isWorkbookSsrm-java.lang.String-}
```
public static boolean isWorkbookSsrm(String uid)
```


Returns whether the workbook identified by this uid is served by SSRM, either through a live in-memory context or through block data already persisted on disk.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| uid | java.lang.String | The workbook uid. |

**Returns:**
boolean - `true` if the workbook is served by SSRM; otherwise, `false`.
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### readBlockAsync(String uid, String sheetId, String generationId, int blockIdx) {#readBlockAsync-java.lang.String-java.lang.String-java.lang.String-int-}
```
public Future readBlockAsync(String uid, String sheetId, String generationId, int blockIdx)
```


Reads one gzip-compressed row block of a sheet. An empty or current  reads from the current generation; a block that is not built yet is built on demand. A stale  reads that historical generation read-only, and the result still reports the current generation id so the client can detect the change. Throws [SsrmQueueFullException](../../com.aspose.gridjs/ssrmqueuefullexception) (HTTP 429) when on-demand building saturates the queue, FileNotFoundException (HTTP 404) when the block does not exist in the requested generation, and IllegalArgumentException (HTTP 400) when the block index is out of range in the current generation.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| uid | java.lang.String | The workbook uid. |
| sheetId | java.lang.String | The sheet id, e.g. "s0". |
| generationId | java.lang.String | The generation to read from; empty means the current generation. |
| blockIdx | int | Zero-based block index. |

**Returns:**
java.util.concurrent.Future - The block payload with its generation and version information.
### searchAsync(String uid, String sheetId, String generationId, String queryText, String lookin, String within, String searchBy, boolean isCaseSense, boolean matchWhole, int maxResults) {#searchAsync-java.lang.String-java.lang.String-java.lang.String-java.lang.String-java.lang.String-java.lang.String-java.lang.String-boolean-boolean-int-}
```
public Future searchAsync(String uid, String sheetId, String generationId, String queryText, String lookin, String within, String searchBy, boolean isCaseSense, boolean matchWhole, int maxResults)
```


Runs an Excel-style search over the sheet blocks of the requested generation and returns the ordered matches. Throws [SsrmQueueFullException](../../com.aspose.gridjs/ssrmqueuefullexception) (HTTP 429) when the search queue is saturated.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| uid | java.lang.String | The workbook uid. |
| sheetId | java.lang.String | The sheet id, e.g. "s0"; ignored when  is "workbook". |
| generationId | java.lang.String | The generation to scan; empty means the current generation. |
| queryText | java.lang.String | The text or formula to search for. |
| lookin | java.lang.String | What to scan: "values" (default) or "formulas". |
| within | java.lang.String | Search scope: "sheet" (default, one sheet) or "workbook" ( all SSRM sheets). |
| searchBy | java.lang.String | Match layout: "row" (default) or "column". |
| isCaseSense | boolean | Whether matching is case-sensitive. |
| matchWhole | boolean | Whether only whole-cell matches count. |
| maxResults | int | Maximum number of matches to return; the scan itself is capped at a hard limit of 5000. |

**Returns:**
java.util.concurrent.Future - The search result with match coordinates, display text and hit kind.
### shutdown() {#shutdown--}
```
public void shutdown()
```


Shuts the engine down: stops background maintenance, cancels and disposes all block builders and releases their workbook handles. Safe to call more than once; pending requests are cancelled. Register this from the host application's stop hook for deterministic cleanup; otherwise the engine shuts down automatically when the process exits.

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

