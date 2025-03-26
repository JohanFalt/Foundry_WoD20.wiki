All powers are Power Items in the world. In essence there are two types of powers:

The type that exists in e.g. Werewolf the Apocalypse och Mage the Ascension where each power has its own effect and these are not connected to a combined power type.

The other type is what is used in e.g. Vampire the Masquerade or Changeling the Dreaming. You got one main power what has ranked abilities under it, usually rank 1 to 5.

The first type is simple - you create a power either directly on the sheet or in the world. 
- To create the power on the sheet see the sheet for details. If you create the power to the sheet you can only use it on the sheet itself, you can't drag it to other sheets afterwords.
- If you want to reuse a power you need to create it in Foundry. 

## Create Power in Foundry

![{BCB8C67D-C129-4728-A7BE-1A318AB7EBC8}](https://github.com/user-attachments/assets/e5e04b67-6259-4593-be98-fae707cc19a2)



Create a Item of type Power then set the Power Item to the Game and type of Power you wish to use. Then as it is done you drag the power to the sheet and it will connect automatically.

The second one is a bit more complicated due to how Foundry works but check the example below. I use Vampire the Masquerade as an example.

## E.g Vampire the Masquerade
To add a Discipline you first need to create it. You do this in the Item section of Foundry. Create a Power item, set its type to Discipline or Discipline Power and as you are done, then you drag the power itself to the sheet that are to have it.

To clarify the meaning of these two types - A Power item that has the type of Discipline are the disciplines themselves, Auspec, Potence and so on. The Power item that have the type of Discipline Power are the individual power of a Discipline. See below for further explenation.

<img src="https://github.com/JohanFalt/Foundry_WoD20/blob/main/doc/vampire_disciplines.jpg" width="500px">

### Discipline and Paths
To solve handling of Disciplines and Paths in Vampire the Masquerade these two were separated into two different units.

- The Power item type Discipline
- The Power item type Discipline Path

<img src="https://github.com/JohanFalt/Foundry_WoD20/blob/main/doc/item_discipline.jpg" width="300px">
<img src="https://github.com/JohanFalt/Foundry_WoD20/blob/main/doc/item_disciplinepath.jpg" width="300px">

Both Discipline and Discipline Path are the base power - Auspex, Dominate, and so on. The Discipline Path is base path power - Path of Blood, Lure of Flames, and so on. As you add such items to the vampire sheet you can set what level you have on that power. You can't roll it, as it only works as a marking that you have that discipline of path, and for some this might fully be enough.

But if you wish to be able to roll the different powers within the disciplines or path you need to create these as well as individual items.

- The Power item type Discipline Power
- The Power item type Discipline Path Power

<img src="https://github.com/JohanFalt/Foundry_WoD20/blob/main/doc/item_disciplinepower.jpg" width="300px">
<img src="https://github.com/JohanFalt/Foundry_WoD20/blob/main/doc/item_pathpower.jpg" width="300px">

As you create these you are asked for what level the power is, if you need to roll it, what you roll and their description and system. Then once you drag them to the sheet they end up as unlisted on the Discipline tab as they hasn't been placed under a Discipline of Discipline Path yet. To do this you click on the headline of the unlisted power. A form will come up of the sheets Disciplines or Discipline Paths depending on what type of Power it is. You select which you want and then click save.\
If a Power ended up on the wrong place, you just edit the Power on the sheet and click on the Clear connection button and select a new one.

<img src="https://github.com/JohanFalt/Foundry_WoD20/blob/main/doc/vampire_disciplines_unlisted.jpg" width="500px">
<img src="https://github.com/JohanFalt/Foundry_WoD20/blob/main/doc/vampire_dialog_discipline_select.jpg" width="500px">

Example on how it can be organized in the Items of your World:

<img src="https://github.com/JohanFalt/Foundry_WoD20/blob/main/doc/vampire_item_disciplines.jpg" height="300px">

### Ritual
Power items with Ritual type are only used by Vampires.