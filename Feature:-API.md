# PC Actor API

The PC Actor API was added in v6 and provides programmatic access to PC actor functions that are normally accessed through the graphical interface in Foundry VTT.

## Overview

The API is available exclusively for PC actors (`actor.type === "PC"`). Access the API through the `actor.api` property:

```javascript
const actor = game.actors.get("actor-id");
if (actor.api) {
    // Use the API
    await actor.api.rollAttribute("strength");
}
```

## Attributes

Several API methods require an attribute key. The available values depend on your World of Darkness attribute setting:

- **World of Darkness v20:** `strength`, `dexterity`, `stamina`, `charisma`, `manipulation`, `appearance`, `perception`, `intelligence`, `wits`
- **World of Darkness v5:** `strength`, `dexterity`, `stamina`, `charisma`, `manipulation`, `composure`, `intelligence`, `wits`, `resolve`

## Abilities

Several API methods require an ability ID. To find this ID, open any ability for editing on a PC Actor sheet and check its `id` value.

You can also pass the ability item's `item._id`, though those are unique to each actor sheet.

## Advantages

To find the ID of an advantage you want to roll, open the advantage for editing on a PC Actor sheet under the **Settings** tab (Stats). You can also use the item's `item._id`.

## Available Methods

### Core Roll Methods

#### `rollAttribute(attributeKey, options)`

Rolls an attribute and returns the number of successes.

**Parameters:**
- `attributeKey` (string, required) - The attribute key to roll.
- `options` (object, optional)
  - `difficulty` (number, default: `6`) - Difficulty level (must be a positive integer).
  - `useWillpower` (boolean, default: `false`) - Whether to use Willpower.
  - `bonus` (number, default: `0`) - Additional bonus dice.

**Returns:** `Promise<number>` - Number of successes.

```javascript
const actor = game.actors.get(actorId);
const successes = await actor.api.rollAttribute("perception", {
    difficulty: 7,
    useWillpower: true
});
```

#### `rollAbility(abilityId, attributeKey, options)`

Rolls an ability and returns the number of successes.

**Parameters:**
- `abilityId` (string, required) - The ability `system.id` or item `_id`.
- `attributeKey` (string | null, optional) - Optional attribute key to combine with (`null` = no attribute).
- `options` (object, optional)
  - `difficulty` (number, default: `6`) - Difficulty level (must be a positive integer).
  - `useWillpower` (boolean, default: `false`) - Whether to use Willpower.
  - `bonus` (number, default: `0`) - Additional bonus dice.

**Returns:** `Promise<number>` - Number of successes.

```javascript
const actor = game.actors.get(actorId);

// Ability with attribute
const successes = await actor.api.rollAbility("athletics", "dexterity", { difficulty: 6 });

// Ability without attribute
const abilityOnly = await actor.api.rollAbility("athletics");
```

#### `rollAdvantage(advantageId, options)`

Rolls an advantage and returns the number of successes.

**Parameters:**
- `advantageId` (string, required) - The advantage `system.id` or item `_id`.
- `options` (object, optional)
  - `difficulty` (number, default: `6`) - Difficulty level (must be a positive integer).
  - `useWillpower` (boolean, default: `false`) - Whether to use Willpower.
  - `bonus` (number, default: `0`) - Additional bonus dice.

**Returns:** `Promise<number|false>` - Number of successes, or `false` if `advantage.system.settings.useroll === false`.

```javascript
const actor = game.actors.get(actorId);
const successes = await actor.api.rollAdvantage("willpower");
```

### Actor Item Usage Methods

#### `useFeature(featureId)`

Uses a rollable feature (background, merit, flaw, etc.), opening a dialog for rolling.

**Parameters:**
- `featureId` (string, required) - The feature item `_id`.

**Returns:** `Promise<boolean>` - `true` if the dialog opened, `false` if `feature.system.isrollable === false`.

```javascript
const actor = game.actors.get(actorId);
const itemId = await actor.api.getItemId("Super trait");
await actor.api.useFeature(itemId);
```

#### `useCombatItem(itemId, options)`

Uses a combat weapon (melee or ranged), opening a dialog for rolling.

**Parameters:**
- `itemId` (string, required) - The weapon item `_id`.
- `options` (object, optional)
  - `action` (string, default: `"attack"`) - Action type: `"attack"` or `"damage"`.

**Returns:** `Promise<boolean>` - `true` if the dialog opened.

```javascript
const actor = game.actors.get(actorId);
const itemId = await actor.api.getItemId("Sword");

// Attack with weapon (default)
await actor.api.useCombatItem(itemId, { action: "attack" });

// Damage roll
await actor.api.useCombatItem(itemId, { action: "damage" });
```

#### `usePower(powerId)`

Uses a power or rote, opening a dialog for rolling.

**Parameters:**
- `powerId` (string, required) - The power or rote item `_id`.

**Returns:** `Promise<Object>` - Status object indicating the dialog was opened:

```javascript
{
    success: boolean,
    dialogOpened: boolean,
    powerId: string,
    powerName: string,
    powerType: string
}
```

