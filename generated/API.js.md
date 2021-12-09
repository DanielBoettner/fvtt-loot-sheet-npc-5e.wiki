## Modules

<dl>
<dt><a href="#lootsheetnpc5e.module_API">API</a></dt>
<dd><p>The lootsheet API</p>
</dd>
<dt><a href="#lootsheetnpc5e.API.module_convertToken">convertToken</a></dt>
<dd></dd>
<dt><a href="#lootsheetnpc5e.API.module_convertTokens">convertTokens</a> ⇒ <code>object</code></dt>
<dd><p>Convert a stack of Tokens to a given type, apply modifiers if given</p>
</dd>
<dt><a href="#lootsheetnpc5e.API.module_makeObservable">makeObservable</a> ⇒ <code>object</code></dt>
<dd></dd>
<dt><a href="#lootsheetnpc5e.API.module_getPermissionForPlayers">getPermissionForPlayers</a> ⇒ <code>object</code></dt>
<dd><p>Return the player(s) current permissions or the tokens default permissions</p>
</dd>
</dl>

<a name="lootsheetnpc5e.module_API"></a>

## API
The lootsheet API

**Title**: Lootsheet NPC 5e API  
**Version**: 1.0.0  
<a name="lootsheetnpc5e.API.module_convertToken"></a>

## convertToken
**Title**: Converts the provided token to a lootable sheet  
**Note**: titleAdapted from dfreds pocketChange Module
Originally adappted from the convert-to-lootable.js by @unsoluble, @Akaito, @honeybadger, @kekilla, and @cole.  

| Param | Type | Description |
| --- | --- | --- |
| options | <code>object</code> |  |
| token | <code>Token5e</code> | the token to convert |
| type | <code>string</code> | Type of Lootsheet |
| options.chanceOfDamagedItems | <code>number</code> | (optional) the chance an item is considered damaged from 0 to 1. Uses the setting if undefined |
| options.damagedItemsMultiplier | <code>number</code> | (optional) the amount to reduce the value of a damaged item by. Uses the setting if undefined |
| options.removeDamagedItems | <code>boolean</code> | (optional) if true, removes items that are damaged of common rarity |

<a name="lootsheetnpc5e.API.module_convertTokens"></a>

## convertTokens ⇒ <code>object</code>
Convert a stack of Tokens to a given type, apply modifiers if given

**Title**: convertTokens()  

| Param | Type | Description |
| --- | --- | --- |
| tokens | <code>Array.&lt;Token5e&gt;</code> | Array of ActorTokens |
| type | <code>string</code> | Type of sheet (loot|merchant) |
| options | <code>object</code> |  |

<a name="lootsheetnpc5e.API.module_makeObservable"></a>

## makeObservable ⇒ <code>object</code>
**Returns**: <code>object</code> - API response object  

| Param | Type | Description |
| --- | --- | --- |
| tokens | <code>Token</code> \| <code>Array.&lt;Token&gt;</code> | A a selection tokens or null (defaults to all controlled tokens) |
| players | <code>Array.&lt;User&gt;</code> \| <code>null</code> | Optional array with users to update (defaults to all) |

<a name="lootsheetnpc5e.API.module_getPermissionForPlayers"></a>

## getPermissionForPlayers ⇒ <code>object</code>
Return the player(s) current permissions or the tokens default permissions

**Returns**: <code>object</code> - permissions Array of an permission enum values or a single permission  

| Param | Type | Description |
| --- | --- | --- |
| token | <code>Token</code> | token or null (defaults to all controlled tokens) |
| players | <code>Array.&lt;User&gt;</code> \| <code>null</code> | Optional array with users to update (defaults to all) |

