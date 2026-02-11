# Splat Items for PC Actor

## Overview

A **Splat Item** is what transforms your blank PC Actor into a specific character type. Think of it as a character template that tells your PC Actor "you're a vampire" or "you're a werewolf" - and then automatically sets up everything that character type needs.

When you drag a Splat Item onto your PC Actor, it instantly configures your character sheet with all the right abilities, advantages, and features for that character type. No manual setup required!

**Available Character Types:**
- **Mortal** - Human characters (also includes ghouls, kinfolk, and sorcerers)
- **Vampire** - (also includes Kindred of the East)
- **Werewolf**
- **Mage**
- More World of Darkness character types in development

---

## Page content

1. [Getting Started](#getting-started)
2. [What's inside a Splat Item](#whats-inside-a-splat-item)
2. [What's NOT inside a Splat Item](#whats-not-inside-a-splat-item)
3. [Changing Character Types](#changing-character-types)
4. [Tips and Best Practices](#tips-and-best-practices)
5. [Troubleshooting](#troubleshooting)

---


## Getting Started

So you want to create a character? Here's how to add a Splat Item to your PC Actor.

### Step 1: Find a Splat Item

Splat Items are stored in the **Compendium Packs**. You can find them organized by game type.

**Where to look:**
1. Click the **Compendium** icon in the Foundry sidebar
2. Open the WoD - Character creation
3. Open the Splat folder, inside they are listed by game and there exist one version per era within each game


### Step 2: Add the Splat Item to Your Character

**This is the most important step!**

1. Open your **PC Actor** sheet (only PC Actor will work)
2. Find the Splat Item you want to use (from the compendium or your world items)
3. **Drag and drop** the Splat Item onto your character sheet
4. Wait for the notification - the system will configure everything automatically
5. Your character sheet is now set up for that character type!

**Without a Splat Item:**
- Your character will be a generic "Mortal" by default
- Many features won't be available
- Character type-specific fields won't appear
- You need to add abilities and advantages manually

**With a Splat Item:**
- Character type is configured (Vampire, Werewolf, Mage, etc.)
- All appropriate abilities and advantages are added
- Character type-specific bio fields appear
- Powers adn Features is configured correctly

### Step 3: Start Playing!

Once you've added a Splat Item, you're ready to:
- Fill in your character's bio information
- Set attribute and ability values
- Add powers (Disciplines, Gifts, Rotes, etc.)
- Add equipment and weapons

### Finish tip

If you feel that it seems a bit much to always drag an Splat item each time you want to create a NPC then create one then use that actor as the Base Vampire from which you duplicates all other vampires from.

---

## What's Inside a Splat Item

A Splat Item contains everything needed to configure your character type. Here's what you get:

### Game settings
- What type of creature/game it represent.
- If it is a variant of that creature, e.g ghoul of the mortal type.
- What era selected.

### Abilities

- What **Talents**, **Skills** and **Knowledges** abilities used. These are from the WoD - Character creation / Talents, Skills and Knowledge compendiums.

### Features

- What advantages used, and what order these are presented. These are from the Character creation / Advantages compendium.
- Any shapes the type uses, and what order these are presented.
- Any automatic powers, and what order these are presented.
- Health levels and rules.
- Soak settings

## What's NOT inside a Splat Item

### Bio Fields

**Character type-specific bio fields** are not something that can be customized at this moment. These are hardcoded into the system based on what type of Splat item that are added.

---

## Changing Character Types

### ⚠️ Warning: This Will Reset Your Character

If you try to add a different Splat Item to a character that already has one, you'll see a warning dialog:

> **⚠️ Warning!**  
> If you change Splat all settings and alterations you have made be reset according to the new Splat added.

**Your options:**
* **Yes** - Proceed with changing the character type (many settings will be reset)
* **No** - Cancel and keep your current character type

### What Gets Reset

When you change character types, the following will be **completely replaced**:

| What Gets Reset | Details |
|----------------|---------|
| **Abilities** | All abilities with value 0 are removed, and all abilities from the new Splat Item are added |
| **Bio Fields** | All splat-specific bio fields are replaced with the new Splat Item's bio fields |
| **Settings** | Health levels, soak settings, attribute/ability/power maximum values, era, game type, variant, and other character settings are reset according to the new Splat Item |

**Specific settings that get reset:**
* Maximum values for attributes, abilities, and powers
* Health level configuration (total health levels recalculated)
* Soak settings for all damage types (bashing, lethal, aggravated, chimerical)
* Character type settings (era, splat ID, game type, variant, variant sheet)
* Dice settings (cleared)
* System flags (willpower, virtue, renown, quintessence, spheres) - updated based on new Splat Item

### What Gets Preserved (But Made Removable)

The following items are **preserved** but marked as removable, allowing you to keep them if they're still useful or remove them manually if they don't fit the new character type:

| What is Preserved | Details |
|------------------|---------|
| **Advantages** | ✅ All existing advantages are kept, but marked as removable (`isremovable = true`). You can manually delete them if they don't fit the new character type |
| **Shapeforms** | ✅ All existing shapeforms (werewolf forms, etc.) are kept, but marked as removable. You can manually delete them if they don't fit the new character type |
| **Spheres** | ✅ All existing Sphere items are kept, but marked as removable. You can manually delete them if they don't fit the new character type |

**Note:** New advantages, shapeforms, and spheres from the new Splat Item will be added alongside the old ones. You'll need to manually remove the old ones if they're not appropriate for the new character type.

### What is Always Preserved

The following information is **always preserved**:

| What is Preserved | Details |
|------------------|---------|
| **Character Name** | ✅ Your character's name stays the same |
| **Basic Bio** | ✅ Appearance, background, notes (though splat-specific bio fields are replaced) |
| **Items** | ✅ Weapons, armor, gear, and other equipment items |
| **Powers** | ✅ Powers that are not Sphere items (though they may not be appropriate for the new character type) |

**⚠️ Important:** Always make a backup or duplicate your character before changing character types if you want to preserve your current configuration. While advantages, shapeforms, and spheres are now preserved, you may need to manually clean them up if they don't fit the new character type. Powers that aren't Sphere items will be preserved, but they may be specific to your old character type and might not work correctly with the new one.

---

## Tips and Best Practices

### ✅ Add Splat Item First

**Recommended workflow:**
- Create a new PC Actor
- **Add the Splat Item first** before adding other items
- This ensures everything is properly set up
- Prevents conflicts with existing items

### ✅ Use System Compendiums

**Where to find the best Splat Items:**
- System compendiums are usually the most complete
- They're kept up-to-date with the latest system version
- Open the Compendium Packs sidebar (📚 icon)
- Browse available compendiums for your desired character type

### ✅ One Character Type Per Actor

**Important limitation:**
- PC Actors support **one character type at a time**
- You cannot have multiple Splat Items on the same character
- If you need to change character types, drag and drop a new Splat Item
- Remember: changing character types will reset many settings

### ✅ Custom Splat Items

**Creating your own:**
- You can create custom Splat Items in your world if needed
- Useful for homebrew settings or special character types
- Custom Splat Items work the same way as compendium ones
- Requires understanding of the system's structure

### ✅ Duplicate Before Changing

**Before changing character types:**
- Duplicate your character if you want to keep the old version
- Many settings will be reset when changing character types
- Better safe than sorry!

---

## Troubleshooting

## ❌ Splat Item Won't Add

**Problem:** You try to drag a Splat Item onto your character, but nothing happens.

**Possible causes and solutions:**

| Issue | Solution |
|------|----------|
| Not a PC Actor | Make sure you're using a PC Actor, not a Creature or other actor type |
| Wrong item type | Verify the item is actually a Splat Item (check the item type) |
| Sheet locked | Make sure the character sheet is unlocked for editing |
| No edit permission | Check that you have permission to edit the actor |

## ❌ Abilities or Advantages Missing

**Problem:** After adding a Splat Item, expected abilities or advantages don't appear.

**Possible causes and solutions:**

| Issue | Solution |
|------|----------|
| Splat Item incomplete | Check if the Splat Item has all expected content configured |
| Wrong Splat Item | Verify you're using the correct Splat Item for your character type |
| Fields hidden | Check the Settings tab - fields might be hidden based on sheet settings |
| Not part of base splat | Some abilities might need to be added manually if they're not part of the base splat |

## ❌ Character Type Not Changing

**Problem:** You add a new Splat Item but the character type doesn't change.

**Possible causes and solutions:**

| Issue | Solution |
|------|----------|
| Didn't confirm warning | If you already have a Splat Item, you need to confirm the warning dialog |
| Same Splat Item | Make sure you're adding a different Splat Item |
| Sheet not refreshed | Try closing and reopening the character sheet |

## ❌ Bio Fields Not Showing

**Problem:** Character type-specific bio fields don't appear in the Bio tab.

**Possible causes and solutions:**

| Issue | Solution |
|------|----------|
| Splat Item not added | Add a Splat Item to enable character type-specific fields |
| Wrong tab | Make sure you're on the Bio tab |
| Fields hidden | Check the Settings tab - bio fields might be hidden |
| View permissions | Check that you have permission to view bio information |

Back