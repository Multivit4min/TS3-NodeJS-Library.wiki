## TeamSpeakClient ⇐ [<code>Abstract</code>](#Abstract)
Class representing a TeamSpeak Client

**Kind**: global class  
**Extends**: [<code>Abstract</code>](#Abstract)  
**Emits**: [<code>move</code>](#TeamSpeakClient+event_move), [<code>textmessage</code>](#TeamSpeakClient+event_textmessage), [<code>clientdisconnect</code>](#TeamSpeakClient+event_clientdisconnect)  

* [TeamSpeakClient](#TeamSpeakClient) ⇐ [<code>Abstract</code>](#Abstract)
    * [new TeamSpeakClient(parent, c)](#new_TeamSpeakClient_new)
    * [.getDBID()](#TeamSpeakClient+getDBID) ⇒ <code>number</code>
    * [.getID()](#TeamSpeakClient+getID) ⇒ <code>number</code>
    * [.getUID()](#TeamSpeakClient+getUID) ⇒ <code>string</code>
    * [.isQuery()](#TeamSpeakClient+isQuery) ⇒ <code>boolean</code>
    * [.getURL()](#TeamSpeakClient+getURL) ⇒ <code>string</code>
    * [.getInfo()](#TeamSpeakClient+getInfo) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.getDBInfo()](#TeamSpeakClient+getDBInfo) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.kickFromServer(msg)](#TeamSpeakClient+kickFromServer) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.kickFromChannel(msg)](#TeamSpeakClient+kickFromChannel) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.move(cid, [cpw])](#TeamSpeakClient+move) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.serverGroupAdd(sgid)](#TeamSpeakClient+serverGroupAdd) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.serverGroupDel(sgid)](#TeamSpeakClient+serverGroupDel) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.poke(msg)](#TeamSpeakClient+poke) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.message(msg)](#TeamSpeakClient+message) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.permList([permsid])](#TeamSpeakClient+permList) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.addPerm(perm, value, [permsid], [skip], [negate])](#TeamSpeakClient+addPerm) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.delPerm(perm, [permsid])](#TeamSpeakClient+delPerm) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.getAvatar()](#TeamSpeakClient+getAvatar) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.getIcon()](#TeamSpeakClient+getIcon) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.getAvatarName()](#TeamSpeakClient+getAvatarName) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.getIconName()](#TeamSpeakClient+getIconName) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.on(name, cb)](#Abstract+on)
    * [.removeAllListeners()](#Abstract+removeAllListeners)
    * [.execute(Command, [Object], [Array], [Boolean])](#Abstract+execute) ⇒ <code>Promise.&lt;object&gt;</code>
    * [._commandCache(args)](#Abstract+_commandCache) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.filter(array, filter)](#Abstract+filter) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.getCache()](#Abstract+getCache) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.updateCache()](#Abstract+updateCache)
    * [.getParent()](#Abstract+getParent) ⇒ [<code>TeamSpeak3</code>](#TeamSpeak3)
    * ["move"](#TeamSpeakClient+event_move) ⇒ [<code>TeamSpeakChannel</code>](#TeamSpeakChannel)
    * ["textmessage"](#TeamSpeakClient+event_textmessage) ⇒ <code>string</code>
    * ["clientdisconnect"](#TeamSpeakClient+event_clientdisconnect)

<a name="new_TeamSpeakClient_new"></a>

### new TeamSpeakClient(parent, c)
Creates a TeamSpeak Client


| Param | Type | Description |
| --- | --- | --- |
| parent | <code>object</code> | The Parent Object which is a TeamSpeak Instance |
| c | <code>object</code> | This holds Basic Client Data received by the Client List Command |
| c.clid | <code>number</code> | The Client ID of the TeamSpeak Client |
| c.client_database_id | <code>number</code> | The Client Database ID |
| c.client_type | <code>number</code> | The Client Type (0 = Client, 1 = Query) |
| c.client_unique_identifier | <code>string</code> | The Client Unique ID |

<a name="TeamSpeakClient+getDBID"></a>

### teamSpeakClient.getDBID() ⇒ <code>number</code>
Returns the Database ID of the Client

**Kind**: instance method of [<code>TeamSpeakClient</code>](#TeamSpeakClient)  
**Returns**: <code>number</code> - Returns the Clients Database ID  
**Version**: 1.0  
<a name="TeamSpeakClient+getID"></a>

### teamSpeakClient.getID() ⇒ <code>number</code>
Returns the Client ID

**Kind**: instance method of [<code>TeamSpeakClient</code>](#TeamSpeakClient)  
**Returns**: <code>number</code> - Returns the Client ID  
**Version**: 1.0  
<a name="TeamSpeakClient+getUID"></a>

### teamSpeakClient.getUID() ⇒ <code>string</code>
Returns the Client Unique ID

**Kind**: instance method of [<code>TeamSpeakClient</code>](#TeamSpeakClient)  
**Returns**: <code>string</code> - Returns the Client UniqueID  
**Version**: 1.0  
<a name="TeamSpeakClient+isQuery"></a>

### teamSpeakClient.isQuery() ⇒ <code>boolean</code>
Evaluates if the Client is a Query Client or a normal Client

**Kind**: instance method of [<code>TeamSpeakClient</code>](#TeamSpeakClient)  
**Returns**: <code>boolean</code> - true when the Client is a Server Query Client  
**Version**: 1.0  
<a name="TeamSpeakClient+getURL"></a>

### teamSpeakClient.getURL() ⇒ <code>string</code>
Retrieves a displayable Client Link for the TeamSpeak Chat

**Kind**: instance method of [<code>TeamSpeakClient</code>](#TeamSpeakClient)  
**Returns**: <code>string</code> - returns the TeamSpeak Client URL as Link  
**Version**: 1.0  
<a name="TeamSpeakClient+getInfo"></a>

### teamSpeakClient.getInfo() ⇒ <code>Promise.&lt;object&gt;</code>
Returns General Info of the Client, requires the Client to be online

**Kind**: instance method of [<code>TeamSpeakClient</code>](#TeamSpeakClient)  
**Returns**: <code>Promise.&lt;object&gt;</code> - Promise with the Client Information  
**Async**:   
**Version**: 1.0  
<a name="TeamSpeakClient+getDBInfo"></a>

### teamSpeakClient.getDBInfo() ⇒ <code>Promise.&lt;object&gt;</code>
Returns the Clients Database Info

**Kind**: instance method of [<code>TeamSpeakClient</code>](#TeamSpeakClient)  
**Returns**: <code>Promise.&lt;object&gt;</code> - Returns the Client Database Info  
**Async**:   
**Version**: 1.0  
<a name="TeamSpeakClient+kickFromServer"></a>

### teamSpeakClient.kickFromServer(msg) ⇒ <code>Promise.&lt;object&gt;</code>
Kicks the Client from the Server

**Kind**: instance method of [<code>TeamSpeakClient</code>](#TeamSpeakClient)  
**Returns**: <code>Promise.&lt;object&gt;</code> - Promise Object  
**Async**:   
**Version**: 1.0  

| Param | Type | Description |
| --- | --- | --- |
| msg | <code>string</code> | The Message the Client should receive when getting kicked |

<a name="TeamSpeakClient+kickFromChannel"></a>

### teamSpeakClient.kickFromChannel(msg) ⇒ <code>Promise.&lt;object&gt;</code>
Kicks the Client from their currently joined Channel

**Kind**: instance method of [<code>TeamSpeakClient</code>](#TeamSpeakClient)  
**Returns**: <code>Promise.&lt;object&gt;</code> - Promise Object  
**Async**:   
**Version**: 1.0  

| Param | Type | Description |
| --- | --- | --- |
| msg | <code>string</code> | The Message the Client should receive when getting kicked (max 40 Chars) |

<a name="TeamSpeakClient+move"></a>

### teamSpeakClient.move(cid, [cpw]) ⇒ <code>Promise.&lt;object&gt;</code>
Moves the Client to a different Channel

**Kind**: instance method of [<code>TeamSpeakClient</code>](#TeamSpeakClient)  
**Returns**: <code>Promise.&lt;object&gt;</code> - Promise Object  
**Async**:   
**Version**: 1.0  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| cid | <code>number</code> |  | Channel ID in which the Client should get moved |
| [cpw] | <code>string</code> | <code>&quot;\&quot;\&quot;&quot;</code> | The Channel Password |

<a name="TeamSpeakClient+serverGroupAdd"></a>

### teamSpeakClient.serverGroupAdd(sgid) ⇒ <code>Promise.&lt;object&gt;</code>
Adds the client to the server group specified with sgid. Please note that a client cannot be added to default groups or template groups.

**Kind**: instance method of [<code>TeamSpeakClient</code>](#TeamSpeakClient)  
**Returns**: <code>Promise.&lt;object&gt;</code> - Promise Object  
**Async**:   
**Version**: 1.0  

| Param | Type | Description |
| --- | --- | --- |
| sgid | <code>string</code> | The Server Group ID which the Client should be added to |

<a name="TeamSpeakClient+serverGroupDel"></a>

### teamSpeakClient.serverGroupDel(sgid) ⇒ <code>Promise.&lt;object&gt;</code>
Removes the client from the server group specified with sgid.

**Kind**: instance method of [<code>TeamSpeakClient</code>](#TeamSpeakClient)  
**Returns**: <code>Promise.&lt;object&gt;</code> - Promise Object  
**Async**:   
**Version**: 1.0  

| Param | Type | Description |
| --- | --- | --- |
| sgid | <code>string</code> | The Server Group ID which the Client should be removed from |

<a name="TeamSpeakClient+poke"></a>

### teamSpeakClient.poke(msg) ⇒ <code>Promise.&lt;object&gt;</code>
Pokes the Client with a certain message

**Kind**: instance method of [<code>TeamSpeakClient</code>](#TeamSpeakClient)  
**Returns**: <code>Promise.&lt;object&gt;</code> - Promise Object  
**Async**:   
**Version**: 1.0  

| Param | Type | Description |
| --- | --- | --- |
| msg | <code>string</code> | The message the Client should receive |

<a name="TeamSpeakClient+message"></a>

### teamSpeakClient.message(msg) ⇒ <code>Promise.&lt;object&gt;</code>
Sends a textmessage to the Client

**Kind**: instance method of [<code>TeamSpeakClient</code>](#TeamSpeakClient)  
**Returns**: <code>Promise.&lt;object&gt;</code> - Promise Object  
**Async**:   
**Version**: 1.0  

| Param | Type | Description |
| --- | --- | --- |
| msg | <code>string</code> | The message the Client should receive |

<a name="TeamSpeakClient+permList"></a>

### teamSpeakClient.permList([permsid]) ⇒ <code>Promise.&lt;object&gt;</code>
Displays a list of permissions defined for a client

**Kind**: instance method of [<code>TeamSpeakClient</code>](#TeamSpeakClient)  
**Async**:   
**Version**: 1.0  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [permsid] | <code>boolean</code> | <code>false</code> | If the permsid option is set to true the output will contain the permission names. |

<a name="TeamSpeakClient+addPerm"></a>

### teamSpeakClient.addPerm(perm, value, [permsid], [skip], [negate]) ⇒ <code>Promise.&lt;object&gt;</code>
Adds a set of specified permissions to a client. Multiple permissions can be added by providing the three parameters of each permission. A permission can be specified by permid or permsid.

**Kind**: instance method of [<code>TeamSpeakClient</code>](#TeamSpeakClient)  
**Async**:   
**Version**: 1.0  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| perm | <code>string</code> \| <code>number</code> |  | The permid or permsid |
| value | <code>number</code> |  | Value of the Permission |
| [permsid] | <code>boolean</code> | <code>false</code> | Whether a permsid or permid should be used |
| [skip] | <code>number</code> | <code>0</code> | Whether the skip flag should be set |
| [negate] | <code>number</code> | <code>0</code> | Whether the negate flag should be set |

<a name="TeamSpeakClient+delPerm"></a>

### teamSpeakClient.delPerm(perm, [permsid]) ⇒ <code>Promise.&lt;object&gt;</code>
Removes a set of specified permissions from a client. Multiple permissions can be removed at once. A permission can be specified by permid or permsid

**Kind**: instance method of [<code>TeamSpeakClient</code>](#TeamSpeakClient)  
**Async**:   
**Version**: 1.0  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| perm | <code>string</code> \| <code>number</code> |  | The permid or permsid |
| [permsid] | <code>boolean</code> | <code>false</code> | Whether a permsid or permid should be used |

<a name="TeamSpeakClient+getAvatar"></a>

### teamSpeakClient.getAvatar() ⇒ <code>Promise.&lt;object&gt;</code>
Returns a Buffer with the Avatar of the User

**Kind**: instance method of [<code>TeamSpeakClient</code>](#TeamSpeakClient)  
**Returns**: <code>Promise.&lt;object&gt;</code> - Promise with the binary data of the avatar  
**Async**:   
**Version**: 1.0  
<a name="TeamSpeakClient+getIcon"></a>

### teamSpeakClient.getIcon() ⇒ <code>Promise.&lt;object&gt;</code>
Returns a Buffer with the Icon of the Client

**Kind**: instance method of [<code>TeamSpeakClient</code>](#TeamSpeakClient)  
**Returns**: <code>Promise.&lt;object&gt;</code> - Promise with the binary data of the Client Icon  
**Async**:   
**Version**: 1.0  
<a name="TeamSpeakClient+getAvatarName"></a>

### teamSpeakClient.getAvatarName() ⇒ <code>Promise.&lt;object&gt;</code>
Gets the Avatar Name of the Client

**Kind**: instance method of [<code>TeamSpeakClient</code>](#TeamSpeakClient)  
**Returns**: <code>Promise.&lt;object&gt;</code> - Avatar Name  
**Async**:   
**Version**: 1.0  
<a name="TeamSpeakClient+getIconName"></a>

### teamSpeakClient.getIconName() ⇒ <code>Promise.&lt;object&gt;</code>
Gets the Icon Name of the Client

**Kind**: instance method of [<code>TeamSpeakClient</code>](#TeamSpeakClient)  
**Async**:   
**Version**: 1.0  
<a name="Abstract+on"></a>

### teamSpeakClient.on(name, cb)
Subscribes to parent Events

**Kind**: instance method of [<code>TeamSpeakClient</code>](#TeamSpeakClient)  
**Version**: 1.0  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | The Event Name which should be subscribed to |
| cb | <code>function</code> | The Callback |

<a name="Abstract+removeAllListeners"></a>

### teamSpeakClient.removeAllListeners()
Safely unsubscribes to all Events

**Kind**: instance method of [<code>TeamSpeakClient</code>](#TeamSpeakClient)  
**Version**: 1.0  
<a name="Abstract+execute"></a>

### teamSpeakClient.execute(Command, [Object], [Array]) ⇒ <code>Promise.&lt;object&gt;</code>
Sends a command to the TeamSpeak Server.

**Kind**: instance method of [<code>TeamSpeakClient</code>](#TeamSpeakClient)  
**Returns**: <code>Promise.&lt;object&gt;</code> - Promise object which returns the Information about the Query executed  
**Async**:   
**Version**: 1.0  

| Param | Type | Description |
| --- | --- | --- |
| Command | <code>string</code> | The Command which should get executed on the TeamSpeak Server |
| [Object] | <code>object</code> | Optional the Parameters |
| [Array] | <code>object</code> | Optional Flagwords |

<a name="Abstract+filter"></a>

### teamSpeakClient.filter(array, filter) ⇒ <code>Promise.&lt;object&gt;</code>
Filters an Object with given Option

**Kind**: instance method of [<code>TeamSpeakClient</code>](#TeamSpeakClient)  
**Returns**: <code>Promise.&lt;object&gt;</code> - Promise object  
**Async**:   
**Version**: 1.0  

| Param | Type | Description |
| --- | --- | --- |
| array | <code>object</code> | The Object which should get filtered |
| filter | <code>object</code> | Filter Object |

<a name="Abstract+getCache"></a>

### teamSpeakClient.getCache() ⇒ <code>Promise.&lt;object&gt;</code>
Returns the data from the last List Command

**Kind**: instance method of [<code>TeamSpeakClient</code>](#TeamSpeakClient)  
**Version**: 1.0  
<a name="Abstract+updateCache"></a>

### teamSpeakClient.updateCache()
Sets the Data from the Last List Command

**Kind**: instance method of [<code>TeamSpeakClient</code>](#TeamSpeakClient)  
**Version**: 1.0  
<a name="Abstract+getParent"></a>

### teamSpeakClient.getParent() ⇒ [<code>TeamSpeak3</code>](#TeamSpeak3)
Returns the Parent Class

**Kind**: instance method of [<code>TeamSpeakClient</code>](#TeamSpeakClient)  
**Version**: 1.0  
<a name="TeamSpeakClient+event_move"></a>

### "move" ⇒ [<code>TeamSpeakChannel</code>](#TeamSpeakChannel)
Move event

**Kind**: event emitted by [<code>TeamSpeakClient</code>](#TeamSpeakClient)  
**Returns**: [<code>TeamSpeakChannel</code>](#TeamSpeakChannel) - The Channel where the Client moved to  
<a name="TeamSpeakClient+event_textmessage"></a>

### "textmessage" ⇒ <code>string</code>
Textmessage event

**Kind**: event emitted by [<code>TeamSpeakClient</code>](#TeamSpeakClient)  
**Returns**: <code>string</code> - The Message which has been sent  
<a name="TeamSpeakClient+event_clientdisconnect"></a>

### "clientdisconnect"
Client Disconnect Event

**Kind**: event emitted by [<code>TeamSpeakClient</code>](#TeamSpeakClient)  
