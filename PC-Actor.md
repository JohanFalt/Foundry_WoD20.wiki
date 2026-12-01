# Overview

The **PC Actor** is an attempt to make the WoD20 system for Foundry more streamlined and simpler. It also makes each sheet dynamic so you can customize it to fit most tables. It is meant to replace all main sheets that exist as of this writing with a unified, flexible system that works for all character types, while the old items used by the old Actor types still work with the new one.

---

# Page content

1. [How does this work?](#how-does-this-work)
2. [Getting Started](#getting-started)
3. [Character Sheet Tabs](#character-sheet-tabs)
4. [Troubleshooting](#troubleshooting)

---

# How does this work?

Each PC Actor starts out blank when created in Foundry: no abilities, no advantages—nothing. The next step is to add what is called a **Template item**, either from the system Compendium or one you create yourself. Want to use different abilities than the default? Add them. Want werewolves to have humanity? Add it. The compendium holds both the typical **template items** and the normal abilities and advantages used by those **Template items**; if something does not exist, you can create it.

Over time, more and more **Template items** will be released until every existing sheet type has its own **Template item**, and then the old sheets can be retired. Until then, the old sheets remain, and before their removal a tool will exist to convert old sheets into the new ones; until then you can use both types without issue.

**Character Type Configuration:**
- PC Actor starts as a generic character sheet
- Drag and drop a **Template Item** from the compendium or create your own to define your character type (see [Working with Template Items](#working-with-template-items))
- The sheet automatically adapts to show the right fields, abilities, and features
- All character types use the same interface, with different content
- All actor types use the same legacy items

---

# Getting Started

So you want to create a character? At the moment PC Actor supports sheets for Vampire the Masquerade, Werewolf the Apocalypse, Mage the Ascension, and Mortals.

## Step 1: Create a PC Actor

1. In Foundry VTT, click the **Actors** tab in the sidebar
2. Click **Create Actor** and select the PC actor type
3. Give your character a name

## Step 2: Add a Template Item

**This is the most important step!**

1. Open your PC Actor sheet
2. Find a **Template Item** you want to use (from the compendium or in your world)
3. **Drag and drop** the Template Item onto your character sheet
4. The sheet will automatically configure for that character type

**Without a Template Item:**
- Your character is a generic "Mortal" by default
- Many features are unavailable
- Character type–specific fields do not appear
- You must add abilities and advantages manually

**With a Template Item:**
- Character type is set (Vampire, Werewolf, Mage, etc.)
- The right abilities and advantages are added
- Character type–specific bio fields appear
- Powers and Features are configured correctly

## Step 3: Customize Your Character

Once you have added a Template Item, you can:
- Fill in bio information
- Set attribute and ability values
- Add powers (Disciplines, Gifts, Rotes, etc.)
- Add equipment and weapons

---

# Character Sheet Tabs

PC Actor has **8 main tabs** that organize all character information:

## Sheet Icons

<img src="https://github.com/user-attachments/assets/89aff704-a36e-4f53-aac6-81a2d96bdb1e" width="25px"> Unlocks the sheet so it can be edited  
<img src="https://github.com/user-attachments/assets/b6e4869d-f8ce-48b3-b5f2-27a5d0571c1e" width="25px"> This icon opens up the [Bio tab](#bio-tab)  
<img src="https://github.com/user-attachments/assets/a13924e1-563e-4501-a4d8-d5a4fd2f67b6" width="25px"> This icon opens up the [Stats tab](#stats-tab)  
<img src="https://github.com/user-attachments/assets/9e43268d-8725-4a6d-81dc-b6b003052a99" width="25px"> This icon opens up the [Power tab](#power-tab) – each template has its own icon, e.g. <img src="https://github.com/user-attachments/assets/52130b37-6962-441e-8687-33e5f60c9b8a" width="25px"> <img src="https://github.com/user-attachments/assets/6d42b068-26c8-4860-85d7-1020e2fda453" width="25px"> <img src="https://github.com/user-attachments/assets/b82c1ab5-090d-42f9-b7e3-5baced75b5d3" width="25px">  
<img src="https://github.com/user-attachments/assets/20db0cb0-ca68-4175-8df4-c7c7506ee683" width="25px"> This icon opens up the [Combat tab](#combat-tab)  
<img src="https://github.com/user-attachments/assets/ef6e7a90-96cc-4237-ac05-3f749bce9e36" width="25px"> This icon opens up the [Gear tab](#gears-tab)  
<img src="https://github.com/user-attachments/assets/d3f89a5b-7718-40b0-903b-55e3ebc5f443" width="25px"> This icon opens up the [Features tab](#features-tab)  
<img src="https://github.com/user-attachments/assets/8ee97541-274c-4629-b970-df124c21e16e" width="25px"> This icon opens up the [Effects tab](#effects-tab)  
<img src="https://github.com/user-attachments/assets/8d6165e1-6f4a-40b4-bcf8-6c89d0879134" width="25px"> This icon opens up the [Settings tab](#settings-tab)  
<img src="https://github.com/user-attachments/assets/9f95d526-5b44-4502-9b1f-a3bf4b4d1c45" width="25px"> This icon opens up this Wiki page

## Macro Icons

## Bio tab

**Purpose:** Character background and roleplaying information

**Contains:**
- Profile image
- Basic info (Name, Nature, Demeanor, Concept, Derangement)
- Appearance, Background, Roleplay Tips (rich text editors)
- Template-specific fields depending on the selected Template item

[Back](#sheet-icons)

## Stats tab

**Purpose:** Core character statistics

**Contains:**
- Attributes
- Abilities
- Advantages
- Health Levels

**How to use:**
- Click dots to set attribute/ability values
- Click attribute/ability/advantage names to roll dice
- Left-click dots to add damage to health
- Right-click dots to clear values on health

[Back](#sheet-icons)

## Power tab

**Purpose:** Character powers and other supernatural abilities

**Contains:**
- Possible shapes the character can take (e.g. Werewolves)
- Supernatural powers
- Features connected to powers (e.g. Mages' resonances)

**How to use:**
- Click power names to roll dice

[Back](#sheet-icons)

## Combat tab

**Purpose:** Combat-related information and items

Weapons are divided into three types: natural weapons, melee weapons, and ranged weapons.

Damage rolls can apply the wound penalty, if the damage settings in Dice Settings are enabled. Attack rolls always apply it. The weapon's type decides which setting applies: natural and melee weapons follow the melee setting, and ranged weapons follow the ranged setting. A throwing knife with Strength-based damage follows the ranged setting if it is created as a Ranged Weapon. To make it follow the melee setting, create it as a Melee Weapon.

**Contains:**
- **Natural Weapons** (claws, fangs, etc.)
- **Melee Weapons**
- **Ranged Weapons**
- **Armor**
- **Movement** and combat stats
- **Conditions** and status effects

**How to use:**
- Click weapon names to roll attacks
- Click to equip armor to add its bonuses

[Back](#sheet-icons)

## Gear tab

**Purpose:** Equipment and non-combat items

**Contains:**
- General equipment and money
- Items with special properties
- Click item names to roll dice

[Back](#sheet-icons)

## Features tab

**Purpose:** Backgrounds, Merits, Flaws, and other features

**Contains:**
- **Backgrounds** (Resources, Contacts, Allies, etc.)
- **Merits** and **Flaws**
- **Custom features and traits** you create

[Back](#sheet-icons)

## Effects tab

**Purpose:** Active effects and conditions

**Contains:**
- List of status effects
- Temporary bonuses/penalties

**How to use:**
- Effects are typically added automatically by items that have them configured; the effect activates when the item is activated (e.g. powers)
- Lists bonus items added to the sheet

[Back](#sheet-icons)

## Settings tab

**Purpose:** Character-specific settings and configuration

**Contains:**
- **Display options** (what is visible on the sheet)
- **Game-specific settings** (rules variations)

[Back](#sheet-icons)

---

# Troubleshooting

## ❌ Character Sheet Looks Empty

**Problem:** After creating a PC Actor, the sheet appears empty or incomplete.

**Possible causes and solutions:**

| Issue | Solution |
|-------|----------|
| No Template Item added | Add a Template Item to configure your character type |
| Sheet not rendered | Log in and out from Foundry |

## ❌ Abilities or Advantages Missing

**Problem:** Expected abilities or advantages do not appear on your character.

**Possible causes and solutions:**

| Issue | Solution |
|-------|----------|
| Template Item not added | Add the appropriate Template Item for your character type |
| Wrong Template Item | Verify you are using the correct Template Item |
| Incomplete Template Item | Check that the Template Item has all expected content |
| Not part of base template | Some abilities may need to be added manually |
| Fields hidden | Fields may be hidden based on sheet settings |

## ❌ Bio Fields Not Showing

**Problem:** Template-specific bio fields do not appear in the Bio tab.

**Possible causes and solutions:**

| Issue | Solution |
|-------|----------|
| Template Item not added | Add a Template Item to enable template-specific fields |
| Wrong tab | Make sure you are on the Bio tab |
| View permissions | Check that you have permission to view bio information |
| Fields hidden | Fields may be hidden based on sheet settings |

## ❌ Can't Edit Character

**Problem:** Unable to make changes to the character sheet.

**Possible causes and solutions:**

| Issue | Solution |
|-------|----------|
| No edit permission | Check actor permissions in Foundry |
| Sheet locked | Some sheets can be locked—check lock status |
| Limited actor | Limited actors have restricted editing |
| Wrong user role | Verify you have the appropriate user role |

## ❌ Sheet Performance Issues

**Problem:** Sheet is slow to load or respond.

**Possible causes and solutions:**

| Issue | Solution |
|-------|----------|
| Too many items | Large numbers of items can slow the sheet |
| Browser performance | Try a different browser or clear cache |
| Foundry version | Ensure you are using a compatible Foundry version |
| System version | Update to the latest system version |