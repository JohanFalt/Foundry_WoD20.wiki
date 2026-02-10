# Overview

The **PC Actor** is an attempt to make WoD20 system for Foundry more streamlined and more simple. It also opens up each sheet to be dynamic with the possibilty to costomize it so it fits most tables that wish to use it. It is meant to replace all main sheets that exists of this writing with a unified, flexible system that works for all character types all while the old items used by the old Actor types still work with the new one.

---

# Page content

1. [How does this work?](#how-does-this-work)
2. [PC Actor vs Legacy Sheets](#pc-actor-vs-legacy-sheets)
3. [Getting Started](#getting-started)
4. [Character Sheet Tabs](#character-sheet-tabs)
5. [Working with Splat Items](#working-with-splat-items)
6. [Tips and Best Practices](#tips-and-best-practices)
7. [Troubleshooting](#troubleshooting)
8. [Summary](#summary)

---

# How does this work?

Each PC Actor as it is created within Foundry it starts out blank. No abilities, no advantages - nothing. So then next step you add what is called a Splat item, either from the system Compendium or you create your own version. You want to use some other ability than the normal? Add it! You want your werewolves to have humanity? Add it! The compendium not only house the typical splat items but also the normal abilities and advantages used by these Splat items, and if they don't exist - just create them. 

As time goes by more and more types of Splat items will be released until all existing types of sheets has their own Splat item and by that time it will be time to retire the old sheets. Up till then, the old sheets stays and a while before their removal a tool will exist to convert old sheets into the new ones but until then you can use both types without problem. 

**Character Type Configuration:**
- PC Actor starts as a generic character sheet
- You add a **Splat Item** to define your character type
- The sheet automatically adapts to show the right fields, abilities, and features
- All character types use the same interface, just with different content
- All types of actors uses the same old items

---

# PC Actor vs Legacy Sheets

## Comparison

| Feature | PC Actor | Legacy Sheets |
|--------|----------|---------------|
| **Sheet Type** | Single "PC" type | Multiple types (Mortal, Vampire, Werewolf, etc.) |
| **Configuration** | Via Splat Items | Built into sheet type |
| **Architecture** | Modern (ActorSheetV2) | Legacy (ActorSheet v1) |
| **Performance** | ✅ Better (lazy loading) | ⚠️ Standard |
| **Future Support** | ✅ Fully supported | ⚠️ Deprecated in Foundry v16+ |
| **Flexibility** | ✅ High (easy to add new types) | ⚠️ Limited (requires code changes) |
| **Consistency** | ✅ Same interface for all | ⚠️ Different interfaces per type |

## When to Use PC Actor

**✅ Use PC Actor when:**
- Creating new characters
- You want the modern interface
- You need flexibility for custom character types
- You want future-proof characters

**⚠️ Use Legacy Sheets when:**
- You have existing characters using legacy sheets
- You need specific legacy features not yet in PC Actor
- You're migrating characters gradually

## Migration Path

**Current Status (Nov 2025):**

| Character Type | PC Actor Status | Notes |
|----------------|-----------------|-------|
| **Mortal** | ✅ Complete | Full feature parity |
| **Vampire** | ✅ Mostly Complete | Missing some variant-specific features |
| **Werewolf** | ⚠️ Partial | Bio, Stats, Powers complete; Combat features pending |
| **Mage** | ⚠️ Partial | Bio, Combat complete; Stats, Powers pending |
| **Other Types** | ⚠️ Varies | Check individual feature support |

**Note:** Legacy sheets continue to work and can be used alongside PC Actor. You can migrate characters gradually as features become available.

---

# Getting Started

## Step 1: Create a PC Actor

1. In Foundry VTT, click the **Actors** tab in the sidebar
2. Click **Create Actor** (or use the + button)
3. The new actor will be created as a **PC** type by default
4. Give your character a name

## Step 2: Add a Splat Item

**This is the most important step!**

1. Open your PC Actor sheet
2. Find a **Splat Item** in compendiums (see [Working with Splat Items](#working-with-splat-items))
3. **Drag and drop** the Splat Item onto your character sheet
4. The sheet will automatically configure for that character type

**Without a Splat Item:**
- Your character will be a generic "Mortal" by default
- Many features won't be available
- Character type-specific fields won't appear

**With a Splat Item:**
- Character type is configured (Vampire, Werewolf, Mage, etc.)
- All appropriate abilities and advantages are added
- Character type-specific bio fields appear
- Powers system is configured correctly

## Step 3: Customize Your Character

Once you've added a Splat Item, you can:
- Fill in bio information
- Set attribute and ability values
- Add powers (Disciplines, Gifts, Spheres, etc.)
- Add equipment and weapons
- Configure character settings

---

# Character Sheet Tabs

PC Actor has **8 main tabs** that organize all character information:

## ✅ Bio Tab

**Purpose:** Character background and roleplaying information

**Contains:**
- Profile image
- Basic info (Name, Nature, Demeanor, Concept, Derangement)
- Appearance, Background, Roleplay Tips (rich text editors)
- **Splat-specific fields** (varies by character type):
  - **Vampire**: Clan, Generation, Sect
  - **Werewolf**: Breed, Auspice, Tribe, Pack, Totem
  - **Mage**: Tradition, Essence, Focus, Affiliation, Sect
  - And more depending on your splat type

**How to use:**
- Click the **Bio** tab icon in the navigation
- Fill in text fields directly
- Use rich text editors for longer descriptions
- Splat-specific fields appear automatically based on your Splat Item

## ✅ Stats Tab

**Purpose:** Core character statistics

**Contains:**
- **Attributes** (Physical, Social, Mental)
  - Strength, Dexterity, Stamina
  - Charisma, Manipulation, Appearance
  - Intelligence, Wits, Resolve
- **Abilities** (Talents, Skills, Knowledges)
  - Organized by category
  - Dot counters for values
  - Specialties support
- **Advantages**
  - Willpower, Virtues, Renown, Quintessence, etc.
  - Varies by character type
- **Health Levels**
  - Bashing, Lethal, Aggravated damage tracking

**How to use:**
- Click dots to set attribute/ability values
- Right-click dots to clear values
- Click ability names to roll dice
- Advantages appear automatically based on your Splat Item

## ✅ Powers Tab

**Purpose:** Character powers and supernatural abilities

**Contains:**
- **Vampire**: Disciplines, Paths, Combination Disciplines, Rituals
- **Werewolf**: Gifts (organized by rank), Rites, Shapes
- **Mage**: Spheres, Rotes
- **Other types**: Type-specific powers

**How it works:**
- Powers are **dynamically detected** based on what's on your character
- System automatically groups powers by type
- Hierarchical powers (Disciplines with powers, Gifts by rank) are organized automatically
- Only power types you actually have are shown

**How to use:**
- Drag **Power items** from compendiums onto your character
- Powers automatically appear in the correct sections
- Click power names to roll or view details
- Powers are organized hierarchically (parent powers with child powers)

## ✅ Combat Tab

**Purpose:** Combat-related information

**Contains:**
- **Natural Weapons** (claws, fangs, etc.)
- **Melee Weapons**
- **Ranged Weapons**
- **Armor**
- **Movement** and combat stats
- **Conditions** and status effects

**How to use:**
- Drag weapon and armor items onto your character
- Weapons appear in appropriate sections
- Click weapon names to roll attacks
- Armor provides automatic protection bonuses

## ✅ Gear Tab

**Purpose:** Equipment and items

**Contains:**
- General equipment
- Containers (backpacks, etc.)
- Items with special properties
- Magical items (if applicable)

**How to use:**
- Drag items from compendiums or create new ones
- Organize items in containers
- Items can have special properties and bonuses

## ✅ Features Tab

**Purpose:** Backgrounds, Merits, Flaws, and other features

**Contains:**
- **Backgrounds** (Resources, Contacts, Allies, etc.)
- **Merits** and **Flaws**
- **Splat-specific features** (like werewolf shapes)
- **Custom features** you create

**How to use:**
- Drag feature items onto your character
- Features can have values (dots) and descriptions
- Some features are added automatically by Splat Items
- Create custom features for unique character elements

## ✅ Effects Tab

**Purpose:** Active effects and conditions

**Contains:**
- Active status effects
- Temporary bonuses/penalties
- Conditions affecting the character
- Spell effects (if applicable)

**How to use:**
- Effects are typically added automatically by the system
- Some effects come from powers or items
- Effects can modify attributes, abilities, or other stats

## ✅ Settings Tab

**Purpose:** Character-specific settings and configuration

**Contains:**
- **Era settings** (Modern, Dark Ages, Victorian, etc.)
- **Variant settings** (character type variants)
- **Display options** (what's visible on the sheet)
- **Game-specific settings** (rules variations)
- **Permission settings** (who can view/edit)

**How to use:**
- Adjust settings to match your game
- Some settings are set automatically by Splat Items
- Customize visibility and permissions as needed

---

# Working with Splat Items

Splat Items are **essential** for PC Actor. They define your character type and configure the sheet.

### What Splat Items Do

**Automatic Configuration:**
- ✅ Set character type (Vampire, Werewolf, Mage, etc.)
- ✅ Add all necessary abilities
- ✅ Add all necessary advantages (Willpower, Virtues, etc.)
- ✅ Configure bio fields for your character type
- ✅ Set character settings (health, attributes, etc.)
- ✅ Add splat-specific features (like werewolf shapes)

## How to Add a Splat Item

1. **Find a Splat Item:**
   - Open Compendium Packs (📚 icon)
   - Look for compendiums containing Splat Items
   - Common locations: System compendiums for each character type

2. **Add to Character:**
   - Drag the Splat Item onto your PC Actor sheet
   - A notification confirms the splat was added
   - The sheet automatically reconfigures

3. **Verify:**
   - Check that abilities appear in the Stats tab
   - Check that advantages appear (Willpower, etc.)
   - Check that splat-specific bio fields appear in the Bio tab

## Changing Splat Items

**⚠️ Important:** Changing splat items will reset many character settings!

**What happens:**
- Old abilities, advantages, and features are removed
- New ones from the new splat are added
- Bio fields change to match the new splat
- Character settings are reset

**Before changing:**
- Export or backup your character
- Note any customizations you want to preserve
- Be aware that many settings will be lost

**See [wiki-splat-mb.md](wiki-splat-mb.md) for detailed information about Splat Items.**

---

# Tips and Best Practices

## ✅ 1. **Always Add Splat Item First**

**Recommended workflow:**
1. Create new PC Actor
2. Add Splat Item immediately
3. Then customize abilities, add powers, etc.

**Why:** The Splat Item sets up everything your character needs. Adding it first prevents conflicts and ensures all features work correctly.

## ✅ 2. **Use Compendium Splat Items**

**Best practice:**
- Use Splat Items from system compendiums when possible
- These are usually the most complete and up-to-date
- Custom Splat Items work, but require more setup

## ✅ 3. **Understand Tab Organization**

**Tab structure:**
- **Bio**: Roleplaying information
- **Stats**: Core mechanics (attributes, abilities, health)
- **Powers**: Supernatural abilities
- **Combat**: Weapons and combat stats
- **Gear**: Equipment
- **Features**: Backgrounds, merits, flaws
- **Effects**: Active conditions
- **Settings**: Configuration

**Tip:** Familiarize yourself with where different information lives. This makes character management much easier.

## ✅ 4. **Powers Are Dynamic**

**How it works:**
- PC Actor automatically detects what powers you have
- Powers are organized by type automatically
- You don't need to manually configure power sections
- Just add Power items and they appear in the right place

**Benefit:** More flexible than legacy sheets. You can mix power types if your game allows it.

## ✅ 5. **Use Drag and Drop**

**Efficient workflow:**
- Drag items from compendiums directly onto your sheet
- Works for: Splat Items, Powers, Weapons, Armor, Features, etc.
- System automatically handles placement and configuration

## ⚠️ 6. **Backup Before Major Changes**

**When to backup:**
- Before changing Splat Items
- Before major character revisions
- Before trying experimental configurations

**How to backup:**
- Export character as JSON
- Use Foundry's export feature
- Keep copies of important characters

## ✅ 7. **Check Feature Support**

**Current status:**
- Mortal: ✅ Fully supported
- Vampire: ✅ Mostly complete
- Werewolf: ⚠️ Some combat features pending
- Mage: ⚠️ Some stats/powers features pending

**Before committing:**
- Check if your character type is fully supported
- Test important features before starting a campaign
- Use legacy sheets if you need specific features not yet in PC Actor

---

# Troubleshooting

## ❌ Character Sheet Looks Empty

**Problem:** After creating a PC Actor, the sheet appears empty or incomplete.

**Possible causes and solutions:**

| Issue | Solution |
|-------|----------|
| No Splat Item added | Add a Splat Item to configure your character type |
| Sheet not rendered | Try closing and reopening the sheet |
| Permissions issue | Check that you have permission to view the actor |

## ❌ Abilities or Advantages Missing

**Problem:** Expected abilities or advantages don't appear on your character.

**Possible causes and solutions:**

| Issue | Solution |
|-------|----------|
| Splat Item not added | Add the appropriate Splat Item for your character type |
| Wrong Splat Item | Verify you're using the correct Splat Item |
| Incomplete Splat Item | Check if the Splat Item has all expected content |
| Not part of base splat | Some abilities might need to be added manually |

## ❌ Powers Not Appearing Correctly

**Problem:** Powers don't show up or are organized incorrectly.

**Possible causes and solutions:**

| Issue | Solution |
|-------|----------|
| Powers not added | Drag Power items onto your character |
| Wrong power type | Verify powers match your character type |
| Parent power missing | Some powers require parent powers (e.g., Discipline powers need Disciplines) |
| Sheet needs refresh | Try closing and reopening the sheet |

## ❌ Bio Fields Not Showing

**Problem:** Splat-specific bio fields don't appear in the Bio tab.

**Possible causes and solutions:**

| Issue | Solution |
|-------|----------|
| Splat Item not added | Add a Splat Item to enable splat-specific fields |
| Wrong tab | Make sure you're on the Bio tab |
| View permissions | Check that you have permission to view bio information |
| Fields hidden | Some fields might be hidden based on view settings |

## ❌ Can't Edit Character

**Problem:** Unable to make changes to the character sheet.

**Possible causes and solutions:**

| Issue | Solution |
|-------|----------|
| No edit permission | Check actor permissions in Foundry |
| Sheet locked | Some sheets can be locked - check lock status |
| Limited actor | Limited actors have restricted editing |
| Wrong user role | Verify you have the appropriate user role |

## ❌ Sheet Performance Issues

**Problem:** Sheet is slow to load or respond.

**Possible causes and solutions:**

| Issue | Solution |
|-------|----------|
| Too many items | Large numbers of items can slow the sheet |
| Browser performance | Try a different browser or clear cache |
| Foundry version | Ensure you're using a compatible Foundry version |
| System version | Update to the latest system version |

---

# Summary

PC Actor is the **modern character sheet system** for World of Darkness in Foundry VTT. It provides a unified interface for all character types, configured through Splat Items.

**Key Points:**

| Point | Description |
|-------|-------------|
| ✅ **Universal System** | One sheet type for all character types |
| ✅ **Splat-Based** | Character type configured via Splat Items |
| ✅ **Modern Architecture** | Built on Foundry's latest sheet system |
| ✅ **Future-Proof** | Will continue to be supported in future Foundry versions |
| ⚠️ **Migration Status** | Some character types have partial feature support |

**Getting Started:**
1. Create a **PC Actor**
2. Add a **Splat Item** to define character type
3. Customize your character
4. Add powers, equipment, and features as needed

**Tabs Overview:**
- **Bio**: Character background and roleplaying info
- **Stats**: Attributes, abilities, advantages, health
- **Powers**: Supernatural abilities (dynamically organized)
- **Combat**: Weapons, armor, combat stats
- **Gear**: Equipment and items
- **Features**: Backgrounds, merits, flaws
- **Effects**: Active conditions
- **Settings**: Character configuration

**Remember:**
- ✅ Always add Splat Item first
- ✅ Use compendium Splat Items when possible
- ✅ Powers are automatically organized
- ⚠️ Backup before changing Splat Items
- ⚠️ Check feature support for your character type

PC Actor provides a **flexible, modern, and future-proof** way to create and manage World of Darkness characters in Foundry VTT!

