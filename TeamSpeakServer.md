<a name="TeamSpeakServer"></a>

## TeamSpeakServer ⇐ <code>Abstract</code>
Class representing a TeamSpeak Server

**Kind**: global class  
**Extends**: <code>Abstract</code>  

* [TeamSpeakServer](#TeamSpeakServer) ⇐ <code>Abstract</code>
    * [new TeamSpeakServer(parent, s)](#new_TeamSpeakServer_new)
    * [.use()](#TeamSpeakServer+use) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.getInfo()](#TeamSpeakServer+getInfo) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.del()](#TeamSpeakServer+del) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.start()](#TeamSpeakServer+start) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.stop([msg])](#TeamSpeakServer+stop) ⇒ <code>Promise.&lt;object&gt;</code>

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

### teamSpeakServer.stop([msg]) ⇒ <code>Promise.&lt;object&gt;</code>
Stops the virtual server. Depending on your permissions, you're able to stop either your own virtual server only or all virtual servers in the server instance.

**Kind**: instance method of [<code>TeamSpeakServer</code>](#TeamSpeakServer)  
**Async**:   
**Version**: 1.0  

| Param | Type | Description |
| --- | --- | --- |
| [msg] | <code>string</code> | Specifies a text message that is sent to the clients before the client disconnects (requires TeamSpeak Server 3.2.0 or newer). |

