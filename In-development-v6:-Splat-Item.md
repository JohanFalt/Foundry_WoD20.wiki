# Splat Items for PC Actor

## Overview

A **Splat Item** is a special type of item in the World of Darkness system that defines the character type (splat) for a PC Actor. When you add a Splat Item to a PC Actor, it automatically configures the character sheet with all the necessary abilities, advantages, features, and settings for that specific character type.

**Supported Splats:**
- ✅ Mortal (v6)
- ✅ Vampire (v6)
- ✅ Werewolf (v6)
- ✅ Mage (v6)
- ✅ Changeling (future)
- ✅ Hunter (future)
- And other World of Darkness character types

---

## Innehållsförteckning

1. [How to Add a Splat Item](#how-to-add-a-splat-item)
2. [What Happens When You Add a Splat Item](#what-happens-when-you-add-a-splat-item)
3. [Changing Splats](#changing-splats)
4. [Splat Item Contents](#splat-item-contents)
5. [Tips and Best Practices](#tips-and-best-practices)

---

## How to Add a Splat Item

### Step 1: Find a Splat Item

Splat Items are typically found in compendiums or can be created in your world. Look for items with the type "Splat" in your item compendiums.

**Where to find them:**
- Open the **Compendium Packs** sidebar (📚 icon)
- Browse through available compendiums
- Look for items labeled as "Splat" type
- Common locations: System compendiums for each splat type

### Step 2: Drag and Drop

1. Open your **PC Actor** sheet (make sure it's a PC Actor, not a Creature)
2. Find the Splat Item you want to use (from a compendium or your world items)
3. **Drag the Splat Item** from the compendium/item list onto the PC Actor sheet
4. The system will automatically process the splat and configure your character
5. You'll see a notification when the splat has been successfully added

---

## What Happens When You Add a Splat Item

When you drop a Splat Item onto a PC Actor, the system automatically performs several actions to configure your character. This happens instantly and you'll see a notification when it's complete.

**Process Overview:**

| Step | Action | Result |
|------|--------|--------|
| 1 | Remove old splat data | Old abilities, advantages, and features are cleared |
| 2 | Import abilities | All abilities from the splat are added to your character |
| 3 | Import advantages | Advantages like Willpower, Virtues, etc. are added |
| 4 | Import features | Splat-specific features (like werewolf shapes) are added |
| 5 | Configure bio fields | Splat-specific bio fields appear on the Bio tab |
| 6 | Update settings | Character settings are configured for the splat type |


---

## Changing Splats

### Warning Dialog

If you try to add a different Splat Item to an actor that already has a splat, you'll see a warning dialog:

> **⚠️ Warning!**  
> If you change Splat all settings and alterations you have made be reset according to the new Splat added

**Your options:**
- **Yes** - Proceed with changing the splat (resets many settings)
- **No** - Cancel the operation (keeps current splat)

### What Gets Reset

When you change splats, the following will be **completely replaced**:

| Category | What Gets Reset |
|----------|----------------|
| **Abilities** | All abilities replaced with new splat's abilities |
| **Advantages** | All advantages replaced with new splat's advantages |
| **Features** | All splat-specific features replaced |
| **Bio Fields** | Splat-specific bio fields replaced with new splat's fields |
| **Settings** | Health, soak, attributes, and other character settings reset |

### What is Preserved

The following information is **generally preserved**:

| Category | What is Preserved |
|----------|-------------------|
| **Character Name** | ✅ Preserved |
| **Basic Bio** | ✅ Appearance, background, notes (though splat-specific fields change) |
| **Items** | ✅ Weapons, armor, gear, and other items |
| **Powers** | ✅ Powers that are not splat-specific |

**⚠️ Important:** Always make a backup or export your character before changing splats if you want to preserve your current configuration. Many customizations will be lost when changing splats.

---

## Splat Item Contents

A Splat Item is a comprehensive configuration package that contains everything needed to set up a character of a specific type. Here's what's included:

### ✅ Settings

**Configuration data:**
- Splat identification (ID, game type, era, variant)
- Maximum values for attributes and abilities
- Health level configuration
- Soak settings for different damage types
- Chimerical damage settings (for Changeling)

### ✅ Abilities

**Pre-configured abilities:**
- Organized by type: **Talents**, **Skills**, **Knowledges**
- Each ability includes default values and maximum ratings
- Ready to use immediately after adding the splat

### ✅ Advantages

**Character advantages:**
- Willpower, Virtues, Renown, Quintessence, etc.
- Each advantage configured with proper settings and groups
- Automatically enables relevant systems (e.g., Willpower tracking)
- Order of these

### ✅ Features

**Splat-specific features:**
- Special traits like werewolf shapes
- Features organized and ready to use
- Can include special properties and bonuses

### ⚠️ Powers

**Power references:**
- Reference to powers available for this splat type
- Powers are **not automatically added** when you add the splat
- You add powers separately by dragging Power items onto your character
- The system knows which powers are valid for your splat type

### ✅ Bio Configuration

**Splat-specific bio fields:**
- Fields that appear on the Bio tab
- Field types: text inputs, dropdown selects, rich text editors
- Varies by splat type (Vampire has different fields than Werewolf, etc.)

---

## Tips and Best Practices

### ✅ 1. **Add Splat First**

**Recommended workflow:**
- Add the Splat Item to a **new PC Actor** before adding other items
- This ensures all abilities and advantages are properly set up
- Prevents conflicts with existing items

### ✅ 2. **Check Compendiums**

**Where to find splats:**
- Most splat items are available in **system compendiums**
- Open the Compendium Packs sidebar (📚 icon)
- Browse available compendiums for your desired splat type
- System compendiums are usually the most complete and up-to-date

### ✅ 3. **Custom Splats**

**Creating your own:**
- You can create custom Splat Items in your world if needed
- Custom splats work the same way as compendium splats
- Useful for homebrew settings or special character types
- Requires knowledge of the system's data structure

### ⚠️ 4. **One Splat Per Actor**

**Important limitation:**
- PC Actors are designed to support **one splat at a time**
- You cannot have multiple splats on the same character
- If you need to change splats, use the drag and drop method
- Changing splats will reset many settings (see [Changing Splats](#changing-splats))

### ⚠️ 5. **Duplicate Before Changing**

**Before changing splats:**
- Duplicate your character
- Many settings will be reset when changing splats

