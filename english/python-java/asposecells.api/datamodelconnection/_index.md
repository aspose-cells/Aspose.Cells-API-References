---
title: "DataModelConnection Class"
linktitle: "DataModelConnection"
articleTitle: "DataModelConnection"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.DataModelConnection class. Specifies a data model connection"
type: docs
weight: 1710
url: "/python-java/asposecells.api/datamodelconnection/"
keywords: "DataModelConnection, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## DataModelConnection class

Specifies a data model connection

```python
class DataModelConnection : ExternalConnection
```

## Methods

| Name | Description |
| --- | --- |
| [getBackgroundRefresh](../../asposecells.api/externalconnection/#getbackgroundrefresh)() | Indicates whether the connection can be refreshed in the background (asynchronously). true if preferred usage of the connection is to refresh asynchronously in the background; false if preferred usage of the connection is to refresh synchronously in the foreground. |
| [getClassType](#getclasstype)() | Gets the type of this ExternalConnection object. See ExternalConnectionClassType |
| [getCommand](#getcommand)() | The string containing the database command to pass to the data provider API that will interact with the external source in order to retrieve data |
| [getCommandType](#getcommandtype)() | Returns OLEDBCommandType type. See OLEDBCommandType |
| [getConnectionDescription](../../asposecells.api/externalconnection/#getconnectiondescription)() | Specifies the user description for this connection |
| [getConnectionFile](../../asposecells.api/externalconnection/#getconnectionfile)() | Gets the connection file. |
| [getConnectionId](../../asposecells.api/externalconnection/#getconnectionid)() | :deprecated: Use ExternalConnection.Id property instead. |
| [getConnectionString](#getconnectionstring)() | The connection information string is used to make contact with an OLE DB or ODBC data source. |
| [getCredentials](../../asposecells.api/externalconnection/#getcredentials)() | :deprecated: Use ExternalConnection.CredentialsMethodType property instead. |
| [getCredentialsMethodType](../../asposecells.api/externalconnection/#getcredentialsmethodtype)() | Specifies the authentication method to be used when establishing (or re-establishing) the connection. See CredentialsMethodType |
| [getId](../../asposecells.api/externalconnection/#getid)() | Gets the id of the connection. |
| [getKeepAlive](../../asposecells.api/externalconnection/#getkeepalive)() | True when the spreadsheet application should make efforts to keep the connection open. When false, the application should close the connection after retrieving the information. |
| [getName](../../asposecells.api/externalconnection/#getname)() | Specifies the name of the connection. Each connection must have a unique name. |
| [getOdcFile](../../asposecells.api/externalconnection/#getodcfile)() | Specifies the full path to external connection file from which this connection was created. If a connection fails during an attempt to refresh data, and reconnectionMethod=1, then the spreadsheet application will try again using information from the external connection file instead of the connection object embedded within the workbook. |
| [getOnlyUseConnectionFile](../../asposecells.api/externalconnection/#getonlyuseconnectionfile)() | Indicates whether the spreadsheet application should always and only use the connection information in the external connection file indicated by the odcFile attribute when the connection is refreshed. If false, then the spreadsheet application should follow the procedure indicated by the reconnectionMethod attribute |
| [getParameters](../../asposecells.api/externalconnection/#getparameters)() | Gets ConnectionParameterCollection for an ODBC or web query. |
| [getPowerQueryFormula](../../asposecells.api/externalconnection/#getpowerqueryformula)() | Gets the definition of power query formula. |
| [getReconnectionMethod](../../asposecells.api/externalconnection/#getreconnectionmethod)() | :deprecated: Use ExternalConnection.ReconnectionMethodType property instead. |
| [getReconnectionMethodType](../../asposecells.api/externalconnection/#getreconnectionmethodtype)() | Specifies what the spreadsheet application should do when a connection fails. The default value is ReConnectionMethodType.Required. See ReConnectionMethodType |
| [getRefreshInternal](../../asposecells.api/externalconnection/#getrefreshinternal)() | Specifies the number of minutes between automatic refreshes of the connection. |
| [getRefreshOnLoad](../../asposecells.api/externalconnection/#getrefreshonload)() | True if this connection should be refreshed when opening the file; otherwise, false. |
| [getSSOId](../../asposecells.api/externalconnection/#getssoid)() | Identifier for Single Sign On (SSO) used for authentication between an intermediate spreadsheetML server and the external data source. |
| [getSaveData](../../asposecells.api/externalconnection/#getsavedata)() | True if the external data fetched over the connection to populate a table is to be saved with the workbook; otherwise, false. |
| [getSavePassword](../../asposecells.api/externalconnection/#getsavepassword)() | True if the password is to be saved as part of the connection string; otherwise, False. |
| [getSecondCommand](../../asposecells.api/externalconnection/#getsecondcommand)() | Specifies a second command text string that is persisted when PivotTable server-based page fields are in use. For ODBC connections, serverCommand is usually a broader query than command (no WHERE clause is present in the former). Based on these 2 commands(Command and ServerCommand), parameter UI can be populated and parameterized queries can be constructed |
| [getSourceFile](../../asposecells.api/externalconnection/#getsourcefile)() | Used when the external data source is file-based. When a connection to such a data source fails, the spreadsheet application attempts to connect directly to this file. May be expressed in URI or system-specific file path notation. |
| [getSourceType](../../asposecells.api/externalconnection/#getsourcetype)() | Gets the external connection DataSource type. See ConnectionDataSourceType |
| [getType](../../asposecells.api/externalconnection/#gettype)() | :deprecated: Use ExternalConnection.SourceType property instead. |
| [isDeleted](../../asposecells.api/externalconnection/#isdeleted)() | Indicates whether the associated workbook connection has been deleted. true if the connection has been deleted; otherwise, false. |
| [isNew](../../asposecells.api/externalconnection/#isnew)() | True if the connection has not been refreshed for the first time; otherwise, false. This state can happen when the user saves the file before a query has finished returning. |
| [setBackgroundRefresh](../../asposecells.api/externalconnection/#setbackgroundrefresh)(bool) | Indicates whether the connection can be refreshed in the background (asynchronously). true if preferred usage of the connection is to refresh asynchronously in the background; false if preferred usage of the connection is to refresh synchronously in the foreground. |
| [setCommand](#setcommand)(str) | The string containing the database command to pass to the data provider API that will interact with the external source in order to retrieve data |
| [setCommandType](#setcommandtype)(int) | Returns OLEDBCommandType type. See OLEDBCommandType |
| [setConnectionDescription](../../asposecells.api/externalconnection/#setconnectiondescription)(str) | Specifies the user description for this connection |
| [setConnectionString](#setconnectionstring)(str) | The connection information string is used to make contact with an OLE DB or ODBC data source. |
| [setCredentials](../../asposecells.api/externalconnection/#setcredentials)(int) | :deprecated: Use ExternalConnection.CredentialsMethodType property instead. |
| [setCredentialsMethodType](../../asposecells.api/externalconnection/#setcredentialsmethodtype)(int) | Specifies the authentication method to be used when establishing (or re-establishing) the connection. See CredentialsMethodType |
| [setDeleted](../../asposecells.api/externalconnection/#setdeleted)(bool) | Indicates whether the associated workbook connection has been deleted. true if the connection has been deleted; otherwise, false. |
| [setKeepAlive](../../asposecells.api/externalconnection/#setkeepalive)(bool) | True when the spreadsheet application should make efforts to keep the connection open. When false, the application should close the connection after retrieving the information. |
| [setName](../../asposecells.api/externalconnection/#setname)(str) | Specifies the name of the connection. Each connection must have a unique name. |
| [setNew](../../asposecells.api/externalconnection/#setnew)(bool) | True if the connection has not been refreshed for the first time; otherwise, false. This state can happen when the user saves the file before a query has finished returning. |
| [setOdcFile](../../asposecells.api/externalconnection/#setodcfile)(str) | Specifies the full path to external connection file from which this connection was created. If a connection fails during an attempt to refresh data, and reconnectionMethod=1, then the spreadsheet application will try again using information from the external connection file instead of the connection object embedded within the workbook. |
| [setOnlyUseConnectionFile](../../asposecells.api/externalconnection/#setonlyuseconnectionfile)(bool) | Indicates whether the spreadsheet application should always and only use the connection information in the external connection file indicated by the odcFile attribute when the connection is refreshed. If false, then the spreadsheet application should follow the procedure indicated by the reconnectionMethod attribute |
| [setReconnectionMethod](../../asposecells.api/externalconnection/#setreconnectionmethod)(int) | :deprecated: Use ExternalConnection.ReconnectionMethodType property instead. |
| [setReconnectionMethodType](../../asposecells.api/externalconnection/#setreconnectionmethodtype)(int) | Specifies what the spreadsheet application should do when a connection fails. The default value is ReConnectionMethodType.Required. See ReConnectionMethodType |
| [setRefreshInternal](../../asposecells.api/externalconnection/#setrefreshinternal)(int) | Specifies the number of minutes between automatic refreshes of the connection. |
| [setRefreshOnLoad](../../asposecells.api/externalconnection/#setrefreshonload)(bool) | True if this connection should be refreshed when opening the file; otherwise, false. |
| [setSSOId](../../asposecells.api/externalconnection/#setssoid)(str) | Identifier for Single Sign On (SSO) used for authentication between an intermediate spreadsheetML server and the external data source. |
| [setSaveData](../../asposecells.api/externalconnection/#setsavedata)(bool) | True if the external data fetched over the connection to populate a table is to be saved with the workbook; otherwise, false. |
| [setSavePassword](../../asposecells.api/externalconnection/#setsavepassword)(bool) | True if the password is to be saved as part of the connection string; otherwise, False. |
| [setSecondCommand](../../asposecells.api/externalconnection/#setsecondcommand)(str) | Specifies a second command text string that is persisted when PivotTable server-based page fields are in use. For ODBC connections, serverCommand is usually a broader query than command (no WHERE clause is present in the former). Based on these 2 commands(Command and ServerCommand), parameter UI can be populated and parameterized queries can be constructed |
| [setSourceFile](../../asposecells.api/externalconnection/#setsourcefile)(str) | Used when the external data source is file-based. When a connection to such a data source fails, the spreadsheet application attempts to connect directly to this file. May be expressed in URI or system-specific file path notation. |
| [setSourceType](../../asposecells.api/externalconnection/#setsourcetype)(int) | Sets the external connection DataSource type. See ConnectionDataSourceType |
| [setType](../../asposecells.api/externalconnection/#settype)(int) | :deprecated: Use ExternalConnection.SourceType property instead. |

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

Returns OLEDBCommandType type. See OLEDBCommandType

```python
def getCommandType(self) -> int
```

**Returns:** int

### getConnectionString() {#getconnectionstring}

The connection information string is used to make contact with an OLE DB or ODBC data source.

```python
def getConnectionString(self) -> str
```

**Returns:** str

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

Returns OLEDBCommandType type. See OLEDBCommandType

```python
def setCommandType(self, value : int) -> None
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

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

### See Also

* class [ExternalConnection](../externalconnection/)
* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)

