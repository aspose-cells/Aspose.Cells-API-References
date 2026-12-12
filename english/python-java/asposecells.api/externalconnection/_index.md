---
title: "ExternalConnection Class"
linktitle: "ExternalConnection"
articleTitle: "ExternalConnection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.ExternalConnection class. Specifies an external data connection"
type: docs
weight: 2400
url: "/python-java/asposecells.api/externalconnection/"
keywords: "ExternalConnection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## ExternalConnection class

Specifies an external data connection

```python
class ExternalConnection
```

## Methods

| Name | Description |
| --- | --- |
| [getBackgroundRefresh](#getbackgroundrefresh)() | Indicates whether the connection can be refreshed in the background (asynchronously). true if preferred usage of the connection is to refresh asynchronously in the background; false if preferred usage of the connection is to refresh synchronously in the foreground. |
| [getClassType](#getclasstype)() | Gets the type of this ExternalConnection object. See ExternalConnectionClassType |
| [getCommand](#getcommand)() | The string containing the database command to pass to the data provider API that will interact with the external source in order to retrieve data |
| [getCommandType](#getcommandtype)() | Specifies the OLE DB command type. 1. Query specifies a cube name 2. Query specifies a SQL statement 3. Query specifies a table name 4. Query specifies that default information has been given, and it is up to the provider how to interpret. 5. Query is against a web based List Data Provider. See OLEDBCommandType |
| [getConnectionDescription](#getconnectiondescription)() | Specifies the user description for this connection |
| [getConnectionFile](#getconnectionfile)() | Gets the connection file. |
| [getConnectionId](#getconnectionid)() | :deprecated: Use ExternalConnection.Id property instead. |
| [getConnectionString](#getconnectionstring)() | The connection information string is used to make contact with an OLE DB or ODBC data source. |
| [getCredentials](#getcredentials)() | :deprecated: Use ExternalConnection.CredentialsMethodType property instead. |
| [getCredentialsMethodType](#getcredentialsmethodtype)() | Specifies the authentication method to be used when establishing (or re-establishing) the connection. See CredentialsMethodType |
| [getId](#getid)() | Gets the id of the connection. |
| [getKeepAlive](#getkeepalive)() | True when the spreadsheet application should make efforts to keep the connection open. When false, the application should close the connection after retrieving the information. |
| [getName](#getname)() | Specifies the name of the connection. Each connection must have a unique name. |
| [getOdcFile](#getodcfile)() | Specifies the full path to external connection file from which this connection was created. If a connection fails during an attempt to refresh data, and reconnectionMethod=1, then the spreadsheet application will try again using information from the external connection file instead of the connection object embedded within the workbook. |
| [getOnlyUseConnectionFile](#getonlyuseconnectionfile)() | Indicates whether the spreadsheet application should always and only use the connection information in the external connection file indicated by the odcFile attribute when the connection is refreshed. If false, then the spreadsheet application should follow the procedure indicated by the reconnectionMethod attribute |
| [getParameters](#getparameters)() | Gets ConnectionParameterCollection for an ODBC or web query. |
| [getPowerQueryFormula](#getpowerqueryformula)() | Gets the definition of power query formula. |
| [getReconnectionMethod](#getreconnectionmethod)() | :deprecated: Use ExternalConnection.ReconnectionMethodType property instead. |
| [getReconnectionMethodType](#getreconnectionmethodtype)() | Specifies what the spreadsheet application should do when a connection fails. The default value is ReConnectionMethodType.Required. See ReConnectionMethodType |
| [getRefreshInternal](#getrefreshinternal)() | Specifies the number of minutes between automatic refreshes of the connection. |
| [getRefreshOnLoad](#getrefreshonload)() | True if this connection should be refreshed when opening the file; otherwise, false. |
| [getSSOId](#getssoid)() | Identifier for Single Sign On (SSO) used for authentication between an intermediate spreadsheetML server and the external data source. |
| [getSaveData](#getsavedata)() | True if the external data fetched over the connection to populate a table is to be saved with the workbook; otherwise, false. |
| [getSavePassword](#getsavepassword)() | True if the password is to be saved as part of the connection string; otherwise, False. |
| [getSecondCommand](#getsecondcommand)() | Specifies a second command text string that is persisted when PivotTable server-based page fields are in use. For ODBC connections, serverCommand is usually a broader query than command (no WHERE clause is present in the former). Based on these 2 commands(Command and ServerCommand), parameter UI can be populated and parameterized queries can be constructed |
| [getSourceFile](#getsourcefile)() | Used when the external data source is file-based. When a connection to such a data source fails, the spreadsheet application attempts to connect directly to this file. May be expressed in URI or system-specific file path notation. |
| [getSourceType](#getsourcetype)() | Gets the external connection DataSource type. See ConnectionDataSourceType |
| [getType](#gettype)() | :deprecated: Use ExternalConnection.SourceType property instead. |
| [isDeleted](#isdeleted)() | Indicates whether the associated workbook connection has been deleted. true if the connection has been deleted; otherwise, false. |
| [isNew](#isnew)() | True if the connection has not been refreshed for the first time; otherwise, false. This state can happen when the user saves the file before a query has finished returning. |
| [setBackgroundRefresh](#setbackgroundrefresh)(bool) | Indicates whether the connection can be refreshed in the background (asynchronously). true if preferred usage of the connection is to refresh asynchronously in the background; false if preferred usage of the connection is to refresh synchronously in the foreground. |
| [setCommand](#setcommand)(str) | The string containing the database command to pass to the data provider API that will interact with the external source in order to retrieve data |
| [setCommandType](#setcommandtype)(int) | Specifies the OLE DB command type. 1. Query specifies a cube name 2. Query specifies a SQL statement 3. Query specifies a table name 4. Query specifies that default information has been given, and it is up to the provider how to interpret. 5. Query is against a web based List Data Provider. See OLEDBCommandType |
| [setConnectionDescription](#setconnectiondescription)(str) | Specifies the user description for this connection |
| [setConnectionString](#setconnectionstring)(str) | The connection information string is used to make contact with an OLE DB or ODBC data source. |
| [setCredentials](#setcredentials)(int) | :deprecated: Use ExternalConnection.CredentialsMethodType property instead. |
| [setCredentialsMethodType](#setcredentialsmethodtype)(int) | Specifies the authentication method to be used when establishing (or re-establishing) the connection. See CredentialsMethodType |
| [setDeleted](#setdeleted)(bool) | Indicates whether the associated workbook connection has been deleted. true if the connection has been deleted; otherwise, false. |
| [setKeepAlive](#setkeepalive)(bool) | True when the spreadsheet application should make efforts to keep the connection open. When false, the application should close the connection after retrieving the information. |
| [setName](#setname)(str) | Specifies the name of the connection. Each connection must have a unique name. |
| [setNew](#setnew)(bool) | True if the connection has not been refreshed for the first time; otherwise, false. This state can happen when the user saves the file before a query has finished returning. |
| [setOdcFile](#setodcfile)(str) | Specifies the full path to external connection file from which this connection was created. If a connection fails during an attempt to refresh data, and reconnectionMethod=1, then the spreadsheet application will try again using information from the external connection file instead of the connection object embedded within the workbook. |
| [setOnlyUseConnectionFile](#setonlyuseconnectionfile)(bool) | Indicates whether the spreadsheet application should always and only use the connection information in the external connection file indicated by the odcFile attribute when the connection is refreshed. If false, then the spreadsheet application should follow the procedure indicated by the reconnectionMethod attribute |
| [setReconnectionMethod](#setreconnectionmethod)(int) | :deprecated: Use ExternalConnection.ReconnectionMethodType property instead. |
| [setReconnectionMethodType](#setreconnectionmethodtype)(int) | Specifies what the spreadsheet application should do when a connection fails. The default value is ReConnectionMethodType.Required. See ReConnectionMethodType |
| [setRefreshInternal](#setrefreshinternal)(int) | Specifies the number of minutes between automatic refreshes of the connection. |
| [setRefreshOnLoad](#setrefreshonload)(bool) | True if this connection should be refreshed when opening the file; otherwise, false. |
| [setSSOId](#setssoid)(str) | Identifier for Single Sign On (SSO) used for authentication between an intermediate spreadsheetML server and the external data source. |
| [setSaveData](#setsavedata)(bool) | True if the external data fetched over the connection to populate a table is to be saved with the workbook; otherwise, false. |
| [setSavePassword](#setsavepassword)(bool) | True if the password is to be saved as part of the connection string; otherwise, False. |
| [setSecondCommand](#setsecondcommand)(str) | Specifies a second command text string that is persisted when PivotTable server-based page fields are in use. For ODBC connections, serverCommand is usually a broader query than command (no WHERE clause is present in the former). Based on these 2 commands(Command and ServerCommand), parameter UI can be populated and parameterized queries can be constructed |
| [setSourceFile](#setsourcefile)(str) | Used when the external data source is file-based. When a connection to such a data source fails, the spreadsheet application attempts to connect directly to this file. May be expressed in URI or system-specific file path notation. |
| [setSourceType](#setsourcetype)(int) | Sets the external connection DataSource type. See ConnectionDataSourceType |
| [setType](#settype)(int) | :deprecated: Use ExternalConnection.SourceType property instead. |

### getBackgroundRefresh() {#getbackgroundrefresh}

Indicates whether the connection can be refreshed in the background (asynchronously). true if preferred usage of the connection is to refresh asynchronously in the background; false if preferred usage of the connection is to refresh synchronously in the foreground.

```python
def getBackgroundRefresh(self) -> bool
```

**Returns:** bool

### getClassType() {#getclasstype}

Gets the type of this ExternalConnection object. See ExternalConnectionClassType

```python
def getClassType(self) -> int
```

**Returns:** int

### getCommand() {#getcommand}

The string containing the database command to pass to the data provider API that will interact with the external source in order to retrieve data

```python
def getCommand(self) -> str
```

**Returns:** str

### getCommandType() {#getcommandtype}

Specifies the OLE DB command type. 1. Query specifies a cube name 2. Query specifies a SQL statement 3. Query specifies a table name 4. Query specifies that default information has been given, and it is up to the provider how to interpret. 5. Query is against a web based List Data Provider. See OLEDBCommandType

```python
def getCommandType(self) -> int
```

**Returns:** int

### getConnectionDescription() {#getconnectiondescription}

Specifies the user description for this connection

```python
def getConnectionDescription(self) -> str
```

**Returns:** str

### getConnectionFile() {#getconnectionfile}

Gets the connection file.

```python
def getConnectionFile(self) -> str
```

**Returns:** str

### getConnectionId() {#getconnectionid}

:deprecated: Use ExternalConnection.Id property instead.

```python
def getConnectionId(self) -> int
```

**Returns:** int

### getConnectionString() {#getconnectionstring}

The connection information string is used to make contact with an OLE DB or ODBC data source.

```python
def getConnectionString(self) -> str
```

**Returns:** str

### getCredentials() {#getcredentials}

:deprecated: Use ExternalConnection.CredentialsMethodType property instead.

```python
def getCredentials(self) -> int
```

**Returns:** int

### getCredentialsMethodType() {#getcredentialsmethodtype}

Specifies the authentication method to be used when establishing (or re-establishing) the connection. See CredentialsMethodType

```python
def getCredentialsMethodType(self) -> int
```

**Returns:** int

### getId() {#getid}

Gets the id of the connection.

```python
def getId(self) -> int
```

**Returns:** int

### getKeepAlive() {#getkeepalive}

True when the spreadsheet application should make efforts to keep the connection open. When false, the application should close the connection after retrieving the information.

```python
def getKeepAlive(self) -> bool
```

**Returns:** bool

### getName() {#getname}

Specifies the name of the connection. Each connection must have a unique name.

```python
def getName(self) -> str
```

**Returns:** str

### getOdcFile() {#getodcfile}

Specifies the full path to external connection file from which this connection was created. If a connection fails during an attempt to refresh data, and reconnectionMethod=1, then the spreadsheet application will try again using information from the external connection file instead of the connection object embedded within the workbook.

```python
def getOdcFile(self) -> str
```

**Returns:** str

### getOnlyUseConnectionFile() {#getonlyuseconnectionfile}

Indicates whether the spreadsheet application should always and only use the connection information in the external connection file indicated by the odcFile attribute when the connection is refreshed.  If false, then the spreadsheet application should follow the procedure indicated by the reconnectionMethod attribute

```python
def getOnlyUseConnectionFile(self) -> bool
```

**Returns:** bool

### getParameters() {#getparameters}

Gets ConnectionParameterCollection for an ODBC or web query.

```python
def getParameters(self) -> ConnectionParameterCollection
```

**Returns:** [ConnectionParameterCollection](../../../asposecells.api/connectionparametercollection/)

### getPowerQueryFormula() {#getpowerqueryformula}

Gets the definition of power query formula.

```python
def getPowerQueryFormula(self) -> PowerQueryFormula
```

**Returns:** [PowerQueryFormula](../../../asposecells.api/powerqueryformula/)

### getReconnectionMethod() {#getreconnectionmethod}

:deprecated: Use ExternalConnection.ReconnectionMethodType property instead.

```python
def getReconnectionMethod(self) -> int
```

**Returns:** int

### getReconnectionMethodType() {#getreconnectionmethodtype}

Specifies what the spreadsheet application should do when a connection fails. The default value is ReConnectionMethodType.Required. See ReConnectionMethodType

```python
def getReconnectionMethodType(self) -> int
```

**Returns:** int

### getRefreshInternal() {#getrefreshinternal}

Specifies the number of minutes between automatic refreshes of the connection.

```python
def getRefreshInternal(self) -> int
```

**Returns:** int

### getRefreshOnLoad() {#getrefreshonload}

True if this connection should be refreshed when opening the file; otherwise, false.

```python
def getRefreshOnLoad(self) -> bool
```

**Returns:** bool

### getSSOId() {#getssoid}

Identifier for Single Sign On (SSO) used for authentication between an intermediate spreadsheetML server and the external data source.

```python
def getSSOId(self) -> str
```

**Returns:** str

### getSaveData() {#getsavedata}

True if the external data fetched over the connection to populate a table is to be saved with the workbook; otherwise, false.

```python
def getSaveData(self) -> bool
```

**Returns:** bool

### getSavePassword() {#getsavepassword}

True if the password is to be saved as part of the connection string; otherwise, False.

```python
def getSavePassword(self) -> bool
```

**Returns:** bool

### getSecondCommand() {#getsecondcommand}

Specifies a second command text string that is persisted when PivotTable server-based page fields are in use. For ODBC connections, serverCommand is usually a broader query than command (no WHERE clause is present in the former). Based on these 2 commands(Command and ServerCommand), parameter UI can be populated and parameterized queries can be constructed

```python
def getSecondCommand(self) -> str
```

**Returns:** str

### getSourceFile() {#getsourcefile}

Used when the external data source is file-based. When a connection to such a data source fails, the spreadsheet application attempts to connect directly to this file. May be expressed in URI or system-specific file path notation.

```python
def getSourceFile(self) -> str
```

**Returns:** str

### getSourceType() {#getsourcetype}

Gets the external connection DataSource type. See ConnectionDataSourceType

```python
def getSourceType(self) -> int
```

**Returns:** int

### getType() {#gettype}

:deprecated: Use ExternalConnection.SourceType property instead.

```python
def getType(self) -> int
```

**Returns:** int

### isDeleted() {#isdeleted}

Indicates whether the associated workbook connection has been deleted.  true if the connection has been deleted; otherwise, false.

```python
def isDeleted(self) -> bool
```

**Returns:** bool

### isNew() {#isnew}

True if the connection has not been refreshed for the first time; otherwise, false. This state can happen when the user saves the file before a query has finished returning.

```python
def isNew(self) -> bool
```

**Returns:** bool

### setBackgroundRefresh(bool) {#setbackgroundrefresh}

Indicates whether the connection can be refreshed in the background (asynchronously). true if preferred usage of the connection is to refresh asynchronously in the background; false if preferred usage of the connection is to refresh synchronously in the foreground.

```python
def setBackgroundRefresh(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setCommand(str) {#setcommand}

The string containing the database command to pass to the data provider API that will interact with the external source in order to retrieve data

```python
def setCommand(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setCommandType(int) {#setcommandtype}

Specifies the OLE DB command type. 1. Query specifies a cube name 2. Query specifies a SQL statement 3. Query specifies a table name 4. Query specifies that default information has been given, and it is up to the provider how to interpret. 5. Query is against a web based List Data Provider. See OLEDBCommandType

```python
def setCommandType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setConnectionDescription(str) {#setconnectiondescription}

Specifies the user description for this connection

```python
def setConnectionDescription(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setConnectionString(str) {#setconnectionstring}

The connection information string is used to make contact with an OLE DB or ODBC data source.

```python
def setConnectionString(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setCredentials(int) {#setcredentials}

:deprecated: Use ExternalConnection.CredentialsMethodType property instead.

```python
def setCredentials(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setCredentialsMethodType(int) {#setcredentialsmethodtype}

Specifies the authentication method to be used when establishing (or re-establishing) the connection. See CredentialsMethodType

```python
def setCredentialsMethodType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setDeleted(bool) {#setdeleted}

Indicates whether the associated workbook connection has been deleted.  true if the connection has been deleted; otherwise, false.

```python
def setDeleted(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setKeepAlive(bool) {#setkeepalive}

True when the spreadsheet application should make efforts to keep the connection open. When false, the application should close the connection after retrieving the information.

```python
def setKeepAlive(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setName(str) {#setname}

Specifies the name of the connection. Each connection must have a unique name.

```python
def setName(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setNew(bool) {#setnew}

True if the connection has not been refreshed for the first time; otherwise, false. This state can happen when the user saves the file before a query has finished returning.

```python
def setNew(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setOdcFile(str) {#setodcfile}

Specifies the full path to external connection file from which this connection was created. If a connection fails during an attempt to refresh data, and reconnectionMethod=1, then the spreadsheet application will try again using information from the external connection file instead of the connection object embedded within the workbook.

```python
def setOdcFile(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setOnlyUseConnectionFile(bool) {#setonlyuseconnectionfile}

Indicates whether the spreadsheet application should always and only use the connection information in the external connection file indicated by the odcFile attribute when the connection is refreshed.  If false, then the spreadsheet application should follow the procedure indicated by the reconnectionMethod attribute

```python
def setOnlyUseConnectionFile(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setReconnectionMethod(int) {#setreconnectionmethod}

:deprecated: Use ExternalConnection.ReconnectionMethodType property instead.

```python
def setReconnectionMethod(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setReconnectionMethodType(int) {#setreconnectionmethodtype}

Specifies what the spreadsheet application should do when a connection fails. The default value is ReConnectionMethodType.Required. See ReConnectionMethodType

```python
def setReconnectionMethodType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setRefreshInternal(int) {#setrefreshinternal}

Specifies the number of minutes between automatic refreshes of the connection.

```python
def setRefreshInternal(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setRefreshOnLoad(bool) {#setrefreshonload}

True if this connection should be refreshed when opening the file; otherwise, false.

```python
def setRefreshOnLoad(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setSSOId(str) {#setssoid}

Identifier for Single Sign On (SSO) used for authentication between an intermediate spreadsheetML server and the external data source.

```python
def setSSOId(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setSaveData(bool) {#setsavedata}

True if the external data fetched over the connection to populate a table is to be saved with the workbook; otherwise, false.

```python
def setSaveData(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setSavePassword(bool) {#setsavepassword}

True if the password is to be saved as part of the connection string; otherwise, False.

```python
def setSavePassword(self, value : bool) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | bool |  |

**Returns:** None

### setSecondCommand(str) {#setsecondcommand}

Specifies a second command text string that is persisted when PivotTable server-based page fields are in use. For ODBC connections, serverCommand is usually a broader query than command (no WHERE clause is present in the former). Based on these 2 commands(Command and ServerCommand), parameter UI can be populated and parameterized queries can be constructed

```python
def setSecondCommand(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setSourceFile(str) {#setsourcefile}

Used when the external data source is file-based. When a connection to such a data source fails, the spreadsheet application attempts to connect directly to this file. May be expressed in URI or system-specific file path notation.

```python
def setSourceFile(self, value : str) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | str |  |

**Returns:** None

### setSourceType(int) {#setsourcetype}

Sets the external connection DataSource type. See ConnectionDataSourceType

```python
def setSourceType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### setType(int) {#settype}

:deprecated: Use ExternalConnection.SourceType property instead.

```python
def setType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** None

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

