# Splat Items for PC Actor

## Overview

A **Splat Item** is what transforms your blank PC Actor into a specific character type. Think of it as a character template that tells your PC Actor "you're a vampire" or "you're a werewolf" - and then automatically sets up everything that character type needs.

When you drag a Splat Item onto your PC Actor, it instantly configures your character sheet with all the right abilities, advantages, and features for that character type. No manual setup required!

**Available Character Types:**
- ✅ **Mortal** - Human characters (also includes ghouls, kinfolk, and sorcerers)
- ✅ **Vampire** - The undead children of Caine (also includes Kindred of the East)
- ✅ **Werewolf** - The Garou and their shapeshifting kin
- ✅ **Mage** - Awakened sorcerers and mystics
- 🔜 **Changeling** - Coming soon
- 🔜 **Hunter** - Coming soon
- And more World of Darkness character types in development

---

## Page content

1. [How does this work?](#how-does-this-work)
2. [Getting Started](#getting-started)
3. [What's Inside a Splat Item](#whats-inside-a-splat-item)
4. [Changing Character Types](#changing-character-types)
5. [Tips and Best Practices](#tips-and-best-practices)
6. [Troubleshooting](#troubleshooting)

---

## How does this work?

Your PC Actor starts completely blank - no abilities, no advantages, nothing. It's just an empty character sheet waiting to be configured.

**Here's the magic:**

1. **Create a PC Actor** - You get a blank sheet
2. **Add a Splat Item** - Drag it from the compendium onto your character
3. **Everything configures automatically** - Abilities, advantages, features, and settings all appear instantly

The Splat Item is like a blueprint that tells your character "you're a vampire" or "you're a werewolf" and then sets up everything that character type needs. It's all done automatically - you don't need to manually add abilities or configure settings.

**Why this is better:**
- ✅ One unified system for all character types
- ✅ Easy to customize - add your own abilities if you want
- ✅ Works with all existing items from the old sheets
- ✅ Future-proof for Foundry v16 and beyond

---

## Getting Started

So you want to create a character? Here's how to add a Splat Item to your PC Actor.

### Step 1: Find a Splat Item

Splat Items are stored in the **Compendium Packs**. You can find them organized by game type.

**Where to look:**
1. Click the **📚 Compendium Packs** icon in the Foundry sidebar
2. Browse through the available compendiums
3. Look for compendiums named after character types (like "Vampire" or "Werewolf")
4. Inside each compendium, you'll find Splat Items ready to use

**Tip:** System compendiums are usually the most complete and up-to-date versions.

### Step 2: Add the Splat Item to Your Character

**This is the most important step!**

1. Open your **PC Actor** sheet (make sure it's a PC Actor, not a Creature)
2. Find the Splat Item you want to use (from a compendium or your world items)
3. **Drag and drop** the Splat Item onto your character sheet
4. Wait for the notification - the system will configure everything automatically
5. Your character sheet is now set up for that character type!

**What happens:**
- ✅ All abilities are added (Talents, Skills, Knowledges)
- ✅ Advantages are configured (Willpower, Virtues, etc.)
- ✅ Character type-specific features appear
- ✅ Bio fields update to match your character type
- ✅ Settings are configured automatically

**Without a Splat Item:**
- Your character will be a generic "Mortal" by default
- Many features won't be available
- Character type-specific fields won't appear
- You'll need to add abilities and advantages manually

**With a Splat Item:**
- Character type is fully configured
- All appropriate abilities and advantages are ready
- Character type-specific bio fields appear
- Powers and features are configured correctly

### Step 3: Start Playing!

Once you've added a Splat Item, you're ready to:
- Fill in your character's bio information
- Set attribute and ability values
- Add powers (Disciplines, Gifts, Rotes, etc.)
- Add equipment and weapons

---

## What's Inside a Splat Item

A Splat Item contains everything needed to configure your character type. Here's what you get:

### ✅ Abilities

**Pre-configured abilities organized by type:**
- **Talents** - Natural abilities like Alertness, Athletics, Brawl
- **Skills** - Learned abilities like Drive, Etiquette, Melee
- **Knowledges** - Academic abilities like Academics, Computer, Investigation

Each ability comes ready to use with proper settings and maximum ratings.

### ✅ Advantages

**Character advantages automatically added:**
- **Willpower** - Your character's mental fortitude
- **Virtues** - Character-specific virtues (like Conscience, Self-Control, Courage)
- **Renown** - For werewolves
- **Quintessence** - For mages
- And other advantages depending on your character type

These are all configured with the right settings and grouped properly.

### ✅ Features

**Splat-specific features:**
- Special traits unique to your character type
- For werewolves: shapes you can take
- For vampires: generation and clan features
- For mages: resonance types
- And more depending on your splat

### ⚠️ Powers

**Important:** Powers are **not automatically added** when you add a Splat Item.

- The Splat Item tells the system which powers are valid for your character type
- You add powers separately by dragging Power items onto your character
- The system knows which powers work with your splat type

### ✅ Bio Fields

**Character type-specific bio fields:**
- Fields that appear on the Bio tab
- Different for each character type
- Vampires have different fields than werewolves, etc.
- Includes text inputs, dropdowns, and rich text editors

### ✅ Settings

**Automatic configuration:**
- Maximum values for attributes and abilities
- Health level setup
- Soak settings for different damage types
- Character type-specific settings

---

## Changing Character Types

### ⚠️ Warning: This Will Reset Your Character

If you try to add a different Splat Item to a character that already has one, you'll see a warning:

> **⚠️ Warning!**  
> If you change Splat, all settings and alterations you have made will be reset according to the new Splat added.

**Your options:**
- **Yes** - Proceed with changing the character type (many settings will be reset)
- **No** - Cancel and keep your current character type

### What Gets Reset

When you change character types, the following will be **completely replaced**:

| What Gets Reset | Details |
|----------------|---------|
| **Abilities** | All abilities replaced with the new character type's abilities |
| **Advantages** | All advantages replaced with the new character type's advantages |
| **Features** | All character type-specific features replaced |
| **Bio Fields** | Character type-specific bio fields replaced |
| **Settings** | Health, soak, attributes, and other character settings reset |

### What is Preserved

The following information is **generally preserved**:

| What is Preserved | Details |
|------------------|---------|
| **Character Name** | ✅ Your character's name stays the same |
| **Basic Bio** | ✅ Appearance, background, notes (though character type-specific fields change) |
| **Items** | ✅ Weapons, armor, gear, and other items |
| **Powers** | ✅ Powers that aren't character type-specific |

**⚠️ Important:** Always make a backup or duplicate your character before changing character types if you want to preserve your current configuration. Many customizations will be lost when changing character types.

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