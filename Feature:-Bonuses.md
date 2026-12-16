# Feature: Bonuses

## Bonus types

There are several types of bonuses in the system that can be used in most powers and abilities. Bonuses stack with each other, with a few exceptions noted below (**Fixed attribute value** and **Movement bonus**).

<img src="https://github.com/user-attachments/assets/60d38054-edba-4567-8e7f-e1a2de1c7fbe" width="200px" />

See below for details on each of them. The bonus types are grouped here the same way as in the **Type** dropdown: Attributes, Abilities, Combat and Other.

There are three ways to add a bonus to a sheet:

- Create a **Bonus** item in the world and drag it to the sheet. It then appears in the **Effects** tab.
- Create one or more bonuses while editing a feature, trait, power or aspect. Those bonuses are activated and deactivated together with the item.
- Add an **Attack bonus** or **Attack difficulty** directly to a **Melee Weapon** or **Ranged Weapon**. Those bonuses apply only to attacks with that weapon. They are not listed in the **Effects** tab; you toggle them in the attack dialog instead.

<img src="https://github.com/user-attachments/assets/6b73a1fe-ca04-4105-8b72-4f2eee3ba3f2" width="600px" />

To activate a bonus, activate the item it is connected to and tick its checkbox.

<img src="https://github.com/user-attachments/assets/9b870beb-a53e-4190-9b5e-e8928e23ca33" width="600px" />

Or go to the sheet's **Effects** tab and activate the bonus directly there.

<img src="https://github.com/user-attachments/assets/14ab7525-44b1-49cf-9a15-d99246702e93" width="600px" />

## Attributes

### Attribute bonus

Adds or subtracts (`-10` to `+10`) from the total of the selected attribute. It can go beyond the attribute's maximum rating.

An Attribute bonus can also target **All Physical**, **All Social**, or **All Mental** attributes, applying the bonus to every attribute in that category. This is only possible for the Attribute bonus. All other attribute bonus types need one specific attribute, and the bonus cannot be saved until you have chosen one.

### Attribute dice bonus

Adds or subtracts dice (`-10` to `+10`) when rolling the selected attribute. The attribute's rating itself does not change.

### Attribute difficulty

Changes the difficulty (`-10` to `+10`) of rolls using the selected attribute. In a plain attribute roll it is applied while the difficulty is still the default 6.

### Automatic attribute successes

Adds automatic successes (`0` to `10`) to rolls using the selected attribute.

### Fixed attribute value

Sets the total of the selected attribute to a fixed value (`0` to `10`), replacing the attribute's rating and any **Attribute bonus** to it. It does not affect **Attribute dice bonus**, **Attribute difficulty** or **Automatic attribute successes**. If more than one active Fixed attribute value targets the same attribute, only one of them is used; they do not add together.

## Abilities

### Ability bonus

Adds or subtracts (`-10` to `+10`) from the total of the selected ability. It can go beyond the ability's maximum rating.

### Ability difficulty

Changes the difficulty (`-10` to `+10`) of rolls using the selected ability.

## Combat

### Attack bonus

Adds or subtracts dice (`-10` to `+10`) on attack rolls.

- On a standalone **Bonus** item or on a non-weapon item: choose whether it applies to **Melee Weapon** attacks or to **Ranged Weapon** attacks. A bonus applies to one of them, not both.
- On a weapon item: it applies only to attacks with that weapon. In the bonus dialog on the weapon you choose whether it is **Default On** or **Default Off**. In the attack dialog the bonus is then ticked or not accordingly, and the player can change the tick for a single attack.

### Attack difficulty

Changes the difficulty (`-10` to `+10`) of attack rolls. It works with the same weapon-type or weapon-specific scope as **Attack bonus**.

### Soak bonus

Adds dice (`0` to `10`) to soak. You can choose whether it applies to **All** damage types or specifically **Bashing**, **Lethal**, or **Aggravated** damage.

### Soak difficulty bonus

Changes the difficulty (`-10` to `+10`) of soak rolls.

### Health level bonus

Adds health levels (`0` to `10`) of a chosen health level type (**Bruised**, **Hurt**, **Injured**, **Wounded**, **Mauled**, **Crippled**, or **Incapacitated**).

### Initiative bonus

Adds or subtracts a numeric value from the character's total initiative. It is not applied to spirits.

## Other

### Frenzy bonus

Adds or subtracts dice (`-10` to `+10`) on frenzy rolls.

### Frenzy difficulty

Changes the difficulty (`-10` to `+10`) of frenzy rolls.

### Movement bonus

Modifies a chosen movement type (**Walk**, **Jog**, or **Run**) using either:

- **× Multiplier** (supports decimals, e.g. `1.5` or `2`)
- **+ Flat bonus**

Flat bonuses are added to the base speed before the multiplier is applied (for example, Walk 7 with `+2` and `×3` gives `27`).

If several movement bonuses apply to the same movement type, the flat bonuses are added together and the multipliers are added together (`×2` and `×3` give `×5`, not `×6`). The result is never lower than `0`.

## Potence and Celerity

Celerity, Fortitude, and Potence are special. They have effects on their own, so you add discipline powers containing the bonus you need when active:

**Celerity**
- Celerity normal (add level dice to rolls using Dexterity)

**Fortitude**
- Fortitude normal (add level dice to soak)

**Potence**
- Potence normal (add level dice to rolls using Strength)
- Potence with blood (add level automatic Strength successes)

Activate the discipline power when you use the corresponding bonus, and update the bonus value when the discipline level increases.