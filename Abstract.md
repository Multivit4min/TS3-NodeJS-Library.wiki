<a name="Abstract"></a>

## Abstract
Abstract Class

**Kind**: global class  

* [Abstract](#Abstract)
    * [new Abstract(parent, c)](#new_Abstract_new)
    * [.on(name, cb)](#Abstract+on)
    * [.removeAllListeners()](#Abstract+removeAllListeners)
    * [.filter(array, filter)](#Abstract+filter) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.getCache()](#Abstract+getCache) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.updateCache()](#Abstract+updateCache)
    * [.objectCopy(dst, src)](#Abstract+objectCopy) ⇒ <code>object</code>
    * [.getParent()](#Abstract+getParent) ⇒ <code>TeamSpeak3</code>
    * ["update_<property>"](#Abstract+event_update_<property>)
    * ["update"](#Abstract+event_update)

<a name="new_Abstract_new"></a>

### new Abstract(parent, c)
Creates a new Abstract Class


| Param | Type | Description |
| --- | --- | --- |
| parent | <code>object</code> | The Parent Object which is a TeamSpeak Instance |
| c | <code>object</code> | The Properties |

<a name="Abstract+on"></a>

### abstract.on(name, cb)
Subscribes to parent Events

**Kind**: instance method of [<code>Abstract</code>](#Abstract)  
**Version**: 1.0  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | The Event Name which should be subscribed to |
| cb | <code>function</code> | The Callback |

<a name="Abstract+removeAllListeners"></a>

### abstract.removeAllListeners()
Safely unsubscribes to all Events

**Kind**: instance method of [<code>Abstract</code>](#Abstract)  
**Version**: 1.0  
<a name="Abstract+filter"></a>

### abstract.filter(array, filter) ⇒ <code>Promise.&lt;object&gt;</code>
Filters an Object with given Option

**Kind**: instance method of [<code>Abstract</code>](#Abstract)  
**Returns**: <code>Promise.&lt;object&gt;</code> - Promise object  
**Version**: 1.0  

| Param | Type | Description |
| --- | --- | --- |
| array | <code>object</code> | The Object which should get filtered |
| filter | <code>object</code> | Filter Object |

<a name="Abstract+getCache"></a>

### abstract.getCache() ⇒ <code>Promise.&lt;object&gt;</code>
Returns the data from the last List Command

**Kind**: instance method of [<code>Abstract</code>](#Abstract)  
**Version**: 1.0  
<a name="Abstract+updateCache"></a>

### abstract.updateCache()
Sets the Data from the Last List Command

**Kind**: instance method of [<code>Abstract</code>](#Abstract)  
**Version**: 1.0  
<a name="Abstract+objectCopy"></a>

### abstract.objectCopy(dst, src) ⇒ <code>object</code>
Copies the the new values and keys from src to dst and returns the changes to dst

**Kind**: instance method of [<code>Abstract</code>](#Abstract)  
**Returns**: <code>object</code> - returns the updated values from src to dst  
**Version**: 1.7  

| Param | Type | Description |
| --- | --- | --- |
| dst | <code>object</code> | the object to copy the src object onto |
| src | <code>object</code> | the object with the new values |

<a name="Abstract+getParent"></a>

### abstract.getParent() ⇒ <code>TeamSpeak3</code>
Returns the Parent Class

**Kind**: instance method of [<code>Abstract</code>](#Abstract)  
**Version**: 1.0  
<a name="Abstract+event_update_<property>"></a>

### "update_<property>"
Single Property Change event

**Kind**: event emitted by [<code>Abstract</code>](#Abstract)  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| from | <code>any</code> | the old value |
| to | <code>any</code> | the new value |

<a name="Abstract+event_update"></a>

### "update"
Property Change event, will retrieve all changed properties in an array

**Kind**: event emitted by [<code>Abstract</code>](#Abstract)  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| change[].from | <code>any</code> | the old value |
| change[].to | <code>any</code> | the new value |

