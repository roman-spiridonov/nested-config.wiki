## Classes

<dl>
<dt><a href="#Config">Config</a></dt>
<dd></dd>
</dl>

## Functions

<dl>
<dt><a href="#mergeDeep">mergeDeep(target, ...source, [options])</a> ⇒ <code>object</code></dt>
<dd><p>Deep merge of nested objects (mutates 1st argument by default0.
Supports skipping of keys using skipFunc callback.</p>
</dd>
<dt><a href="#plainify">plainify(target, [condition])</a> ⇒ <code>object</code></dt>
<dd><p>Returns plain copy of an object, where each nested key is converted to &quot;deep.nested.key&quot;: value.</p>
</dd>
</dl>

<a name="Config"></a>

## Config
**Kind**: global class  

* [Config](#Config)
    * [new Config(config, defaults)](#new_Config_new)
    * [.add(config, defaults, [options])](#Config+add) ⇒ [<code>Config</code>](#Config)
    * [.getDefault(propStr)](#Config+getDefault) ⇒ <code>\*</code>
    * [.getPropRef(propStr, target)](#Config+getPropRef)

<a name="new_Config_new"></a>

### new Config(config, defaults)
Provides helper functions and meta descriptions for embedded configs.


| Param | Type | Description |
| --- | --- | --- |
| config | <code>object</code> | current configuration (leave empty {} if you want all current values to equal defaults) |
| defaults | <code>object</code> | default configuration |

<a name="Config+add"></a>

### config.add(config, defaults, [options]) ⇒ [<code>Config</code>](#Config)
Add more config options (overrides repeated ones).

**Kind**: instance method of [<code>Config</code>](#Config)  
**Returns**: [<code>Config</code>](#Config) - resulting config (reference to this)  

| Param | Type | Description |
| --- | --- | --- |
| config | <code>object</code> | current config values to add |
| defaults | <code>object</code> | default config values to add (leave empty {} if you do not want to change default values) |
| [options] | <code>object</code> |  |
| [options.arrayBehavior] | <code>number</code> | a flag identifying behavior of deep merge for arrays: 0 (default) - replace with copy, 1 - append (push), 2 - replace with link (will mutate source). |
| [options.skipFunc] | <code>function</code> | function that gets current target and source properties and returns true if this copy operation should be skipped. Note that target property can be undefined if it is a new property for target. |

<a name="Config+getDefault"></a>

### config.getDefault(propStr) ⇒ <code>\*</code>
Get the default value of a property in a format like "formula.output".

**Kind**: instance method of [<code>Config</code>](#Config)  
**Returns**: <code>\*</code> - value of the property or undefined  

| Param | Type | Description |
| --- | --- | --- |
| propStr | <code>string</code> | Reference to a property as a "." delimited string |

<a name="Config+getPropRef"></a>

### config.getPropRef(propStr, target)
Parse config property in a format like "formula.output" and return prop ref.

**Kind**: instance method of [<code>Config</code>](#Config)  

| Param | Type | Description |
| --- | --- | --- |
| propStr | <code>string</code> | Reference to a property as a "." delimited string |
| target | <code>Object</code> | Object to look at |

<a name="mergeDeep"></a>

## mergeDeep(target, ...source, [options]) ⇒ <code>object</code>
Deep merge of nested objects (mutates 1st argument by default0.
Supports skipping of keys using skipFunc callback.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| target | <code>object</code> |  |
| ...source | <code>object</code> | comma-separated objects |
| [options] | <code>object</code> |  |
| [options.arrayBehavior] | <code>number</code> | a flag identifying behavior of deep merge for arrays: 0 (default) - replace with copy, 1 - append (push), 2 - replace with link (will mutate source). |
| [options.skipFunc] | <code>function</code> | function that gets current target and source properties and returns true if this copy operation should be skipped. Note that target property can be undefined if it is a new property for target. |
| [options.mutate] | <code>boolean</code> | mutate target object? true (default) - yes, false - no, return a deep copy. |

<a name="plainify"></a>

## plainify(target, [condition]) ⇒ <code>object</code>
Returns plain copy of an object, where each nested key is converted to "deep.nested.key": value.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| target | <code>object</code> |  |
| [condition] | <code>function</code> | optional function that takes current key and returns true if key does not need to be plainified (false, otherwise). By default, all keys will be plainified. |

