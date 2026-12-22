# Changelog

## Fix of v7.7

### General Additions
- Updating the system no longer scans every Actor, Item and compendium in the world when nothing in them needs to change, which keeps the world database from growing after an update. [#1546](https://github.com/JohanFalt/Foundry_WoD20/issues/1546)
- Legacy Actors are no longer rewritten every time the GM logs in, only when the system has something to change in them. [#1546](https://github.com/JohanFalt/Foundry_WoD20/issues/1546)
- [PC Actor] Powers of every type except Charms can use any rollable Advantage of the character, including custom ones, as well as Renown and the Hunter Virtues, in either dice slot. [#831](https://github.com/JohanFalt/Foundry_WoD20/issues/831)
- [PC Actor] A GM or Assistant GM can update a Power on a character from its compendium source, choosing which of the description, system text, difficulty and dice pool (dice, bonus and rollable) to replace, and the button is disabled when the Power has no compendium source. [#1539](https://github.com/JohanFalt/Foundry_WoD20/pull/1539), [#1549](https://github.com/JohanFalt/Foundry_WoD20/pull/1549)
- [PC Actor] Powers that are not on a character offer the Renown, Virtues and Hunter Virtues of their own game, read from the splat compendium (including a Demon's own Conviction and Changing Breed Renown), and a trait the character lacks is shown as Not set and rolls no dice. [#1548](https://github.com/JohanFalt/Foundry_WoD20/pull/1548), [#1550](https://github.com/JohanFalt/Foundry_WoD20/pull/1550)

### General Bugs
- Numina powers no longer show an unused Ability field on the item sheet when another module replaces the Handlebars "and" helper.
- Power roll selectors show each Virtue and Glamour once with the correct name, and Path is listed under Advantages in both selectors. [#831](https://github.com/JohanFalt/Foundry_WoD20/issues/831), [#1542](https://github.com/JohanFalt/Foundry_WoD20/pull/1542)
- The roll dialogs for magic items and Other Traits list each specialty once instead of repeating it when an option is changed.
- [PC Actor] Abilities no longer all show the missing specialty warning when another module replaces the Handlebars "and" helper.
- [PC Actor] Power rolls can use the Conviction of a Demon, power rows and roll dialogs show the Virtue names of the character, and saving a Power no longer resets a dice choice that is not offered for its owner. [#1547](https://github.com/JohanFalt/Foundry_WoD20/pull/1547)
- [PC Actor] Power rows show the name of a custom Advantage or Renown used in the roll instead of its id, and so do magic items in Gear.
- [PC Actor] The roll dialog opens again for Other Traits that use an Ability with a specialty.

### Hunter Bugs
- [PC Actor] Mercy, Vision and Zeal now add their permanent rating to Edge and Other Trait rolls instead of a single die. [#1540](https://github.com/JohanFalt/Foundry_WoD20/issues/1540)

### Mummy Bugs
- [PC Actor] Hekau powers with an Ability in the first dice slot now add the dice from that Ability to the roll.

### Werewolf Bugs
- [PC Actor] Other Trait rolls using Renown, including the Changing Breed Renown traits, now roll the permanent Renown rating. [#1543](https://github.com/JohanFalt/Foundry_WoD20/issues/1543)



## Fix of v7.6

### General Additions

- Spirit Charms can roll bashing, lethal or aggravated damage instead of a power test. [#478](https://github.com/JohanFalt/Foundry_WoD20/issues/478)
- An Attribute bonus can now target All Physical, All Social or All Mental Attributes. [#1275](https://github.com/JohanFalt/Foundry_WoD20/issues/1275)
- [PC Actor] A button on the Stats tab shows the Attribute and Ability specialties under each trait. [#1339](https://github.com/JohanFalt/Foundry_WoD20/issues/1339)
- [PC Actor] New setting "Use printed sheet order" under Settings, Abilities lists the Abilities in the order of the printed character sheet. [#1394](https://github.com/JohanFalt/Foundry_WoD20/issues/1394)

### Mage Additions

- [PC Actor/Legacy] Cast Spell chat cards have a Reroll button that repeats the roll without spending more Willpower or Quintessence. [#1481](https://github.com/JohanFalt/Foundry_WoD20/issues/1481)

### Vampire Additions

- [PC Actor/Legacy] Vampires of the 14th to 16th generation now have a Blood Pool of 10 and the sheet shows the most blood that can be used at a full pool. [#973](https://github.com/JohanFalt/Foundry_WoD20/issues/973)

### Werewolf Additions

- [PC Actor] Gifts on the PC sheet can have an optional category and are grouped by that category within each rank. [#1381](https://github.com/JohanFalt/Foundry_WoD20/issues/1381)

### Exalted Additions

- [PC Actor] Aspects can be linked to a shapeform on the aspect sheet and turn on or off with that form.

### General Bugs

- Flat movement bonuses are now added before movement multipliers, so Walk 7 with +2 and x3 gives 27. [#1524](https://github.com/JohanFalt/Foundry_WoD20/pull/1524)
- A Spray attack against a single target now applies half of the attack successes, as in the rules. [#1526](https://github.com/JohanFalt/Foundry_WoD20/pull/1526)
- Renaming an Item no longer removes secret blocks or other rich text from its description and details. [#1532](https://github.com/JohanFalt/Foundry_WoD20/issues/1532)
- Renaming a legacy Actor no longer changes biography and other rich-text fields that were not edited. [#1535](https://github.com/JohanFalt/Foundry_WoD20/issues/1535)
- [PC Actor] Dropping a Splat with an Ability that cannot be found now shows an error and leaves the actor unchanged. [#1508](https://github.com/JohanFalt/Foundry_WoD20/issues/1508)
- [PC Actor Exalted] Aspects are now listed on the Power tab.
- [Creature] Rites are now shown on the legacy Creature sheet. [#1218](https://github.com/JohanFalt/Foundry_WoD20/issues/1218)

## Fix of v7.5 

### General Additions

- Movement bonuses can now add a flat value, such as +2 Walk, as well as multiply, and can be negative. Walk, Jog and Run never go below zero. [#1488](https://github.com/JohanFalt/Foundry_WoD20/issues/1488), [PR #1509](https://github.com/JohanFalt/Foundry_WoD20/pull/1509)</a>

- There are a new setting to handle the wound penalty (Game settings -> Rolling dice rules) for damage rolls it is now split into one for melee and natural weapons and one for ranged weapons. Existing worlds keep their current choice for both. [#11173](https://github.com/JohanFalt/Foundry_WoD20/issues/1173), [PR #1510](https://github.com/JohanFalt/Foundry_WoD20/pull/1510)

- By adding bonus items or adding the bonus on the itemn iself melee or ranged weapons can have their own attack dice and difficulty bonuses. Each one is ticked by default on the weapon, and you can change the tick for a single attack in the attack dialog. [#575](https://github.com/JohanFalt/Foundry_WoD20/issues/575), [PR #1519](https://github.com/JohanFalt/Foundry_WoD20/pull/1519)

- [PC Actor] The attack roll bonus can be edited before rolling damage for single-target attacks, so you can lower the bonus successes used as damage dice. Spray is unchanged. [#843](https://github.com/JohanFalt/Foundry_WoD20/issues/843), [PR #1511](https://github.com/JohanFalt/Foundry_WoD20/pull/1511)


### Vampire Additions

- A vampire never rolls more Self-Control dice in a frenzy check than the blood left in the Blood Pool. The chat card shows when the limit applies. [#1517](https://github.com/JohanFalt/Foundry_WoD20/issues/1517), [PR #1520](https://github.com/JohanFalt/Foundry_WoD20/pull/1520)

- Vampires, including Kindred of the East, now take half of the bashing damage left after soak, rounded down. The chat card and the health track show the same result. [#1516](https://github.com/JohanFalt/Foundry_WoD20/issues/1516), [PR #1518](https://github.com/JohanFalt/Foundry_WoD20/pull/1518)


### General Changes

- The legacy actor sheets are now marked as deprecated in every language, the same way as in English.

- [PC Actor] Added a warning when you drop an item, such as a template, on an actor you do not have permission to edit. You need to be the owner of the actor or a GM.


### General Bugs

- [PC Actor] Fixed the Virtues headline and dots overlapping the headline below them, such as Glory, on actors that show both Virtues and Renown.

- [PC Actor] Fixed changing template on an actor that already has one, which did nothing after you confirmed the warning.

- [PC Actor] Fixed when installing a template by drag and drop, which could leave the actor without its template item. Replacing a template no longer fails, and a missing compendium no longer stops the import. [PR #1512](https://github.com/JohanFalt/Foundry_WoD20/pull/1512)

- [PC Actor] Fixed a custom template's Power limit being set to its Ability limit when the template was installed. Existing PCs keep their current values. [PR #1513](https://github.com/JohanFalt/Foundry_WoD20/pull/1513)


## Fix of v7.4

### General Additions

- PC Actor: Added Augment Attributes, opened from the macro icons when the character has a visible Blood Pool. Temporarily raise Strength, Dexterity or Stamina with +/- and reset them with "Reset all". [#1366](https://github.com/JohanFalt/Foundry_WoD20/issues/1366)
- PC Actor: Added Bio tab visibility settings. Choose per field whether Limited players and Observers can see Nature, Demeanor, Concept, Derangement, Appearance, Background and template fields. [#1506](https://github.com/JohanFalt/Foundry_WoD20/issues/1506)
- Creature: Spirit natural attacks (Melee Weapon) can now use Rage or Willpower as the attack attribute. [#1500](https://github.com/JohanFalt/Foundry_WoD20/issues/1500)

### General Bugs

- PC Actor: Fixed attribute dots disappearing from the sheet when an attribute is above 9. [#1503](https://github.com/JohanFalt/Foundry_WoD20/issues/1503)
- PC Actor: Fixed Blood Pool being displayed in rows of 12 instead of rows of ten when the maximum is above ten. [#1498](https://github.com/JohanFalt/Foundry_WoD20/issues/1498)

## Fix of v7.3

### General Additions

* PC Actor: New template - Wraith.

* PC Actor: New template - Mummy.

* PC Actor: New template - Exalted vs WoD.


## Fix of v7.2

### General Additions

* PC Actor: Added so you now can set what type of damage you soak on a form\. [#1452](https://github.com/JohanFalt/Foundry_WoD20/issues/1452)

* PC Actor: Any description in a shape can now be seen in the form's box.

* PC Actor: A template can now set if a feature is to be placed on the power or the notes tap.

* PC Actor: If the sheet is not a werewolf - if a shape has a roll set to it, that will be prompt as you shift\. [#1379](https://github.com/JohanFalt/Foundry_WoD20/issues/1379)

* PC Actor: If when you set up a power on a sheet, the sheet picks up all advantages that the sheet has and present them as well as potential additions to the pool\. [#1426](https://github.com/JohanFalt/Foundry_WoD20/issues/1426)

* You can now drag bonus items to world/sheet items\. [#1028](https://github.com/JohanFalt/Foundry_WoD20/issues/1028)

* You can now add bonuses to Willpower rolls\. [#1430](https://github.com/JohanFalt/Foundry_WoD20/issues/1430)

* In combat as you roll soak a new box has been added - Incoming damage. That will act as the number needed to soak and if not all damage is soaked health levels are filled automatically as according to the rules\. [#1452](https://github.com/JohanFalt/Foundry_WoD20/issues/1452)

* You can now add bonus dices to power rolls\. [#1148](https://github.com/JohanFalt/Foundry_WoD20/issues/1148)

* New system setting: if a ability doesn't have speciality then 10s explode\. [#1422](https://github.com/JohanFalt/Foundry_WoD20/issues/1422)


### DtF Additions

* PC Actor: New template - Demon.

* PC Actor: New template - Earthbound.

* PC Actor: New template - Thrall.

* PC Actor: High-lighed what apocalyptic forms are low/high tormented in the graphics.

* PC Actor: Added relics as gear items.

* Added system setting for what Low/High torment rules are used and if you want to use them or not. Default is not to use.

* When you roll to use a Lore, it checks your successes if an unwilling high torment effect will happen or not depending on what system setting is set\. [#1450](https://github.com/JohanFalt/Foundry_WoD20/issues/1450)


### HtR Additions

* PC Actor: New template - Hunter.


### MtA Additions

* PC Actor: Sheet now handle customized spheres\. [#1416](https://github.com/JohanFalt/Foundry_WoD20/issues/1416)


### VtA Additions

If check for frenzy and frenzy fails the frenzy condition is automatically checked\. [#1453](https://github.com/JohanFalt/Foundry_WoD20/issues/1453)


### WtA Additions

* If check for frenzy and frenzy fails the frenzy condition is automatically checked\. [#1453](https://github.com/JohanFalt/Foundry_WoD20/issues/1453)


### General Bugs

* PC Actor: A shape's selected icons and images wasn't displayed correctly of the sheet's token.

* PC Actor: If a sheet had more dots than 6 the graphics held up poorly so, if you allow more than 6 dots, dots are not shown, instead boxes are used\. [#1409](https://github.com/JohanFalt/Foundry_WoD20/issues/1409)

* Fixed the sending of Willpower in rolls, as you mark it - it now, again removes one temporary willpower from the sheet\. [#1451](https://github.com/JohanFalt/Foundry_WoD20/issues/1451)

* Fixed gear items - if no description or bonus existed it still showed an activated expend icon.


### WtA Bugs

* Fetishes has a set difficulty of 6 instead of their gnosis rating\. [#1431](https://github.com/JohanFalt/Foundry_WoD20/issues/1431)

## Fix of v7.1

### General Additions

* PC Actor - templates can now hold biography fields and textareas\. [#1384](https://github.com/JohanFalt/Foundry_WoD20/issues/1384) 

* Added a world setting that let you ignore net successes from attack rolls when calculating damage\.


### CtD Additions

* PC Actor - Added Changeling template in the WoD compendium.\. [#673](https://github.com/JohanFalt/Foundry_WoD20/issues/673)

* PC Actor - Added Dark-kin, Dauntain, Hsien, Inanimae, Menehune, Nunnehi and Thallain template in the WoD compendium\.  

* PC Actor - Added Enchanted template in the WoD compendium\. 

* PC Actor - Since Realms now is an item you can add/remove any realms you need\. 


### WtA Additions

* PC Actor - Added Changing breed templates in the WoD compendium. Ajaba, Ananasi, Baset, Corax, Gurahl, Kitsune, Mokolé, Nagah, Nuwisha, Ratkin and Rokea\.

* PC Actor - Added Lost Changing breed templates in the WoD compendium. Apis, Camazotz and Grondr\.

* PC Actor - Added Savage age Changing breed templates in the WoD compendium. Garou, Anupa-Ba-El, Apis, Ceilican, Grondr, Khara, Naghaluu, Saksom Aknami, Wlewa and Human\.


### VtM Additions

* PC Actor - Added a world setting that let you decide if virtues are to follow generation trait rating or not\.


### General Bugs

* PC Actor - Fixed altering health levels in Settings\. [#1398](https://github.com/JohanFalt/Foundry_WoD20/issues/1398)

* PC Actor - Fixed so you can alter temporary advantages while the sheet is locked\. [#1380](https://github.com/JohanFalt/Foundry_WoD20/issues/1380) 

* PC Actor - Fixed save world settings.


### WtA Bugs

* PC Actor - Rank name not visible\. [#1367](https://github.com/JohanFalt/Foundry_WoD20/issues/1367) 


### MtA Bugs

* PC Actor - If a rote had a very long description that ruined the graphics\. [#1354](https://github.com/JohanFalt/Foundry_WoD20/issues/1354) 


## Fix of v7.0

### General Additions

* Support Foundry v14.

### General Bugs

* Fixed problems with Dark Ages ranged weapons
* Fixed the dodge modifier

### MtA Bugs 

* You can now roll rotes on PC Actors.


## Fix of v6.0

### General Additions

* Added [PC Actor](https://github.com/JohanFalt/Foundry_WoD20/wiki/PC-Actor)\. [#1293](https://github.com/JohanFalt/Foundry_WoD20/issues/1293)
* PC Actor uses the Foundry data-model and V2 system\.
* Added PC Actor [splat item](https://github.com/JohanFalt/Foundry_WoD20/wiki/Item:-Splat) \- Mortal\. [#1248](https://github.com/JohanFalt/Foundry_WoD20/issues/1248)
* Added PC Actor splat item \- Vampire \(all former eras\)\. [#1249](https://github.com/JohanFalt/Foundry_WoD20/issues/1249)
* Added PC Actor splat item \- Werewolf \(all former eras\)\. [#1259](https://github.com/JohanFalt/Foundry_WoD20/issues/1259)
* Added PC Actor splat item \- Mage \(all former eras\)\. [#1260](https://github.com/JohanFalt/Foundry_WoD20/issues/1260)
* Added PC Actor variant support for \- \(mortal\) kinfolk, ghoul and sorcerer\. [#1276](https://github.com/JohanFalt/Foundry_WoD20/issues/1276)
* Added PC Actor variant support for \- \(vampire\) kindred of the east\. [#1276](https://github.com/JohanFalt/Foundry_WoD20/issues/1276)
* Added Ability item for PC Actor\. [#1167](https://github.com/JohanFalt/Foundry_WoD20/issues/1167)
* Added Advantage item for PC Actor\. [#1185](https://github.com/JohanFalt/Foundry_WoD20/issues/1185)
* Added system compendium for PC Actor character creation\. [#1179](https://github.com/JohanFalt/Foundry_WoD20/issues/1179)
* Added to PC Actor when created the game selecteds list of 'abilities that always have speciality' is automatically configurated on the sheet\. [#1247](https://github.com/JohanFalt/Foundry_WoD20/issues/1247), [#1153](https://github.com/JohanFalt/Foundry_WoD20/issues/1153)
* Added to PC Actor to be able to use all powers\. [#1113](https://github.com/JohanFalt/Foundry_WoD20/issues/1113), [#1239](https://github.com/JohanFalt/Foundry_WoD20/issues/1239)
* Added to PC Actor to be able to use all advantages\. [#1107](https://github.com/JohanFalt/Foundry_WoD20/issues/1107), [#1239](https://github.com/JohanFalt/Foundry_WoD20/issues/1239)
* Added to PC Actor where you can choose a svg-file to be the "shape"-icon\. When you shift to that form the svg-icon gets added to your token\. [#1034](https://github.com/JohanFalt/Foundry_WoD20/issues/1034)
* All PC Actor can have shapes\. [#828](https://github.com/JohanFalt/Foundry_WoD20/issues/828)
* All PC Actors lists all gifts present not only those that match the rank\. [#1217](https://github.com/JohanFalt/Foundry_WoD20/issues/1217)
* Added [API for PC Actor](https://github.com/JohanFalt/Foundry_WoD20/wiki/Feature:-API)\. [#1293](https://github.com/JohanFalt/Foundry_WoD20/issues/1293)
* Added support for [Drag and Drop](https://github.com/JohanFalt/Foundry_WoD20/wiki/Feature:-Drag-and-drop-between-Actors) between PC Actor and legacy actor sheets\. [#1267](https://github.com/JohanFalt/Foundry_WoD20/issues/1267)
* New bonus type: Frenzy difficulty and dice bonus\. [#1277](https://github.com/JohanFalt/Foundry_WoD20/issues/1277)
* New bonus type: Attack roll difficulty and dice bonus\. [#1277](https://github.com/JohanFalt/Foundry_WoD20/issues/1277)
* New bonus type: Attribute fixed value\. [#1264](https://github.com/JohanFalt/Foundry_WoD20/issues/1264)
* Addition to Movement bonus: possible to use fractions\. [#1301](https://github.com/JohanFalt/Foundry_WoD20/issues/1301)
* Addition to Soak bonus: possible to limit what damage type the bonus adds to\. [#1281](https://github.com/JohanFalt/Foundry_WoD20/issues/1281)
* Additional world settings: instead of the normal \+1 success when spending willpower you can now get \+3 dice\. [#1089](https://github.com/JohanFalt/Foundry_WoD20/issues/1089)

### WtA Additions

* Support for Werewolf Savage Age added \(PC Actor only\)\.

### General Changes

* PC Actor's abilities can now be set to always have a speciality\. [#1227](https://github.com/JohanFalt/Foundry_WoD20/issues/1227)
* PC Actor's abilities are now not constrained by a certain type, you set what type of ability it is in its setting\. [#1105](https://github.com/JohanFalt/Foundry_WoD20/issues/1105)
* Dark Mode setting now follows the settings of Foundry\. [#1157](https://github.com/JohanFalt/Foundry_WoD20/issues/1157)
* Added so you can increase the penalty of the rule of '1' in the world setting, new setting are 'not use', \-1, \-2 and \-3 successes\. [#1069](https://github.com/JohanFalt/Foundry_WoD20/issues/1069)
* Fixed so created powers like Disciplines are read from compendiums as well when you connect them to the connected powers\. [#1040](https://github.com/JohanFalt/Foundry_WoD20/issues/1040)

### VtM Changes

* Discipline paths has been removed from the system and these have been converted to normal disciplines\. [#1261](https://github.com/JohanFalt/Foundry_WoD20/issues/1261)

### WtA Changes

* Auspice is now calculated in rage rolls\. [#1106](https://github.com/JohanFalt/Foundry_WoD20/issues/1106)

### MtA Changes

* PC Actor now supports Arete 5\+\. [#1152](https://github.com/JohanFalt/Foundry_WoD20/issues/1152)

### General Bug Fixes

* Fixed so you can remove a secondary ability in the edit ability dialog and not only in the Setting tab\. [#1270](https://github.com/JohanFalt/Foundry_WoD20/issues/1270)
* Fixed the not use splat font world setting to override the sheet settings\. [#1174](https://github.com/JohanFalt/Foundry_WoD20/issues/1174)
* Fixed graphical problem in chat\. [#1273](https://github.com/JohanFalt/Foundry_WoD20/issues/1273)

### MtA Bug Fixes

* Fixed arete rolls from getting cleared\. [#1283](https://github.com/JohanFalt/Foundry_WoD20/issues/1283)
* Fixed difficulty calculations when dealing with spirit gauntlet when casting spells\. [#1224](https://github.com/JohanFalt/Foundry_WoD20/issues/1224)
* Fixed graphical problem when you unfolded a rote's description \(on PC Actor only\)\. [#1225](https://github.com/JohanFalt/Foundry_WoD20/issues/1225)
* Fixed problem with showing Rote description\. [#1155](https://github.com/JohanFalt/Foundry_WoD20/issues/1155)


### CtD Bug Fixes

* Fixed problem of viewing type of Cantrip in the list. [#1300](https://github.com/JohanFalt/Foundry_WoD20/issues/1300)


## Fix of v5.0

### General Additions

- Support Foundry v13. [#1151](https://github.com/JohanFalt/Foundry_WoD20/issues/1151), [#1144](https://github.com/JohanFalt/Foundry_WoD20/issues/1144), [#1140](https://github.com/JohanFalt/Foundry_WoD20/issues/1140), [#1133](https://github.com/JohanFalt/Foundry_WoD20/issues/1133), [#1128](https://github.com/JohanFalt/Foundry_WoD20/issues/1128), [#1121](https://github.com/JohanFalt/Foundry_WoD20/issues/1121), [#1111](https://github.com/JohanFalt/Foundry_WoD20/issues/1111), [#1073](https://github.com/JohanFalt/Foundry_WoD20/issues/1073), [#1072](https://github.com/JohanFalt/Foundry_WoD20/issues/1072), [#1071](https://github.com/JohanFalt/Foundry_WoD20/issues/1071), [#1070](https://github.com/JohanFalt/Foundry_WoD20/issues/1070), [#1061](https://github.com/JohanFalt/Foundry_WoD20/issues/1061)
- Added an ammonition counter for Ranged Weapons. [#1108](https://github.com/JohanFalt/Foundry_WoD20/issues/1108)
- Added support for [Drag and Drop](https://github.com/JohanFalt/Foundry_WoD20/wiki/Feature:-Drag-and-drop-between-Actors) - <img src="https://github.com/user-attachments/assets/efb4eca0-94c8-4233-a35d-750486a0148e" height="15px"> - between Actor sheets. [#602](https://github.com/JohanFalt/Foundry_WoD20/issues/602)


### General Changes

- Spanish language updated.
- You can now change an Item's image for images on the Foundry system folder. [#1134](https://github.com/JohanFalt/Foundry_WoD20/issues/1134)
- Dice images now uses svg-images. [#1137](https://github.com/JohanFalt/Foundry_WoD20/issues/1137)
- General roll are now moved to the Globe-icon by the chat <img src="https://github.com/user-attachments/assets/cb32e078-53cd-49bc-837c-c66ef4acc748" height="15px"> replacing the d10-icon. [#1073](https://github.com/JohanFalt/Foundry_WoD20/issues/1073)
- Tooltip has been reworked. <img src="https://github.com/user-attachments/assets/6987eb32-26ca-448c-8432-9d82ec148261" height="15px"> opens the description and bonus listing of an Item showing the text under the Item itself. <img src="https://github.com/user-attachments/assets/fdc93efd-584b-4412-8ab8-a42eb7ee6b7f" height="15px"> closes the description again. [#1145](https://github.com/JohanFalt/Foundry_WoD20/issues/1145)
- Reworked how powers are listed on Actors. [#1150](https://github.com/JohanFalt/Foundry_WoD20/issues/1150)


### MtA Changes

- You can now see the Specialties you have set when casting spells. [#1138](https://github.com/JohanFalt/Foundry_WoD20/issues/1138)
- Made minor changes to the graphics of Spellcasting dialog. [#1151](https://github.com/JohanFalt/Foundry_WoD20/issues/1151)


### General Bug Fixes

- If you have an unlinked Token its sheet didn't got updated as it should. [#1135](https://github.com/JohanFalt/Foundry_WoD20/issues/1135)
- The delete button was not displayed correctly in the Effect tab. [#1140](https://github.com/JohanFalt/Foundry_WoD20/issues/1140)


### WtA Bug Fixes

- If using Composure + Reolve for Willpower that broke Spirit variants. [#840](https://github.com/JohanFalt/Foundry_WoD20/issues/840)


### VtM Bug Fixes

- If you have set a Custom Path this is now displayed correctly in chat. [#1079](https://github.com/JohanFalt/Foundry_WoD20/issues/1079)


### DtF Bug Fixes

- Earthbound variants now display Appocalyptic Forms correctly. [#1143], [#1142](https://github.com/JohanFalt/Foundry_WoD20/issues/1143)


## Fix in 4.2.0

### General Additions

- New Sheet: [Exalted vs WoD](https://holdenshearer.wordpress.com/2021/10/26/exalted-vs-world-of-darkness-revised/). [#904](https://github.com/JohanFalt/Foundry_WoD20/issues/904)

- New Sheet: Mummy the Resurrection Revised. [#140](https://github.com/JohanFalt/Foundry_WoD20/issues/140), [#878](https://github.com/JohanFalt/Foundry_WoD20/issues/878), [#1007](https://github.com/JohanFalt/Foundry_WoD20/issues/1007)

- New Variant Mortal Sheet: Opheus. [#907](https://github.com/JohanFalt/Foundry_WoD20/issues/907)

- New Variant Mortal Sheet: Sorcerer 20th ed. [#391](https://github.com/JohanFalt/Foundry_WoD20/issues/391), [#880](https://github.com/JohanFalt/Foundry_WoD20/issues/880)

- New Variant VtM Sheet: Kindred of the East. [#503](https://github.com/JohanFalt/Foundry_WoD20/issues/503), [#926](https://github.com/JohanFalt/Foundry_WoD20/issues/926), [#983](https://github.com/JohanFalt/Foundry_WoD20/issues/983)

- New Variant Creature Sheet: Earthbound. [#959](https://github.com/JohanFalt/Foundry_WoD20/issues/959)

- Added new tab for all sheets: Effects. On this tab you can see all bonuses and edit these that the sheet has. [#916](https://github.com/JohanFalt/Foundry_WoD20/issues/916)

- Reworked how adding items to a sheet worked. Instead of using specified add buttons for each type of item you instead have a general add button down to the right on all tabs. [#935](https://github.com/JohanFalt/Foundry_WoD20/issues/935), [#1005](https://github.com/JohanFalt/Foundry_WoD20/issues/1005)

- Reworked how stat boxes was presented. [#966](https://github.com/JohanFalt/Foundry_WoD20/issues/966)

- The Dark Pack logo is now visible in the Foundry Game Settings. [#936](https://github.com/JohanFalt/Foundry_WoD20/issues/936)

- In the Sheet Settings you can now set what dice color the sheet is to use. [#914](https://github.com/JohanFalt/Foundry_WoD20/issues/914)

- Added in the Setting attribute tab so mortal and creature sheets can use Quintessence. [#931](https://github.com/JohanFalt/Foundry_WoD20/issues/931)

- Added new type of Bonus type where you can change the difficulty of your soak rolls. [#1012](https://github.com/JohanFalt/Foundry_WoD20/issues/1012)


### VtM Additions

- Support Classical Age and Age of Living Gods as new eras to the vampire sheet. [#912](https://github.com/JohanFalt/Foundry_WoD20/issues/912)

- Support 16th generation vampires. [#1009](https://github.com/JohanFalt/Foundry_WoD20/issues/1009)


### DtF Additions

- Added Compendium for Demon the Fallen handling Apocalyptic Forms. [#1015](https://github.com/JohanFalt/Foundry_WoD20/issues/1015)

- You can now see the total attribute values beside your base ones. [#994](https://github.com/JohanFalt/Foundry_WoD20/issues/994)


### Exalted vs WoD Additions

- Added Compendium for Exalted vs WoD handling Lunar Exalted character generation. [#989](https://github.com/JohanFalt/Foundry_WoD20/issues/989)

- Added Compendium for Exalted vs WoD handling Infernal Exalted character generation. [#991](https://github.com/JohanFalt/Foundry_WoD20/issues/991)

- Support Solar Exalted as variant sheet.

- Support Dragon-Born Exalted as variant sheet.

- Support Lunar Exalted as variant sheet.

- Support Sidereal Exalted as variant sheet.

- Support Abyssal Exalted as variant sheet.

- Support Infernal Exalted as variant sheet.

- Support Alchemical Exalted as variant sheet.

- Support Liminal Exalted as variant sheet.


### General Changes

- Reworked all Actor creations.

- Reworked how Tool tip works.

- As an item is created to a sheet it is automatically opened for edit.

- The macro icons to the right side of the sheet now uses the same color scheme as the buttons to the left side of the sheet. [#954](https://github.com/JohanFalt/Foundry_WoD20/issues/954), [#955](https://github.com/JohanFalt/Foundry_WoD20/issues/955)

- The gear tab now lists all different gear items in one lists and these items can be viewed on all sheets. [#833](https://github.com/JohanFalt/Foundry_WoD20/issues/833), [#934](https://github.com/JohanFalt/Foundry_WoD20/issues/934)

- The notes tab now lists all different features and traits in one lists. 

- The Health level bonus now gives you the opportunity to select what health level the bonus is to be add to and not only bruised level. [#1013](https://github.com/JohanFalt/Foundry_WoD20/issues/1013), [#977](https://github.com/JohanFalt/Foundry_WoD20/issues/977), [#978](https://github.com/JohanFalt/Foundry_WoD20/issues/978)

- All Actors with the old Spirit sheet has not been removed. [#940](https://github.com/JohanFalt/Foundry_WoD20/issues/940), [#942](https://github.com/JohanFalt/Foundry_WoD20/issues/942)

- Added design rules if the sheets gets too narrow. [#684](https://github.com/JohanFalt/Foundry_WoD20/issues/684)

- Widened the amount you can add or remove difficulty or bonus on Bonuses from +5/-5 to +10/-10. [#1014](https://github.com/JohanFalt/Foundry_WoD20/issues/1014)


### WtA Changes

- Changed how form modifiers are handled, the new way is by bonuses directly making them come up on the new Effect tab. [#918](https://github.com/JohanFalt/Foundry_WoD20/issues/918)


### DtF Changes

- Apocalyptic Forms now show their bonuses in the tool tip. [#968](https://github.com/JohanFalt/Foundry_WoD20/issues/968)

- On a newly created world Apocalyptic Forms are now not created by default.

- Apocalyptic Forms has been reworked to fit the new shapeshift system.


### CtD Changes

- Imbalance is now shown in the correct order. [#963](https://github.com/JohanFalt/Foundry_WoD20/issues/963), [#985](https://github.com/JohanFalt/Foundry_WoD20/issues/985), [#964](https://github.com/JohanFalt/Foundry_WoD20/issues/964)


### General Bug Fixes

- As you opened a power's sheet after it was created the color scheme that always was used was the mortal one. [#1002](https://github.com/JohanFalt/Foundry_WoD20/issues/1002)

- A player with viewing permission could roll any macro icons. [#986](https://github.com/JohanFalt/Foundry_WoD20/issues/886)

- If you spent a Willpower you added a success, but this is wrong according to the rules. You are to have minimum one success regardless number of '1's you roll. [#980](https://github.com/JohanFalt/Foundry_WoD20/issues/980)

- When you rolled Willpower you got the settings for wounded visible. [#962](https://github.com/JohanFalt/Foundry_WoD20/issues/962)

- Fixed so the different variant sheets now use the correct color schema. [#930](https://github.com/JohanFalt/Foundry_WoD20/issues/93096)

- Fixed problem with Ability bonuses on power rolls. [#921](https://github.com/JohanFalt/Foundry_WoD20/issues/921)

- Fixed problem where Ability difficulty bonus corrupted the power's difficulty. [#922](https://github.com/JohanFalt/Foundry_WoD20/issues/922)

- Fixed problem where Ability bonus was not calculated with power rolls at all. [#923](https://github.com/JohanFalt/Foundry_WoD20/issues/923)

- Fixed problem where Ability bonus didn't work on genereal rolls. [#919](https://github.com/JohanFalt/Foundry_WoD20/issues/919)

- Fixed problem where Movement Bonus wasn't added to movement calculations correctly. [#1021](https://github.com/JohanFalt/Foundry_WoD20/issues/1021)

- Fixed some graphical problems where items like feature, traits and powers showed some boxes it shouldn't before you had selected the item's type. 


### VtM Bug Fixes

- You could not set the correct bonus discipline level to a discipline based on your real generation. [#996](https://github.com/JohanFalt/Foundry_WoD20/issues/996), [#958](https://github.com/JohanFalt/Foundry_WoD20/issues/958), [#908](https://github.com/JohanFalt/Foundry_WoD20/issues/908)

- Fixed width on the Settings tab for ghouls. [#929](https://github.com/JohanFalt/Foundry_WoD20/issues/929)

- Fixed design for virtues for the ghoul variant sheet. [#927](https://github.com/JohanFalt/Foundry_WoD20/issues/927)

- Fixed so combination discipline use correct icon. [#933](https://github.com/JohanFalt/Foundry_WoD20/issues/933)


### WtA Bug Fixes

- In some cases the form bonuses wasn't correctly calculated. [#1009](https://github.com/JohanFalt/Foundry_WoD20/issues/1009)

- The frenzy menu didn't work properly in some cases. [#981](https://github.com/JohanFalt/Foundry_WoD20/issues/981)

- Changing breed's rank name was not visible. [#943](https://github.com/JohanFalt/Foundry_WoD20/issues/943)

- All existing old fetishes are now rollable. [#938](https://github.com/JohanFalt/Foundry_WoD20/issues/938)

- Fixed black spiral dancers renown names. [#857](https://github.com/JohanFalt/Foundry_WoD20/issues/857)


### CtD Bug Fixes

- If Wyrd type of the art wasn't been selected rolls didn't came out correctly. [#965](https://github.com/JohanFalt/Foundry_WoD20/issues/965)


### DtF Bug Fixes

- As you used bonuses on the apocalyptic forms that game difficulty bonuses on ability, this bonus was added each time you used it. [#995](https://github.com/JohanFalt/Foundry_WoD20/issues/995)


### WtO Bug Fixes

- Fixed a few graphical glitches. [#1022](https://github.com/JohanFalt/Foundry_WoD20/issues/1022)


## Fix in 4.1.0

### General Additions

- Added so you can mark that you are spending Willpower in the rolls. If you do this is automatically calculated in on the successes. [#865](https://github.com/JohanFalt/Foundry_WoD20/issues/865)

### General Changes

- As you create an Item to an Actor the Item's editor form is opened automatically. [#897](https://github.com/JohanFalt/Foundry_WoD20/issues/897)

- Textboxes can alter size. [#837](https://github.com/JohanFalt/Foundry_WoD20/issues/837)

- Added size rules for screens under width 1024px. [#841](https://github.com/JohanFalt/Foundry_WoD20/issues/841)

- Soak uses Bashing as default damage type. [#882](https://github.com/JohanFalt/Foundry_WoD20/issues/882)

- Added new world setting to be able you to decide how to calculate Willpower. [#871](https://github.com/JohanFalt/Foundry_WoD20/issues/871)

- Added new world setting to be able to add health penalties to damage roll. [#869](https://github.com/JohanFalt/Foundry_WoD20/issues/869)

### MtA Changes

- Altered how Rotes are listed on in the Magic tab. [#805](https://github.com/JohanFalt/Foundry_WoD20/issues/805), [#813](https://github.com/JohanFalt/Foundry_WoD20/issues/813)

### VtM Changes

- You can now set a discipline to have higher rating than your generation allow. [#835](https://github.com/JohanFalt/Foundry_WoD20/issues/835)

### General Bug Fixes

- Rolling Other Traits now works. [#881](https://github.com/JohanFalt/Foundry_WoD20/issues/881)

- A weapon even if it didn't do damage still opened the damage window. [#847](https://github.com/JohanFalt/Foundry_WoD20/issues/847)

- Bonuses wasn't getting saved. [#844](https://github.com/JohanFalt/Foundry_WoD20/issues/844)

- Fixed translation problem with selections like breed, clan, and so on. [#838](https://github.com/JohanFalt/Foundry_WoD20/issues/838)

### MtA Bug fixes

- Altering to Technocracy version of spheres now work. [#848](https://github.com/JohanFalt/Foundry_WoD20/issues/848), [#888](https://github.com/JohanFalt/Foundry_WoD20/issues/888)

### WtA Bug fixes

- Ajaba uses Obligation, not Honor. [#862](https://github.com/JohanFalt/Foundry_WoD20/issues/862)

- Fixed difficulty bug on shapechanging. Fun one, system has existed for 2.5 years and now we notice it :) [#826](https://github.com/JohanFalt/Foundry_WoD20/issues/826)

### Creature Bug fixes

- You can now set a power rating higher than 5.

## Fix in 4.0.0

### General Additions

- Foundry version 12 support

## Fix in 3.3.0

### General Additions

- Added Brawl as a Range Weapon ability choice. [#783](https://github.com/JohanFalt/Foundry_WoD20/issues/783)

- Added Dark Mode setting. [#780](https://github.com/JohanFalt/Foundry_WoD20/issues/780)

- Spirit sheet is now deprecated and can't be used. [#789](https://github.com/JohanFalt/Foundry_WoD20/issues/789)

- Added support for Drag Rules module. [#781](https://github.com/JohanFalt/Foundry_WoD20/issues/781)

### DtF Additions

- New world setting able for apocalyptic forms not to be created automatically. [#812](https://github.com/JohanFalt/Foundry_WoD20/issues/812)

- New world setting able for use of normal 20th edition abilities. [#758](https://github.com/JohanFalt/Foundry_WoD20/issues/758)

### MtA Additions

- Magic items can have bonus. [#795](https://github.com/JohanFalt/Foundry_WoD20/issues/795)

### VtM Additions

- Added Combination Disciplines. [#467](https://github.com/JohanFalt/Foundry_WoD20/issues/467), [#799](https://github.com/JohanFalt/Foundry_WoD20/issues/799)

### WtA Additions

- Added shifter variants of lost breeds: Apis, Camazotz and Grondr. [#250](https://github.com/JohanFalt/Foundry_WoD20/issues/250)

- Added shapeshift and frenzy button for changing breeds. [#357](https://github.com/JohanFalt/Foundry_WoD20/issues/357)

- Added so you can alter Anansi's blood pool. [#794](https://github.com/JohanFalt/Foundry_WoD20/issues/794)


### Creature Additions

- Added Familiar and Construct variants. [#797](https://github.com/JohanFalt/Foundry_WoD20/issues/797)

### General Changes

- Altered how bonuses are handled. Main this with new bonus system is that you can add a bonus to an item not connected to an actor. [#787](https://github.com/JohanFalt/Foundry_WoD20/issues/787)

- Some abilities can have specialties earlier than rank 4. [#777](https://github.com/JohanFalt/Foundry_WoD20/issues/777)

- Localized more keys about sheet names and titles. [#740](https://github.com/JohanFalt/Foundry_WoD20/issues/740)

### MtA Changes

- Added description fields to Resonance and the ability to roll these. [#800](https://github.com/JohanFalt/Foundry_WoD20/issues/800)

- Fixed problems with Rotes with long names. [#800](https://github.com/JohanFalt/Foundry_WoD20/issues/800)

### Creature Changes

- Fixed up the spirit variant. [#790](https://github.com/JohanFalt/Foundry_WoD20/issues/790)

- Depending on what variant the creature sheet has the font changes with it. [#779](https://github.com/JohanFalt/Foundry_WoD20/issues/779)

### General Bug fixes

- Bonus that altered attribute roll difficulty added bonus twice. [#798](https://github.com/JohanFalt/Foundry_WoD20/issues/798), [#785](https://github.com/JohanFalt/Foundry_WoD20/issues/785), [#784](https://github.com/JohanFalt/Foundry_WoD20/issues/784)

- If many items in world start of world is extremely slow. [#791](https://github.com/JohanFalt/Foundry_WoD20/issues/791)

### CtD Bug fixes

- Cantrips are not Wyrd, not Wyld. [#802](https://github.com/JohanFalt/Foundry_WoD20/issues/802), 

### MtA bug fixes

- Fixed maximum net difficulty change for Arete rolls. [#771](https://github.com/JohanFalt/Foundry_WoD20/issues/771)

### WtO bug fixes

- Fixed so you can edit Fetters and Passions. [#792](https://github.com/JohanFalt/Foundry_WoD20/issues/792)

## Fix in 3.2.0

### General Additions 

- Added support Wraith the Oblivion 20th ed. [#5](https://github.com/JohanFalt/Foundry_WoD20/issues/5), [#729](https://github.com/JohanFalt/Foundry_WoD20/issues/729), [#731](https://github.com/JohanFalt/Foundry_WoD20/issues/731)

- Removed support for Spirit sheet, use Creature sheet instead. [#695](https://github.com/JohanFalt/Foundry_WoD20/issues/695)

- Added support for Variant sheets. There are availible for Mortals, Changelings, Wraith, Changing Breeds and Creature.

- Added world setting to activate rule of 1s on Soak and/or Damage rolls. [#736](https://github.com/JohanFalt/Foundry_WoD20/issues/736), [#709](https://github.com/JohanFalt/Foundry_WoD20/issues/709)

- Added a world setting to be able to set the deafult Era. [#643](https://github.com/JohanFalt/Foundry_WoD20/issues/643)

### CtD Additions

- Added Inanimae, Menehune, Nunnehi, Dark-kin, Dauntain and Thallain variants. [#672](https://github.com/JohanFalt/Foundry_WoD20/issues/672), [#671](https://github.com/JohanFalt/Foundry_WoD20/issues/671), [#670](https://github.com/JohanFalt/Foundry_WoD20/issues/670), [#669](https://github.com/JohanFalt/Foundry_WoD20/issues/669), [#667](https://github.com/JohanFalt/Foundry_WoD20/issues/667), [#668](https://github.com/JohanFalt/Foundry_WoD20/issues/668)

- Added Oaths under Notes. [#707](https://github.com/JohanFalt/Foundry_WoD20/issues/707)

- Added possiblity to select Both Chimerical and Wyld on Art Powers. [#706](https://github.com/JohanFalt/Foundry_WoD20/issues/706)

### MtA Additions

- Added possiblity to cast spells with extended mode without increasing difficulty per roll. [#711](https://github.com/JohanFalt/Foundry_WoD20/issues/711)

### WtO Additions

- Added a Wraith variant to handle the Shadow variant. [#726](https://github.com/JohanFalt/Foundry_WoD20/issues/726)

### Mortal Additions

- Added Autumn people, Enchanted, Ghoul, Kinfolk and True Faith variant. [#719](https://github.com/JohanFalt/Foundry_WoD20/issues/719)

### Creature Additions

- Added Mockery Breed variants. [#722](https://github.com/JohanFalt/Foundry_WoD20/issues/722)

### General Changes

- New bonus names are based on type of bonus. [#697](https://github.com/JohanFalt/Foundry_WoD20/issues/697)

- Added possiblity to roll more than 10 dices in general roll. [#773](https://github.com/JohanFalt/Foundry_WoD20/issues/773)

### General Bug fixes

- Fixed the checkbox on rolls to ignore Wound Penarly. [#716](https://github.com/JohanFalt/Foundry_WoD20/issues/716)

- Renamed Abilities didn't show the correct name in rolls. [#706](https://github.com/JohanFalt/Foundry_WoD20/issues/706)

- Fixed a number of localisation key problems. [#732](https://github.com/JohanFalt/Foundry_WoD20/issues/732), [#733](https://github.com/JohanFalt/Foundry_WoD20/issues/733), [#734](https://github.com/JohanFalt/Foundry_WoD20/issues/734), [#699](https://github.com/JohanFalt/Foundry_WoD20/issues/699)

### MtA Bug fixes

- Fixed the number toggles e.g spending extra time to show correct. [#710](https://github.com/JohanFalt/Foundry_WoD20/issues/710)

- Fixed a problem that an era change didn't change the abilities. [#715](https://github.com/JohanFalt/Foundry_WoD20/issues/715)


## Fix in 3.1.0

### General Additions 
- Added Era as a concept. [#160](https://github.com/JohanFalt/Foundry_WoD20/issues/160)
- Object items now has a era settings. [#160](https://github.com/JohanFalt/Foundry_WoD20/issues/160)
- In Dark Ages weapons uses Armor Piercing and Minimum Strength. [#561](https://github.com/JohanFalt/Foundry_WoD20/issues/561)
- Added so you can add paths, virtues and blood pool on WtA, CtD and MtA. [#572](https://github.com/JohanFalt/Foundry_WoD20/issues/572)
- Added so you can alter how the dice rules work in your own game, exploding 10s, lowest difficulty possible. [#557](https://github.com/JohanFalt/Foundry_WoD20/issues/557), [#577](https://github.com/JohanFalt/Foundry_WoD20/issues/577), [#589](https://github.com/JohanFalt/Foundry_WoD20/issues/589)
- In World settings you can set to show some of the bio tab to non-owners. [#542](https://github.com/JohanFalt/Foundry_WoD20/issues/542), [#583](https://github.com/JohanFalt/Foundry_WoD20/issues/583)
- Added so if you click on the dice by the chat that opens a dice roller. [#264](https://github.com/JohanFalt/Foundry_WoD20/issues/264)
- With the new design you now adds speciality by editing the attribute, ability, sphere and so on. [#568](https://github.com/JohanFalt/Foundry_WoD20/issues/568)
- Storytellers have a new field in Bio tab called Roleplay Tip. [#584](https://github.com/JohanFalt/Foundry_WoD20/issues/584)

### CtD Additions
- Possible to customize your own kith. [#534](https://github.com/JohanFalt/Foundry_WoD20/issues/534)
- Added possible to replace with Nightmare dice. [#605](https://github.com/JohanFalt/Foundry_WoD20/issues/605)
- Added so an art can be Chimerical or Wyld. [#614](https://github.com/JohanFalt/Foundry_WoD20/issues/614)
- Added as the other sheets already have an Add power button. [#524](https://github.com/JohanFalt/Foundry_WoD20/issues/524)

### DtF Additions
- Added as the other sheets already have an Add power button. [#525](https://github.com/JohanFalt/Foundry_WoD20/issues/525)

### HtR Additions
- Added as the other sheets already have an Add power button. [#523](https://github.com/JohanFalt/Foundry_WoD20/issues/523)

### MtA Additions
- Added Wonders. [#19](https://github.com/JohanFalt/Foundry_WoD20/issues/19), [#498](https://github.com/JohanFalt/Foundry_WoD20/issues/498)
- Possible to customize your own allfiliation and sect. [#534](https://github.com/JohanFalt/Foundry_WoD20/issues/534)
- Possible to set the spheres to technocracy veriants. [#499](https://github.com/JohanFalt/Foundry_WoD20/issues/499)
- Rearanged the design of the Magic tab. [#571](https://github.com/JohanFalt/Foundry_WoD20/issues/571)
- Added support Victorian Age, in Settings/Sheet. [#160](https://github.com/JohanFalt/Foundry_WoD20/issues/160)

### VtM Additions
- Added possible to categorize rituals into what kind of blood sorcery they are. [#522](https://github.com/JohanFalt/Foundry_WoD20/issues/522)
- Possible to customize your own sect, clan and path. [#534](https://github.com/JohanFalt/Foundry_WoD20/issues/534), [#168](https://github.com/JohanFalt/Foundry_WoD20/issues/168), [#277](https://github.com/JohanFalt/Foundry_WoD20/issues/277), [#547](https://github.com/JohanFalt/Foundry_WoD20/issues/547)
- Type of boons a Boon has. [#586](https://github.com/JohanFalt/Foundry_WoD20/issues/586)
- Added support Victorian Age and Dark Ages, in Settings/Sheet. [#160](https://github.com/JohanFalt/Foundry_WoD20/issues/160)

### WtA Additions
- Possible to customize your own tribe. [#534](https://github.com/JohanFalt/Foundry_WoD20/issues/534)
- If you wish to use rage penalty is a setting. [#619](https://github.com/JohanFalt/Foundry_WoD20/issues/619)
- Added support Wild West and Dark Ages, in Settings/Sheet. [#160](https://github.com/JohanFalt/Foundry_WoD20/issues/160)

### General Changes
- Changed the graphics on all sheets, items and dialogs. [#351](https://github.com/JohanFalt/Foundry_WoD20/issues/351), [#601](https://github.com/JohanFalt/Foundry_WoD20/issues/601), [#591](https://github.com/JohanFalt/Foundry_WoD20/issues/591), [#623](https://github.com/JohanFalt/Foundry_WoD20/issues/623), [#566](https://github.com/JohanFalt/Foundry_WoD20/issues/566), [#593](https://github.com/JohanFalt/Foundry_WoD20/issues/593), [#598](https://github.com/JohanFalt/Foundry_WoD20/issues/598), [#592](https://github.com/JohanFalt/Foundry_WoD20/issues/592), [#596](https://github.com/JohanFalt/Foundry_WoD20/issues/596), [#597](https://github.com/JohanFalt/Foundry_WoD20/issues/597), [#585](https://github.com/JohanFalt/Foundry_WoD20/issues/585), [#620](https://github.com/JohanFalt/Foundry_WoD20/issues/620), [#618](https://github.com/JohanFalt/Foundry_WoD20/issues/618), [#613](https://github.com/JohanFalt/Foundry_WoD20/issues/613), [#599](https://github.com/JohanFalt/Foundry_WoD20/issues/599)
- Fixed so all rolls are done with the same appearance and rules. [#16](https://github.com/JohanFalt/Foundry_WoD20/issues/16), [#41](https://github.com/JohanFalt/Foundry_WoD20/issues/41), [#600](https://github.com/JohanFalt/Foundry_WoD20/issues/600), [#621](https://github.com/JohanFalt/Foundry_WoD20/issues/621)

### CtD Changes
- Improved how affinity realm looks. [#611](https://github.com/JohanFalt/Foundry_WoD20/issues/611)
- Reworked Core and Bio tabs. [#608](https://github.com/JohanFalt/Foundry_WoD20/issues/608), [#606](https://github.com/JohanFalt/Foundry_WoD20/issues/606), [#610](https://github.com/JohanFalt/Foundry_WoD20/issues/610), [#609](https://github.com/JohanFalt/Foundry_WoD20/issues/609), [#607](https://github.com/JohanFalt/Foundry_WoD20/issues/607)

### MtA Changes
- Spell modifiers visible in roll. [#212](https://github.com/JohanFalt/Foundry_WoD20/issues/212)
- Extended casting text visible in roll. [#211](https://github.com/JohanFalt/Foundry_WoD20/issues/211)
- Improved how affinity sphere looks. [#604](https://github.com/JohanFalt/Foundry_WoD20/issues/604)

### VtM Changes
- Bearing text is altered in settings/attributes. [#569](https://github.com/JohanFalt/Foundry_WoD20/issues/569)

### Creature Changes
- Added combat and notes tab. [#518](https://github.com/JohanFalt/Foundry_WoD20/issues/518), [#477](https://github.com/JohanFalt/Foundry_WoD20/issues/477)

### General Bug fixes
- Some dialogs couldn't scroll the description fields. [#527](https://github.com/JohanFalt/Foundry_WoD20/issues/527)
- Fixed CSS problems with some modules. [#555](https://github.com/JohanFalt/Foundry_WoD20/issues/555)
- Edit/remove button was missing for some backgrounds. [#580](https://github.com/JohanFalt/Foundry_WoD20/issues/580)

### MtA Bug fixes
- Spellcasting dialog now calculates the difficulty correctly. [#603](https://github.com/JohanFalt/Foundry_WoD20/issues/603)

### Spirit Bug fixes
- Fixed a number of problems with sheet itself. [#581](https://github.com/JohanFalt/Foundry_WoD20/issues/581), [#579](https://github.com/JohanFalt/Foundry_WoD20/issues/579)
- Visual error on rolling Charms. [#564](https://github.com/JohanFalt/Foundry_WoD20/issues/564)

## Fix in 3.0.0

### General Additions
Support Foundry v11.

## Fix in 2.3.0

### General Additions 
- Added Demon the Fallen. [#139](https://github.com/JohanFalt/Foundry_WoD20/issues/139), [#450](https://github.com/JohanFalt/Foundry_WoD20/issues/450), [#451](https://github.com/JohanFalt/Foundry_WoD20/issues/451), [#448](https://github.com/JohanFalt/Foundry_WoD20/issues/448)
- Added [bonus system](https://github.com/JohanFalt/Foundry_WoD20/wiki/Feature:-Bonuses). [#352](https://github.com/JohanFalt/Foundry_WoD20/issues/352), [#479](https://github.com/JohanFalt/Foundry_WoD20/issues/479), [#488](https://github.com/JohanFalt/Foundry_WoD20/issues/488), [#489](https://github.com/JohanFalt/Foundry_WoD20/issues/489), [#490](https://github.com/JohanFalt/Foundry_WoD20/issues/490), [#223](https://github.com/JohanFalt/Foundry_WoD20/issues/223), [#223](https://github.com/JohanFalt/Foundry_WoD20/issues/223), [#485](https://github.com/JohanFalt/Foundry_WoD20/issues/485)
- Added system setting to view sheet as limited. [#470](https://github.com/JohanFalt/Foundry_WoD20/issues/470), [#106](https://github.com/JohanFalt/Foundry_WoD20/issues/106), [#487](https://github.com/JohanFalt/Foundry_WoD20/issues/487)
- Added money under gear. [#500](https://github.com/JohanFalt/Foundry_WoD20/issues/500)
- Added so movement is visible under Combat tab and automatically calculated. [#452](https://github.com/JohanFalt/Foundry_WoD20/issues/452)
- Some powers require attributes in both dice pools. [#464](https://github.com/JohanFalt/Foundry_WoD20/issues/462)
- You can now alter the max value of abilities under Settings -> Abilities. [#437](https://github.com/JohanFalt/Foundry_WoD20/issues/437)

### General Changes
- Altered how speciallities are edited and shown. [#465](https://github.com/JohanFalt/Foundry_WoD20/issues/465)
- All text areas are now using the editors albing you to drag/drop Foundry entities into them. [#495](https://github.com/JohanFalt/Foundry_WoD20/issues/495)
- Added so you can collapse the lists in the Notes tab. [#476](https://github.com/JohanFalt/Foundry_WoD20/issues/476)
- As you add main powers to the world the system adds these to lists that can be selected as you open an unconnected power. Once this is done if a character already have this power on their sheet the power is then automatically connected to it. [#483](https://github.com/JohanFalt/Foundry_WoD20/issues/483), [#480](https://github.com/JohanFalt/Foundry_WoD20/issues/480)
- Added Game as concept to Power Items able to shorten the visible type list. [#474](https://github.com/JohanFalt/Foundry_WoD20/issues/474)

### WtA Changes
- The bonus' a werewolf has in hispo and lupus in perception rolls is automatically calculated. [#494](https://github.com/JohanFalt/Foundry_WoD20/issues/494)

### CtD Changes
- Able to roll Realms with rating 0. [#428](https://github.com/JohanFalt/Foundry_WoD20/issues/428)

### General Bug fixes
- Fixed problem with that player's couldn't read an item's description unless it was connected to a sheet. [#502](https://github.com/JohanFalt/Foundry_WoD20/issues/502)

### VtM Bug fixes
- Fixed so new secondary abilities and powers get the correct max value based on generation. [#472](https://github.com/JohanFalt/Foundry_WoD20/issues/472)

### MtA Bug fixes
- Fixed so the top Rote can be selected. [#447](https://github.com/JohanFalt/Foundry_WoD20/issues/447)

### CtD Bug fixes
- Fixed difficulty error using Time/Scene. [#436](https://github.com/JohanFalt/Foundry_WoD20/issues/436)

### Spirit Bug fixes
- Fixed problem with Essence handling. [#471](https://github.com/JohanFalt/Foundry_WoD20/issues/471)

## Fix in 2.2.0

### General Additions
- Added Hunter the Reckoning sheet. [#8](https://github.com/JohanFalt/Foundry_WoD20/issues/8), [#412](https://github.com/JohanFalt/Foundry_WoD20/issues/412), [#417](https://github.com/JohanFalt/Foundry_WoD20/issues/417)
- Added a new World setting so you can decide the form of getting Edges in Hunter the Reckoning. [#417](https://github.com/JohanFalt/Foundry_WoD20/issues/417)
- Added so Mortals can get the other sheets advantages. [#87](https://github.com/JohanFalt/Foundry_WoD20/issues/87)
- Added Mortals to be kinfolk. [#390](https://github.com/JohanFalt/Foundry_WoD20/issues/390)
- Added Mortals to be ghouls. [#84](https://github.com/JohanFalt/Foundry_WoD20/issues/84)
- Added so you are able to see wound penalty in rolls and able to ignore the penalty. [#376](https://github.com/JohanFalt/Foundry_WoD20/issues/376), [#377](https://github.com/JohanFalt/Foundry_WoD20/issues/377)
- Added so the max rating of abilities can be set in the Settings. [#333](https://github.com/JohanFalt/Foundry_WoD20/issues/333)

### WtA Additions
- Added a remain active icon. [#375](https://github.com/JohanFalt/Foundry_WoD20/issues/375)
- As you change forms, the form is visible on the token. [#229](https://github.com/JohanFalt/Foundry_WoD20/issues/229)

### General Changes
- Everyone can change item's names. [#416](https://github.com/JohanFalt/Foundry_WoD20/issues/416)
- Other traits can now be rolled and have descritions as any power. [#411](https://github.com/JohanFalt/Foundry_WoD20/issues/411)
- Background area on Bio has editor. [#370](https://github.com/JohanFalt/Foundry_WoD20/issues/370)
- Fixed so some abilities can both be listed in different areas depending on the sheet. [#374](https://github.com/JohanFalt/Foundry_WoD20/issues/374)
- Removed the clear icon. Instead you just click on the values to set value to 0. [#189](https://github.com/JohanFalt/Foundry_WoD20/issues/189), [#252](https://github.com/JohanFalt/Foundry_WoD20/issues/252)
- Items now use splat fonts. [#214](https://github.com/JohanFalt/Foundry_WoD20/issues/214)

### WtA Changes
- Kinfolk can roll fetishes. [#398](https://github.com/JohanFalt/Foundry_WoD20/issues/398)
- Icons are visible on Core/Shift/Combat tab. [#364](https://github.com/JohanFalt/Foundry_WoD20/issues/364)

### MtA Changes
- Showing health on Core tab. [#366](https://github.com/JohanFalt/Foundry_WoD20/issues/366)

### CtD Changes
- Fixed the graphics of the dreaming tab. [#362](https://github.com/JohanFalt/Foundry_WoD20/issues/362)

### General Bug fixes
- Fixed Tooltip on Creature sheet. [#388](https://github.com/JohanFalt/Foundry_WoD20/issues/388)
- Fixed rolling power graphics on Creature sheet. [#389](https://github.com/JohanFalt/Foundry_WoD20/issues/389)
- Fixed translation problems. [#392](https://github.com/JohanFalt/Foundry_WoD20/issues/392)
- Fixed newly created power items, some had problems with description. [#368](https://github.com/JohanFalt/Foundry_WoD20/issues/368)

### WtA Bug fixes
- Fixed tooltip on active gifts not visible on combat tab. [#386](https://github.com/JohanFalt/Foundry_WoD20/issues/386)
- Fixed problems with rolling fetish or talens. [#385](https://github.com/JohanFalt/Foundry_WoD20/issues/385)

### VtM Bug fixes
- Fixed graphical problems with disciplines without rolling. [#387](https://github.com/JohanFalt/Foundry_WoD20/issues/387)

### MtA Bug fixes
- Fixed rolling Rotes caused name be undefined. [#396](https://github.com/JohanFalt/Foundry_WoD20/issues/396)
- Fixed problems with saving Foxus. [#399](https://github.com/JohanFalt/Foundry_WoD20/issues/399)
- Fixed problems with setting Time ratings on Rotes. [#419](https://github.com/JohanFalt/Foundry_WoD20/issues/419)

## Fix in 2.1.0

### General Additions
- Added Changeling the Dreaming sheet. [#7](https://github.com/JohanFalt/Foundry_WoD20/issues/7), [#325](https://github.com/JohanFalt/Foundry_WoD20/issues/325), [#225](https://github.com/JohanFalt/Foundry_WoD20/issues/225), [#221](https://github.com/JohanFalt/Foundry_WoD20/issues/221), [#197](https://github.com/JohanFalt/Foundry_WoD20/issues/197), [#127](https://github.com/JohanFalt/Foundry_WoD20/issues/127), [#220](https://github.com/JohanFalt/Foundry_WoD20/issues/220), [#221](https://github.com/JohanFalt/Foundry_WoD20/issues/221), [#222](https://github.com/JohanFalt/Foundry_WoD20/issues/222), [#272](https://github.com/JohanFalt/Foundry_WoD20/issues/272), [#131](https://github.com/JohanFalt/Foundry_WoD20/issues/131)
- Added support for ranged weapons to use automatic fire - burst, full-auto and spray fire. [#280](https://github.com/JohanFalt/Foundry_WoD20/issues/280), [#275](https://github.com/JohanFalt/Foundry_WoD20/issues/275), [#65](https://github.com/JohanFalt/Foundry_WoD20/issues/65)
- Added possibility to add your own values in select boxes. [#187](https://github.com/JohanFalt/Foundry_WoD20/issues/187)
- Added Other Traits under Notes tab. [#259](https://github.com/JohanFalt/Foundry_WoD20/issues/259), [#210](https://github.com/JohanFalt/Foundry_WoD20/issues/210)
- Added full support Secondary Abilities where you create your own. [#192](https://github.com/JohanFalt/Foundry_WoD20/issues/192), [#213](https://github.com/JohanFalt/Foundry_WoD20/issues/213), [#257](https://github.com/JohanFalt/Foundry_WoD20/issues/257), [#259](https://github.com/JohanFalt/Foundry_WoD20/issues/259), [#233](https://github.com/JohanFalt/Foundry_WoD20/issues/233), [#237](https://github.com/JohanFalt/Foundry_WoD20/issues/237), [#274](https://github.com/JohanFalt/Foundry_WoD20/issues/274)
- All types of items has a reference field. [#265](https://github.com/JohanFalt/Foundry_WoD20/issues/265)
- Added so you can alter the shown text for any ability under Settings -> Abilities able you to use specialities e.g Craft. [#161](https://github.com/JohanFalt/Foundry_WoD20/issues/161), [#258](https://github.com/JohanFalt/Foundry_WoD20/issues/258)
- Equipped armor is automatically added to soak rolls. [#67](https://github.com/JohanFalt/Foundry_WoD20/issues/67)
- Added so you can set weapon difficulty to variated. [#260](https://github.com/JohanFalt/Foundry_WoD20/issues/260)

### WtA Additions
- Added a Shapeshift button. [#261](https://github.com/JohanFalt/Foundry_WoD20/issues/261)
- Added an add button for fetish and talen items. [#228](https://github.com/JohanFalt/Foundry_WoD20/issues/228), [#239] (https://github.com/JohanFalt/Foundry_WoD20/issues/239)
- Added an add button for gifts and rites. [#238](https://github.com/JohanFalt/Foundry_WoD20/issues/238)

### VtM Additions
- Added possibility to add temporary generation value. [#217](https://github.com/JohanFalt/Foundry_WoD20/issues/217)
- Some disciplines uses Roads/Path/Virtues. [#270](https://github.com/JohanFalt/Foundry_WoD20/issues/270), [#230](https://github.com/JohanFalt/Foundry_WoD20/issues/230)

### MtA Additions
- Added Resonance on Magic tab. [#190](https://github.com/JohanFalt/Foundry_WoD20/issues/190)
- Added so you can add Fetish items under Gear tab. [#20](https://github.com/JohanFalt/Foundry_WoD20/issues/20)
- Added an add button for Rotes. [#227](https://github.com/JohanFalt/Foundry_WoD20/issues/227)

### CtD Additions
- Creature sheet supports Chimeras [#332](https://github.com/JohanFalt/Foundry_WoD20/issues/332)

### General Changes
- German is up to date. [#335](https://github.com/JohanFalt/Foundry_WoD20/issues/335)
- Added editor to format the text of Power descriptions. [#271](https://github.com/JohanFalt/Foundry_WoD20/issues/271)
- Added editor to format to description fields in the sheets. [#235](https://github.com/JohanFalt/Foundry_WoD20/issues/235)
- Health boxes are always listed in a line.
- Bloodbounds can be seen on all sheets. [#218](https://github.com/JohanFalt/Foundry_WoD20/issues/218)
- Updated version of fontawesome icons. [#327](https://github.com/JohanFalt/Foundry_WoD20/issues/327)
- As you make an attack the possible damage dialog appears automatically. [#281](https://github.com/JohanFalt/Foundry_WoD20/issues/281)
- Removed the Roll Damage button from chat.

### WtA Changes
- Only Nagah and Garou can reach rank 6. [#249](https://github.com/JohanFalt/Foundry_WoD20/issues/249)
- Nagah don't have Rank. [#242](https://github.com/JohanFalt/Foundry_WoD20/issues/242)
- If your temporary Rage goes beyond your permanent one a warning pops up.

### VtM Changes
- Added Inconnu and True Black Hand. [#251](https://github.com/JohanFalt/Foundry_WoD20/issues/251)
- Virtues are capped to 5. [#244](https://github.com/JohanFalt/Foundry_WoD20/issues/244)

### General Bug fixes
- Added bonus vanishes in some cases from dialogs. [#268](https://github.com/JohanFalt/Foundry_WoD20/issues/268)
- Added a number of different missed texts to translate. [#241](https://github.com/JohanFalt/Foundry_WoD20/issues/241), [#246](https://github.com/JohanFalt/Foundry_WoD20/issues/241)
- Fixed graphical errors if using French. [#226](https://github.com/JohanFalt/Foundry_WoD20/issues/226)
- Fixed translation for soak. [#243](https://github.com/JohanFalt/Foundry_WoD20/issues/243)
- Fixed bug in calculation of wound penalty if more than one health level box. [#324](https://github.com/JohanFalt/Foundry_WoD20/issues/324)
- Fixed but that made roll to miss if ability roll and the attribute had a speciallity. [#319](https://github.com/JohanFalt/Foundry_WoD20/issues/319)

### WtA Bug fixes
- Fixed Gurahl renown. [#247](https://github.com/JohanFalt/Foundry_WoD20/issues/247)
- Nuwisha don't have Humour. [#245](https://github.com/JohanFalt/Foundry_WoD20/issues/245)
- Changing breed rolls used wrong color. [#236](https://github.com/JohanFalt/Foundry_WoD20/issues/236)

### VtM Bug fixes
-Fixed description and system tooltip for Disciplines. [#263](https://github.com/JohanFalt/Foundry_WoD20/issues/263)

### MtA Bug fixes
- Moved Technology to the skills tree. [#286](https://github.com/JohanFalt/Foundry_WoD20/issues/286)

## Fix in 2.0.0

### General Additions
- Support Foundry v10.

## Fix in 1.6.0

### General Additions
- Updated German and Spanish
- Added an "Add"-button to add backgrounds, mertis, flaws and blood bounds to the sheet [#202](https://github.com/JohanFalt/Foundry_WoD20/issues/202)
- Added Derangement to Bio [#99](https://github.com/JohanFalt/Foundry_WoD20/issues/99)
- Added more Second Abilities [#162](https://github.com/JohanFalt/Foundry_WoD20/issues/162), [#191](https://github.com/JohanFalt/Foundry_WoD20/issues/191)
- The sheets now handle resizing and their width/height reacts to the size of Foundry [#132](https://github.com/JohanFalt/Foundry_WoD20/issues/132), [#209](https://github.com/JohanFalt/Foundry_WoD20/issues/209)
- You can now see the calculated Initiative under the Initiative button [#184](https://github.com/JohanFalt/Foundry_WoD20/issues/184)
- You can now set on the Creature sheet which advantages that are to be used under the sheet's settings [#182](https://github.com/JohanFalt/Foundry_WoD20/issues/182)
- Added difficulty and summery result in the chat when rolling Soak [#114](https://github.com/JohanFalt/Foundry_WoD20/issues/114)
- Showing base Attribute in the chat when rolling Initiative [#112](https://github.com/JohanFalt/Foundry_WoD20/issues/112)
- Spirits can now have Gifts [#71](https://github.com/JohanFalt/Foundry_WoD20/issues/71)

### WtA Additions
- Added Bunyip, Croatan and White Howler as tribes [#196](https://github.com/JohanFalt/Foundry_WoD20/issues/196)
- Added support for Rank 6 [#69](https://github.com/JohanFalt/Foundry_WoD20/issues/69)

### VtM Additions
- Added possibility to list Blood Bounds or Vinculums under Info tab [#98](https://github.com/JohanFalt/Foundry_WoD20/issues/98)
- Added the Abilities from Dark Ages [#176](https://github.com/JohanFalt/Foundry_WoD20/issues/176)

### MtA Additions
- Added Paradigm, Practice and Instruments in Magic tab [#167](https://github.com/JohanFalt/Foundry_WoD20/issues/167), [#181](https://github.com/JohanFalt/Foundry_WoD20/issues/181)
- Added Extended Roll setting both in Rote casting and normal casting [#185](https://github.com/JohanFalt/Foundry_WoD20/issues/185)
- The Creature sheet now supports Constructs and Familiars [#170](https://github.com/JohanFalt/Foundry_WoD20/issues/170)
- The Ability Technology is now presented under Skills [#125](https://github.com/JohanFalt/Foundry_WoD20/issues/125)

### General Changes
- Cleaned up the graphics of the sheets [#111](https://github.com/JohanFalt/Foundry_WoD20/issues/111), [#135](https://github.com/JohanFalt/Foundry_WoD20/issues/135), [#143](https://github.com/JohanFalt/Foundry_WoD20/issues/143), [#147](https://github.com/JohanFalt/Foundry_WoD20/issues/147), [#153](https://github.com/JohanFalt/Foundry_WoD20/issues/153), [#157](https://github.com/JohanFalt/Foundry_WoD20/issues/157), [#159](https://github.com/JohanFalt/Foundry_WoD20/issues/159)
- Cleaned the graphics of all the rolls making them easier to use [#150](https://github.com/JohanFalt/Foundry_WoD20/issues/150), [#152](https://github.com/JohanFalt/Foundry_WoD20/issues/152), [#183](https://github.com/JohanFalt/Foundry_WoD20/issues/183)
- It is possible to turn off the special Sheet fonts, both on System Setting level and on sheet level [#134](https://github.com/JohanFalt/Foundry_WoD20/issues/134)
- Cleaned the CSS making it easier to organize [#203](https://github.com/JohanFalt/Foundry_WoD20/issues/203)
- The setting of World Anvil is now a field you can add or hide in the System Settings [#137](https://github.com/JohanFalt/Foundry_WoD20/issues/137)
- Backgrounds, Merits and Flaws can have any rating [#171](https://github.com/JohanFalt/Foundry_WoD20/issues/171)

### WtA Changes
- Temporary Rage can now be higher than permanent (with a warning) [#186](https://github.com/JohanFalt/Foundry_WoD20/issues/186)

### VtM Changes
- Clan is no longer selected but written [#128](https://github.com/JohanFalt/Foundry_WoD20/issues/128), [#129](https://github.com/JohanFalt/Foundry_WoD20/issues/129)

### General Bug fixes
- The total values of attributes are secured and always calculated [#198](https://github.com/JohanFalt/Foundry_WoD20/issues/198)
- A new installation of the System will not see all changes done since System creation [#165](https://github.com/JohanFalt/Foundry_WoD20/issues/165)

### VtM Bug fixes
- Fixed so when you shift generation the change it does on the sheet is always done [#208](https://github.com/JohanFalt/Foundry_WoD20/issues/208)
- Fixed a problem where clan, sect and Path resetted from their set values [#199](https://github.com/JohanFalt/Foundry_WoD20/issues/199)
- Fixed so the value of Bearing is correct if Path is 10 [#172](https://github.com/JohanFalt/Foundry_WoD20/issues/172)
- Cannot clear blood pool [#144](https://github.com/JohanFalt/Foundry_WoD20/issues/144)

### MtA Bug fixes
- Fixed a graphical error of the Quintessence Wheel that made it not round at some situations [#206](https://github.com/JohanFalt/Foundry_WoD20/issues/206)
- A Rote set to use Intruments didn't set the setting when rolled [#194](https://github.com/JohanFalt/Foundry_WoD20/issues/194), [#195](https://github.com/JohanFalt/Foundry_WoD20/issues/195)
- When casting general spell you got no warning that no casting type was selected [#149](https://github.com/JohanFalt/Foundry_WoD20/issues/149)
- Affinity no longer clears when unlocking sheet [#130](https://github.com/JohanFalt/Foundry_WoD20/issues/130)

## Fix in 1.5.0

### Additions
- Added sheet for Vampire the Masquerade 20th edition [#6](https://github.com/JohanFalt/Foundry_WoD20/issues/6), [#74](https://github.com/JohanFalt/Foundry_WoD20/issues/74), [#75](https://github.com/JohanFalt/Foundry_WoD20/issues/75), [#76](https://github.com/JohanFalt/Foundry_WoD20/issues/76), [#97](https://github.com/JohanFalt/Foundry_WoD20/issues/97), [#102](https://github.com/JohanFalt/Foundry_WoD20/issues/102), [#103](https://github.com/JohanFalt/Foundry_WoD20/issues/103), [#121](https://github.com/JohanFalt/Foundry_WoD20/issues/121), [#123](https://github.com/JohanFalt/Foundry_WoD20/issues/123)
- Added Soak dice bonus under the Setting /Combat tab [#101](https://github.com/JohanFalt/Foundry_WoD20/issues/101)
- Added Accuracy on Weapon item [#100](https://github.com/JohanFalt/Foundry_WoD20/issues/100)
- [WtA] Added possible so you can see the Rage penalty on the sheet [#96](https://github.com/JohanFalt/Foundry_WoD20/issues/96)
- Added possible so you can see the Wound penalty on the sheet [#85](https://github.com/JohanFalt/Foundry_WoD20/issues/85)
- Added possibility to add automatic bonus dices to Power Items [#64](https://github.com/JohanFalt/Foundry_WoD20/issues/64)
- [MtA] Added Sphere specialty [#61](https://github.com/JohanFalt/Foundry_WoD20/issues/61)
- [MtA] Added Sphere affinity [#56](https://github.com/JohanFalt/Foundry_WoD20/issues/56)
- New design Roll Design [#77](https://github.com/JohanFalt/Foundry_WoD20/issues/77), [#78](https://github.com/JohanFalt/Foundry_WoD20/issues/78), [#79](https://github.com/JohanFalt/Foundry_WoD20/issues/79), [#80](https://github.com/JohanFalt/Foundry_WoD20/issues/80), [#81](https://github.com/JohanFalt/Foundry_WoD20/issues/81), [#90](https://github.com/JohanFalt/Foundry_WoD20/issues/90), [#91](https://github.com/JohanFalt/Foundry_WoD20/issues/91), [#92](https://github.com/JohanFalt/Foundry_WoD20/issues/92), [#95](https://github.com/JohanFalt/Foundry_WoD20/issues/95), [#117](https://github.com/JohanFalt/Foundry_WoD20/issues/117)
- Improved the design to handle values of +6 [#82](https://github.com/JohanFalt/Foundry_WoD20/issues/82)
- Improved the update World function [#94](https://github.com/JohanFalt/Foundry_WoD20/issues/94)
- New World Setting where you can set that an Observer only can see the Bio tab [#12](https://github.com/JohanFalt/Foundry_WoD20/issues/12)
- Item's default image is patched as World starts [#108](https://github.com/JohanFalt/Foundry_WoD20/issues/108)

### Changes
- Redesigned the different Power tabs [#107](https://github.com/JohanFalt/Foundry_WoD20/issues/107)
- Improved the design of the World Setting dialog [#116](https://github.com/JohanFalt/Foundry_WoD20/issues/116)
- Divided the Settings tab into sections so it will be easier to find things
- Abilities are sorted in alphabetic order regardless of language [#70](https://github.com/JohanFalt/Foundry_WoD20/issues/70)
- All item lists are now sorted [#10](https://github.com/JohanFalt/Foundry_WoD20/issues/10)

### Bug fixes
- Fixed graphical problem with the design of the Spirit Charm list [#122](https://github.com/JohanFalt/Foundry_WoD20/issues/122)
- Fixed so a Soak or Damage roll can't botch [#118](https://github.com/JohanFalt/Foundry_WoD20/issues/118)
- Fixed so 1's is counted in Soak and Damage rolls [#113](https://github.com/JohanFalt/Foundry_WoD20/issues/113), [#115](https://github.com/JohanFalt/Foundry_WoD20/issues/115)
- Fixed errors in the Spanish language [#45](https://github.com/JohanFalt/Foundry_WoD20/issues/45), [#83](https://github.com/JohanFalt/Foundry_WoD20/issues/83)
- Fixed errors in the German language [#54](https://github.com/JohanFalt/Foundry_WoD20/issues/54)
- Fixed problems with the default Item images [#48](https://github.com/JohanFalt/Foundry_WoD20/issues/48), [#47](https://github.com/JohanFalt/Foundry_WoD20/issues/47), [#72](https://github.com/JohanFalt/Foundry_WoD20/issues/72)
- Fixed pointer problems [#53](https://github.com/JohanFalt/Foundry_WoD20/issues/53), [#73](https://github.com/JohanFalt/Foundry_WoD20/issues/73)
- Fixed a number of smaller graphical problems

## Fix in 1.4.0

### Additions
- Added sheet for Mage the Ascension 20th edition [#4](https://github.com/JohanFalt/Foundry_WoD20/issues/4), [#37](https://github.com/JohanFalt/Foundry_WoD20/issues/37), [#33](https://github.com/JohanFalt/Foundry_WoD20/issues/33), [#21](https://github.com/JohanFalt/Foundry_WoD20/issues/21)
- Added secondary abilites which are added under Settings on the Sheet [#40](https://github.com/JohanFalt/Foundry_WoD20/issues/40)
- Added [WtA] icon to roll Frenzy [#32](https://github.com/JohanFalt/Foundry_WoD20/issues/32)
- Added [WtA] new setting to set Frenzy bonus/penalties [#35](https://github.com/JohanFalt/Foundry_WoD20/issues/35)
- Added [WtA] new item Fetish visible under Gear [#9](https://github.com/JohanFalt/Foundry_WoD20/issues/9) and [#26](https://github.com/JohanFalt/Foundry_WoD20/issues/26)
- Added [MtA] function to be able to use a Rote - new item - to cast a spell [#17](https://github.com/JohanFalt/Foundry_WoD20/issues/17) and [#22](https://github.com/JohanFalt/Foundry_WoD20/issues/22)
- Added [MtA] new setting to set i Actor has any permanent Paradox [#36](https://github.com/JohanFalt/Foundry_WoD20/issues/36)

### Changes
- Altered fonts for Mortal and Werewolf sheets [#28](https://github.com/JohanFalt/Foundry_WoD20/issues/28)
- Rearranged Settings adding a sub tab system to easier find things [#39](https://github.com/JohanFalt/Foundry_WoD20/issues/39)
- Rearranging how rolling works to be able to handle more Sheet types [#23](https://github.com/JohanFalt/Foundry_WoD20/issues/23) and [#24](https://github.com/JohanFalt/Foundry_WoD20/issues/24)
- Fixed so you can set unique image to item [#29](https://github.com/JohanFalt/Foundry_WoD20/issues/29)

### Bug fixes
- Fixed if so when checking for Specification it always check Attribute Value without Shift bonus [#38](https://github.com/JohanFalt/Foundry_WoD20/issues/38)
- Fixed graphical problems if using Spanish [#14](https://github.com/JohanFalt/Foundry_WoD20/issues/14)
- Fixed minor German errors [#27](https://github.com/JohanFalt/Foundry_WoD20/issues/27) and [#30](https://github.com/JohanFalt/Foundry_WoD20/issues/30)
- Fixed so Spanish can be selected [#15](https://github.com/JohanFalt/Foundry_WoD20/issues/15)

## Fix in 1.3.0
This version is the beta of Spanish language

### Additions
- Added sheet for Changing Breed [#2](https://github.com/JohanFalt/Foundry_WoD20/issues/2), supported types are: Ajaba, Ananasi, Bastet, Corax, Gurahl, Kitsune, Mokole, Nagah, Nuwisha, Ratkin and Rokea
- Added Spanish
- Made code cleaning making my life easier

### Changes
- Altered Font as the old one didn't handle other language than English
- Added Description in the tooltip for Background
- Corrected graphics in the combat tab - melee, ranged and armor section
- Fixed the System Settings page and added all Rule Settings under one selection fixing the graphics
- Fixed so when Spirits is rolling charms Description is passed to chat
- Fixed [#11](https://github.com/JohanFalt/Foundry_WoD20/issues/11) the graphics to be able to handle German language.
- Fixed [#13](https://github.com/JohanFalt/Foundry_WoD20/issues/13) You can now clear permanent Renown

### Bug fixes
- Corrected some errors with German translation
- Fixed with the patch system as I found out that if someone that hadn't permission to run what the patches did the System broke
- Fixed under the Shapechange tab for Werewolf  - Appearance is now visible if you run Default Settings
- Fixed so you get notified on the Gift tab for Werewolf if you have Rank 0
- Fixed design for the Roll Dices macro button
- Fixed design for the Roll Soak macro button
- Fixed so if no difficulty is selected with rolls then difficulty 6 is selected automatically
- Fixed when Spirits rolled charm things broke as they don't have any attributes/abilities
- Fixed creature sheet height
- Fixed [#1](https://github.com/JohanFalt/Foundry_WoD20/issues/1) Attribute setting in PowerItem didn't read the setting for 20th/5th System setting

## Fix in 1.2.0
- Out of beta

### Additions
- Supports 9.269
- Supports Foundry Initiative System in Combat Tracker.
- Added macro buttons on the sheets to handle Initiative, Soak and rolling set number of dices. Before this it was handled by marcos.
- Added German Translation done by Pat Shaw.

### Changes
- Polished the design on the Item- and Actor sheets

### Bug fixes
- Fixed so you don't get a warning about sheet locked if you add damage to the sheet.