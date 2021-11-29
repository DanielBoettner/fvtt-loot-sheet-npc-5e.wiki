LootSheetNPC5e comes with a permission system that allows observers to interact with the sheet.

There are two relevant Permissions for *LootSheetNPC5e*.
| **Permission** | **Description** |
| -------------- | --------------- | 
| observer | Minimum permissions need for **players** to interact with the sheet.|
| owner | Grant full control to a sheets token (edit inventory, move, speak as) |

To allow players to **loot** or **buy** items from a sheet the players need at least **observer** permissions.

# Permissions via [API](https://github.com/DanielBoettner/fvtt-loot-sheet-npc-5e/blob/Refactor-BugBear/modules/API.js)

### Get permissions
Get the tokens current permissions

```js
const API =  game.modules.get("lootsheetnpc5e").public.API; // get the LootSheetNPC5e public API
API.getLootPermissionForPlayers(token); //  Return the players current permissions or the sheets default permissions
```
Get a tokens current permission for a list of players
```js
const API =  game.modules.get("lootsheetnpc5e").public.API; // get the LootSheetNPC5e public API
/** 
* Get all players 
* The api defaults to this anyway, can be omitted
**/
const players = game.users.filter((user) => {
 return (user.role == 'player' || user.role == 'trusted' );
}); 

// The api defaults to all players anyway
API.getPermissionForPlayers(token,players); //  Return the players current permissions or the sheets default permissions
```
### Set observable Permissions 

```js
const API =  game.modules.get("lootsheetnpc5e").public.API, // get the LootSheetNPC5e public API
      token = canvas.tokens.controlled[0]; //get first selected token



API.makeObservable(token,players);

```

## Convert a single token to a lootable token/sheet

### Type: Loot
```js
//get the LootSheetNPC5e public API
const API =  game.modules.get("lootsheetnpc5e").public.API,
    tokenOptions = {token: canvas.token.controlled[0], type: 'loot'}; // with currently selected token

API.convertToken(tokenOptions);
```
### Type: Merchant (Shopkeeper)
```js
//get the LootSheetNPC5e public API
const API =  game.modules.get("lootsheetnpc5e").public.API,
    tokenOptions = {token: canvas.token.controlled[0], type: 'merchant'}; // with currently selected token

API.convertToken(tokenOptions);
```

## Convert an array of tokens to a lootable token/sheet
### Type: Loot
```js
//get the LootSheetNPC5e public API
const API =  game.modules.get("lootsheetnpc5e").public.API; // with currently selected token
API.convertTokens(canvas.tokens.controlled, 'loot');
```

### Type: Merchant (Shopkeeper)
```js
const API =  game.modules.get("lootsheetnpc5e").public.API; // with currently selected token
API.convertTokens(canvas.tokens.controlled, 'merchant');
```

# Permissions via Macros
You can find Macros making use of all the following Examples in the macro compendium shipped with the module.

