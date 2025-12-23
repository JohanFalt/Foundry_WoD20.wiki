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
6. [Troubleshooting](#troubleshooting)
7. [Summary](#summary)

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

**Detailed Process:**

### 1. **Removes Old Splat Data** (if applicable)

**When this happens:** Only if the actor already has a different splat

**What you'll see:**
- A warning dialog appears asking if you want to proceed
- The warning explains that changing splats will reset many settings
- You can choose **Yes** to continue or **No** to cancel

**What gets removed:**
- All old splat-related items
- All old splat settings

### 2. **Clears Existing Items**

Before adding new items, the system removes:
- ✅ **Abilities** with value 0 (empty abilities)
- ✅ **Advantages** (all existing advantages)
- ✅ **Shapeforms** (splat-specific traits like werewolf forms)

### 3. **Imports New Abilities**

**What gets added:**
- ✅ All abilities defined in the Splat Item
- ✅ Abilities organized into **Talents**, **Skills**, and **Knowledges**
- ✅ Each ability with default values and maximum ratings

**Where you'll see them:** Stats tab, organized by category

### 4. **Imports Advantages**

**What gets added:**
- ✅ **Willpower** (automatically enables Willpower system)
- ✅ **Virtues** (for Vampire characters)
- ✅ **Renown** (for Werewolf characters)
- ✅ **Quintessence** (for Mage characters)
- ✅ Other splat-specific advantages

**Special behavior:**
- Willpower automatically enables the Willpower tracking system
- Advantages are configured with proper settings and groups
- Each advantage appears in the Stats tab

### 5. **Imports Features**

**What gets added:**
- ✅ Splat-specific features (such as werewolf shapes)
- ✅ Features organized and ready to use

**Special behavior for Werewolf:**
- The first shapeform is automatically set as active
- All shapeforms are available in the Powers and Features tabs

### 6. **Configures Bio Fields**

**What gets added:**
- ✅ Splat-specific bio fields appear on the **Bio tab**
- ✅ Fields vary by splat type

**Examples by Splat:**

| Splat | Bio Fields Added |
|-------|------------------|
| **Vampire** | Clan, Generation, Sect, etc. |
| **Werewolf** | Breed, Auspice, Tribe, Pack, Totem |
| **Mage** | Tradition, Essence, Focus, Affiliation, Sect |
| **Mortal** | Basic bio fields only |

**Field types:**
- Text inputs (for names, concepts, etc.)
- Dropdown selects (for clans, tribes, etc.)
- Rich text editors (for longer descriptions)

### 7. **Updates Character Settings**

**Settings automatically configured:**

| Setting | Description |
|---------|-------------|
| **Attributes** | Maximum attribute values (typically 5, can vary by splat) |
| **Abilities** | Maximum ability values |
| **Health Levels** | Total health levels based on the splat type |
| **Soak Settings** | Damage type handling (Bashing, Lethal, Aggravated) |
| **Chimerical Damage** | Enabled/disabled (for Changeling characters) |
| **Era** | Game era setting (Modern, Dark Ages, etc.) |
| **Game Type** | World of Darkness game type |
| **Variant** | Splat variant (if applicable) |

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

### ⚠️ 5. **Backup Before Changing**

**Before changing splats:**
- Export or backup your character if you've made significant customizations
- Many settings will be reset when changing splats
- Consider this especially if you've:
  - Customized abilities extensively
  - Added many custom advantages
  - Configured complex bio fields
  - Set up special character settings

---

## Troubleshooting

### ❌ Splat Item Not Working

**Problem:** Dragging a Splat Item doesn't do anything.

**Possible causes and solutions:**

| Issue | Solution |
|-------|----------|
| Wrong actor type | Make sure you're dragging onto a **PC Actor** (not a Creature or other actor type) |
| No edit permission | Check that you have permission to edit the actor |
| Wrong item type | Verify the item is actually a Splat Item (type should be "Splat") |
| Item not loaded | Try refreshing or reopening the compendium |

### ❌ Missing Abilities or Advantages

**Problem:** After adding a splat, some abilities or advantages are missing.

**Possible causes and solutions:**

| Issue | Solution |
|-------|----------|
| Not in splat item | Check if the abilities/advantages exist in the Splat Item itself (open the Splat Item to view contents) |
| Incomplete splat | Verify the Splat Item is complete and properly configured |
| Not part of base splat | Some abilities might need to be added manually if they're not part of the base splat |
| Wrong splat variant | Check if you're using the correct variant of the splat (some variants have different abilities) |

### ❌ Bio Fields Not Appearing

**Problem:** Splat-specific bio fields don't show up on the Bio tab.

**Possible causes and solutions:**

| Issue | Solution |
|-------|----------|
| Splat not added | Make sure you've added the Splat Item correctly (check for notification) |
| Tab not visible | Check that the Bio tab is visible and you have permission to view it |
| View permissions | Some fields might be hidden based on your view permissions |
| Wrong splat type | Verify you added the correct splat type for your character |

### ❌ Warning Dialog Appears Unexpectedly

**Problem:** Warning dialog appears even though you haven't added a splat before.

**Possible causes:**
- The actor might have had a splat previously that was removed
- There might be leftover splat data in the actor
- Try refreshing the actor sheet or checking the actor's items list

---

## Summary

Splat Items are the **foundation of PC Actor configuration**. They automatically set up your character with all the necessary abilities, advantages, features, and settings for your chosen character type.

**Quick Start:**
1. Create or open a **PC Actor**
2. Find a **Splat Item** in compendiums or your world
3. **Drag and drop** the Splat Item onto the PC Actor sheet
4. Your character is now configured for that splat type!

**Key Points to Remember:**

| Point | Description |
|-------|-------------|
| ✅ **One splat per actor** | PC Actors support one splat at a time |
| ⚠️ **Changing resets settings** | Changing splats resets many settings - backup first! |
| ✅ **Add splat first** | Always add the splat before customizing your character |
| ✅ **Check compendiums** | Most splats are available in system compendiums |
| ⚠️ **Powers added separately** | Powers are not automatically added - add them separately |

**What Splat Items Do:**
- ✅ Configure abilities, advantages, and features
- ✅ Set up bio fields for your splat type
- ✅ Configure character settings (health, soak, attributes)
- ✅ Enable splat-specific systems (Willpower, etc.)

**What Splat Items Don't Do:**
- ❌ Add powers automatically (add Power items separately)
- ❌ Preserve customizations when changing splats
- ❌ Support multiple splats on one character