**Notes:**
- Accepts both `Power` and `Rote` items.
- `Rote` items open `DialogAreteCasting` instead of `DialogPower`.

```javascript
const actor = game.actors.get(actorId);
const itemId = await actor.api.getItemId("Persuasion");
await actor.api.usePower(itemId);
```

### Utility Methods

#### `getItemId(itemName)`

Gets an item `_id` by searching for items with a matching name on the actor.

**Parameters:**
- `itemName` (string, required) - The item name to search for (case-sensitive, exact match).

**Returns:** `Promise<string|false>` - Item `_id` if exactly one item is found; `false` if no items or multiple items match.

```javascript
// Safe pattern: check first
const itemId = await actor.api.getItemId("Sword");
if (itemId) {
    await actor.api.useCombatItem(itemId, { action: "attack" });
}
```

> **Note:** If `getItemId` returns `false`, passing it directly to another API call will throw an error. Check the result first.

#### `getAbility(abilityId)`

Returns an Ability item from the actor by its `system.id` or item `_id`.

**Parameters:**
- `abilityId` (string, required) - The ability `system.id` (e.g. `"athletics"`) or item `_id`.

**Returns:** `Item | false` - The Ability item if found, otherwise `false`.

```javascript
const athletics = actor.api.getAbility("athletics");
```

#### `getAdvantage(advantageId)`

Returns an Advantage item from the actor by its `system.id` (case-insensitive) or item `_id`.

**Parameters:**
- `advantageId` (string, required) - The advantage `system.id` (e.g. `"willpower"`, `"rage"`, `"arete"`) or item `_id`.

**Returns:** `Item | false` - The Advantage item if found, otherwise `false`.

```javascript
const willpower = actor.api.getAdvantage("willpower");
```

#### `modifyHealth(damageType, amount, options)`

Modifies an actor's health (damage levels).

**Parameters:**
- `damageType` (string, required) - Type of damage: `"bashing"`, `"lethal"`, or `"aggravated"`.
- `amount` (number, required) - Number of health levels to add (or heal when `heal: true`).
- `options` (object, optional)
  - `heal` (boolean, default: `false`) - If `true`, heals (removes) damage instead of adding it.

**Returns:** `Promise<Object>` - Updated health data:

```javascript
{
    bashing: number,
    lethal: number,
    aggravated: number,
    woundlevel: string,
    woundpenalty: number
}
```

```javascript
// Add 2 bashing damage
const health = await actor.api.modifyHealth("bashing", 2);

// Heal 1 lethal damage
await actor.api.modifyHealth("lethal", 1, { heal: true });
```

## Error Handling

All API methods validate:
- That the actor is of type `"PC"`
- That required parameters are provided
- That items, attributes, or powers exist and are visible
- That values are of the correct type

Invalid calls throw an `Error` with a descriptive message.

### Console Warnings

Some methods return `false` instead of throwing an error and log a warning to the console:
- `rollAdvantage`: Warns when `advantage.system.settings.useroll === false`
- `useFeature`: Warns when `feature.system.isrollable === false`
- `getItemId`: Warns when no items or multiple items match the name

```text
WoDAPI | rollAdvantage - Advantage 'Willpower' (abc123) cannot be rolled (useroll === false)
WoDAPI | useFeature - Feature 'Resources' (def456) cannot be rolled (isrollable === false)
WoDAPI | getItemId - More than one item with name 'Warhammer' found (2 items). Need to use precise item._id
WoDAPI | getItemId - No item found with name 'Sword' on actor 'John Doe'
```

## Common Patterns

### Finding Items by Name

```javascript
const itemId = await actor.api.getItemId("Sword");
if (itemId) {
    await actor.api.useCombatItem(itemId, { action: "attack" });
}
```

### Rolling with Custom Difficulty

```javascript
await actor.api.rollAttribute("strength", { difficulty: 8 });
await actor.api.rollAbility("brawl", "dexterity", { difficulty: 7 });
```

### Checking if an Item Can Be Rolled

```javascript
const result = await actor.api.rollAdvantage("willpower");
if (result === false) {
    console.log("Cannot roll this advantage");
}

const status = await actor.api.useFeature(featureId);
if (status === false) {
    console.log("Cannot roll this feature");
}
```

## Limitations

- **PC Actors Only:** The API is only available for PC actors (`actor.type === "PC"`).
- **Dialog Methods:** Methods that open dialogs (`useFeature`, `useCombatItem`, `usePower`) require user interaction and display results in chat rather than returning roll results.
- **Item Names:** `getItemId` performs exact, case-sensitive name matching.
- **Weapons Only:** `useCombatItem` only supports weapons, not armor.

## Health Data Paths

- **PC Actor:** `actor.system.health.damage` (`bashing`, `lethal`, `aggravated`, `woundlevel`, `woundpenalty`)
- **Legacy Actors:** `actor.system.traits.health.totalhealthlevels.max` (max) and `actor.system.traits.health.totalhealthlevels.value` (current)