## TeamSpeakServer ⇐ [<code>Abstract</code>](#Abstract)
Class representing a TeamSpeak Server

**Kind**: global class  
**Extends**: [<code>Abstract</code>](#Abstract)  

* [TeamSpeakServer](#TeamSpeakServer) ⇐ [<code>Abstract</code>](#Abstract)
    * [new TeamSpeakServer(parent, s)](#new_TeamSpeakServer_new)
    * [.use()](#TeamSpeakServer+use) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.getInfo()](#TeamSpeakServer+getInfo) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.del()](#TeamSpeakServer+del) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.start()](#TeamSpeakServer+start) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.stop()](#TeamSpeakServer+stop) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.on(name, cb)](#Abstract+on)
    * [.removeAllListeners()](#Abstract+removeAllListeners)
    * [.execute(Command, [Object], [Array])](#Abstract+execute) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.filter(array, filter)](#Abstract+filter) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.getCache()](#Abstract+getCache) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.updateCache()](#Abstract+updateCache)
    * [.getParent()](#Abstract+getParent) ⇒ [<code>TeamSpeak3</code>](#TeamSpeak3)

<a name="new_TeamSpeakServer_new"></a>

### new TeamSpeakServer(parent, s)
Creates a TeamSpeak Server


| Param | Type | Description |
| --- | --- | --- |
| parent | <code>object</code> | The Parent Object which is a TeamSpeak Instance |
| s | <code>object</code> | This holds Basic ServerGroup Data |
| s.virtualserver_id | <code>number</code> | The Server ID |

<a name="TeamSpeakServer+use"></a>

### teamSpeakServer.use() ⇒ <code>Promise.&lt;object&gt;</code>
Selects the Virtual Server

**Kind**: instance method of [<code>TeamSpeakServer</code>](#TeamSpeakServer)  
**Version**: 1.0  
<a name="TeamSpeakServer+getInfo"></a>

### teamSpeakServer.getInfo() ⇒ <code>Promise.&lt;object&gt;</code>
Gets basic Infos about the Server

**Kind**: instance method of [<code>TeamSpeakServer</code>](#TeamSpeakServer)  
**Async**:   
**Version**: 1.0  
<a name="TeamSpeakServer+del"></a>

### teamSpeakServer.del() ⇒ <code>Promise.&lt;object&gt;</code>
Deletes the Server.

**Kind**: instance method of [<code>TeamSpeakServer</code>](#TeamSpeakServer)  
**Async**:   
**Version**: 1.0  
<a name="TeamSpeakServer+start"></a>

### teamSpeakServer.start() ⇒ <code>Promise.&lt;object&gt;</code>
Starts the virtual server. Depending on your permissions, you're able to start either your own virtual server only or all virtual servers in the server instance.

**Kind**: instance method of [<code>TeamSpeakServer</code>](#TeamSpeakServer)  
**Async**:   
**Version**: 1.0  
<a name="TeamSpeakServer+stop"></a>

### teamSpeakServer.stop() ⇒ <code>Promise.&lt;object&gt;</code>
Stops the virtual server. Depending on your permissions, you're able to stop either your own virtual server only or all virtual servers in the server instance.

**Kind**: instance method of [<code>TeamSpeakServer</code>](#TeamSpeakServer)  
**Async**:   
**Version**: 1.0  
<a name="Abstract+on"></a>

### teamSpeakServer.on(name, cb)
Subscribes to parent Events

**Kind**: instance method of [<code>TeamSpeakServer</code>](#TeamSpeakServer)  
**Version**: 1.0  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | The Event Name which should be subscribed to |
| cb | <code>function</code> | The Callback |

<a name="Abstract+removeAllListeners"></a>

### teamSpeakServer.removeAllListeners()
Safely unsubscribes to all Events

**Kind**: instance method of [<code>TeamSpeakServer</code>](#TeamSpeakServer)  
**Version**: 1.0  
<a name="Abstract+execute"></a>

### teamSpeakServer.execute(Command, [Object], [Array]) ⇒ <code>Promise.&lt;object&gt;</code>
Sends a command to the TeamSpeak Server.

**Kind**: instance method of [<code>TeamSpeakServer</code>](#TeamSpeakServer)  
**Returns**: <code>Promise.&lt;object&gt;</code> - Promise object which returns the Information about the Query executed  
**Async**:   
**Version**: 1.0  

| Param | Type | Description |
| --- | --- | --- |
| Command | <code>string</code> | The Command which should get executed on the TeamSpeak Server |
| [Object] | <code>object</code> | Optional the Parameters |
| [Array] | <code>object</code> | Optional Flagwords |

<a name="Abstract+filter"></a>

### teamSpeakServer.filter(array, filter) ⇒ <code>Promise.&lt;object&gt;</code>
Filters an Object with given Option

**Kind**: instance method of [<code>TeamSpeakServer</code>](#TeamSpeakServer)  
**Returns**: <code>Promise.&lt;object&gt;</code> - Promise object  
**Async**:   
**Version**: 1.0  

| Param | Type | Description |
| --- | --- | --- |
| array | <code>object</code> | The Object which should get filtered |
| filter | <code>object</code> | Filter Object |

<a name="Abstract+getCache"></a>

### teamSpeakServer.getCache() ⇒ <code>Promise.&lt;object&gt;</code>
Returns the data from the last List Command

**Kind**: instance method of [<code>TeamSpeakServer</code>](#TeamSpeakServer)  
**Version**: 1.0  
<a name="Abstract+updateCache"></a>

### teamSpeakServer.updateCache()
Sets the Data from the Last List Command

**Kind**: instance method of [<code>TeamSpeakServer</code>](#TeamSpeakServer)  
**Version**: 1.0  
<a name="Abstract+getParent"></a>

### teamSpeakServer.getParent() ⇒ [<code>TeamSpeak3</code>](#TeamSpeak3)
Returns the Parent Class

**Kind**: instance method of [<code>TeamSpeakServer</code>](#TeamSpeakServer)  
**Version**: 1.0  
