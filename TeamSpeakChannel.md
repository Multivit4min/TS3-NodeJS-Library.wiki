## TeamSpeakChannel ⇐ [<code>Abstract</code>](#Abstract)
Class representing a TeamSpeak Channel

**Kind**: global class  
**Extends**: [<code>Abstract</code>](#Abstract)  

* [TeamSpeakChannel](#TeamSpeakChannel) ⇐ [<code>Abstract</code>](#Abstract)
    * [new TeamSpeakChannel(parent, c)](#new_TeamSpeakChannel_new)
    * [.getInfo()](#TeamSpeakChannel+getInfo) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.move(cpid, [order])](#TeamSpeakChannel+move) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.del(force)](#TeamSpeakChannel+del) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.edit(properties)](#TeamSpeakChannel+edit) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.permList(permsid)](#TeamSpeakChannel+permList) ⇒ <code>Promise.&lt;Array.&lt;object&gt;&gt;</code>
    * [.setPerm(perm, value, sid)](#TeamSpeakChannel+setPerm) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.delPerm(perm, sid)](#TeamSpeakChannel+delPerm) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.getClients(filter)](#TeamSpeakChannel+getClients) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.getIcon()](#TeamSpeakChannel+getIcon) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.getIconName()](#TeamSpeakChannel+getIconName) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.on(name, cb)](#Abstract+on)
    * [.removeAllListeners()](#Abstract+removeAllListeners)
    * [.execute(Command, [Object], [Array])](#Abstract+execute) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.filter(array, filter)](#Abstract+filter) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.getCache()](#Abstract+getCache) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.updateCache()](#Abstract+updateCache)
    * [.getParent()](#Abstract+getParent) ⇒ [<code>TeamSpeak3</code>](#TeamSpeak3)

<a name="new_TeamSpeakChannel_new"></a>

### new TeamSpeakChannel(parent, c)
Creates a TeamSpeak Channel


| Param | Type | Description |
| --- | --- | --- |
| parent | <code>object</code> | The Parent Object which is a TeamSpeak Instance |
| c | <code>object</code> | This holds Basic Channel Data received by the Channel List Command |
| c.cid | <code>number</code> | The Channel ID |

<a name="TeamSpeakChannel+getInfo"></a>

### teamSpeakChannel.getInfo() ⇒ <code>Promise.&lt;object&gt;</code>
Displays detailed configuration information about a channel including ID, topic, description, etc.

**Kind**: instance method of [<code>TeamSpeakChannel</code>](#TeamSpeakChannel)  
**Async**:   
**Version**: 1.0  
<a name="TeamSpeakChannel+move"></a>

### teamSpeakChannel.move(cpid, [order]) ⇒ <code>Promise.&lt;object&gt;</code>
Moves a channel to a new parent channel with the ID cpid. If order is specified, the channel will be sorted right under the channel with the specified ID. If order is set to 0, the channel will be sorted right below the new parent.

**Kind**: instance method of [<code>TeamSpeakChannel</code>](#TeamSpeakChannel)  
**Async**:   
**Version**: 1.0  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| cpid | <code>number</code> |  | Channel Parent ID |
| [order] | <code>number</code> | <code>0</code> | Channel Sort Order |

<a name="TeamSpeakChannel+del"></a>

### teamSpeakChannel.del(force) ⇒ <code>Promise.&lt;object&gt;</code>
Deletes an existing channel by ID. If force is set to 1, the channel will be deleted even if there are clients within. The clients will be kicked to the default channel with an appropriate reason message.

**Kind**: instance method of [<code>TeamSpeakChannel</code>](#TeamSpeakChannel)  
**Async**:   
**Version**: 1.0  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| force | <code>number</code> | <code>0</code> | If set to 1 the Channel will be deleted even when Clients are in it |

<a name="TeamSpeakChannel+edit"></a>

### teamSpeakChannel.edit(properties) ⇒ <code>Promise.&lt;object&gt;</code>
Changes a channels configuration using given properties. Note that this command accepts multiple properties which means that you're able to change all settings of the channel specified with cid at once.

**Kind**: instance method of [<code>TeamSpeakChannel</code>](#TeamSpeakChannel)  
**Async**:   
**Version**: 1.0  

| Param | Type | Description |
| --- | --- | --- |
| properties | <code>number</code> | The Properties of the Channel which should get changed |

<a name="TeamSpeakChannel+permList"></a>

### teamSpeakChannel.permList(permsid) ⇒ <code>Promise.&lt;Array.&lt;object&gt;&gt;</code>
Displays a list of permissions defined for a channel.

**Kind**: instance method of [<code>TeamSpeakChannel</code>](#TeamSpeakChannel)  
**Async**:   
**Version**: 1.0  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| permsid | <code>boolean</code> | <code>false</code> | Whether the Perm SID should be displayed aswell |

<a name="TeamSpeakChannel+setPerm"></a>

### teamSpeakChannel.setPerm(perm, value, sid) ⇒ <code>Promise.&lt;object&gt;</code>
Adds a set of specified permissions to a channel. Multiple permissions can be added by providing the two parameters of each permission. A permission can be specified by permid or permsid.

**Kind**: instance method of [<code>TeamSpeakChannel</code>](#TeamSpeakChannel)  
**Async**:   
**Version**: 1.0  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| perm | <code>string</code> \| <code>number</code> |  | The permid or permsid |
| value | <code>number</code> |  | The Value which should be set |
| sid | <code>boolean</code> | <code>false</code> | If the given Perm is a permsid |

<a name="TeamSpeakChannel+delPerm"></a>

### teamSpeakChannel.delPerm(perm, sid) ⇒ <code>Promise.&lt;object&gt;</code>
Removes a set of specified permissions from a channel. Multiple permissions can be removed at once. A permission can be specified by permid or permsid.

**Kind**: instance method of [<code>TeamSpeakChannel</code>](#TeamSpeakChannel)  
**Async**:   
**Version**: 1.0  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| perm | <code>string</code> \| <code>number</code> |  | The permid or permsid |
| sid | <code>boolean</code> | <code>false</code> | If the given Perm is a permsid |

<a name="TeamSpeakChannel+getClients"></a>

### teamSpeakChannel.getClients(filter) ⇒ <code>Promise.&lt;object&gt;</code>
Gets a List of Clients in the current Channel

**Kind**: instance method of [<code>TeamSpeakChannel</code>](#TeamSpeakChannel)  
**Async**:   
**Version**: 1.0  

| Param | Type | Description |
| --- | --- | --- |
| filter | <code>object</code> | The Filter Object |

<a name="TeamSpeakChannel+getIcon"></a>

### teamSpeakChannel.getIcon() ⇒ <code>Promise.&lt;object&gt;</code>
Returns a Buffer with the Icon of the Channel

**Kind**: instance method of [<code>TeamSpeakChannel</code>](#TeamSpeakChannel)  
**Returns**: <code>Promise.&lt;object&gt;</code> - Promise with the binary data of the Channel Icon  
**Async**:   
**Version**: 1.0  
<a name="TeamSpeakChannel+getIconName"></a>

### teamSpeakChannel.getIconName() ⇒ <code>Promise.&lt;object&gt;</code>
Gets the Icon Name of the Channel

**Kind**: instance method of [<code>TeamSpeakChannel</code>](#TeamSpeakChannel)  
**Async**:   
**Version**: 1.0  
<a name="Abstract+on"></a>

### teamSpeakChannel.on(name, cb)
Subscribes to parent Events

**Kind**: instance method of [<code>TeamSpeakChannel</code>](#TeamSpeakChannel)  
**Version**: 1.0  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | The Event Name which should be subscribed to |
| cb | <code>function</code> | The Callback |

<a name="Abstract+removeAllListeners"></a>

### teamSpeakChannel.removeAllListeners()
Safely unsubscribes to all Events

**Kind**: instance method of [<code>TeamSpeakChannel</code>](#TeamSpeakChannel)  
**Version**: 1.0  
<a name="Abstract+execute"></a>

### teamSpeakChannel.execute(Command, [Object], [Array]) ⇒ <code>Promise.&lt;object&gt;</code>
Sends a command to the TeamSpeak Server.

**Kind**: instance method of [<code>TeamSpeakChannel</code>](#TeamSpeakChannel)  
**Returns**: <code>Promise.&lt;object&gt;</code> - Promise object which returns the Information about the Query executed  
**Async**:   
**Version**: 1.0  

| Param | Type | Description |
| --- | --- | --- |
| Command | <code>string</code> | The Command which should get executed on the TeamSpeak Server |
| [Object] | <code>object</code> | Optional the Parameters |
| [Array] | <code>object</code> | Optional Flagwords |

<a name="Abstract+filter"></a>

### teamSpeakChannel.filter(array, filter) ⇒ <code>Promise.&lt;object&gt;</code>
Filters an Object with given Option

**Kind**: instance method of [<code>TeamSpeakChannel</code>](#TeamSpeakChannel)  
**Returns**: <code>Promise.&lt;object&gt;</code> - Promise object  
**Async**:   
**Version**: 1.0  

| Param | Type | Description |
| --- | --- | --- |
| array | <code>object</code> | The Object which should get filtered |
| filter | <code>object</code> | Filter Object |

<a name="Abstract+getCache"></a>

### teamSpeakChannel.getCache() ⇒ <code>Promise.&lt;object&gt;</code>
Returns the data from the last List Command

**Kind**: instance method of [<code>TeamSpeakChannel</code>](#TeamSpeakChannel)  
**Version**: 1.0  
<a name="Abstract+updateCache"></a>

### teamSpeakChannel.updateCache()
Sets the Data from the Last List Command

**Kind**: instance method of [<code>TeamSpeakChannel</code>](#TeamSpeakChannel)  
**Version**: 1.0  
<a name="Abstract+getParent"></a>

### teamSpeakChannel.getParent() ⇒ [<code>TeamSpeak3</code>](#TeamSpeak3)
Returns the Parent Class

**Kind**: instance method of [<code>TeamSpeakChannel</code>](#TeamSpeakChannel)  
**Version**: 1.0  
