The Vampire sheet has Bio, Core, Disciplines, Combat, Gears, Features, Effects and Settings.

As you create the sheet you decide if the sheet it to be a normal one or if you are to use the Kindred of the East rules. This setting can be changed after creation under Settings -> Sheet settings.

# Sheet Icons

## Menu

<img src="https://github.com/user-attachments/assets/74e53978-98ff-4591-974a-70a920a43c26" width="25px"> This icon opens up the [Bio tab](https://github.com/JohanFalt/Foundry_WoD20/wiki/Sheet:-Vampire-the-Masquerade#bio).

<img src="https://github.com/user-attachments/assets/feb12174-ac84-4091-9720-280acfd1befb" width="25px"> This icon opens up the [Core tab](https://github.com/JohanFalt/Foundry_WoD20/wiki/Sheet:-Vampire-the-Masquerade#core).

<img src="https://github.com/user-attachments/assets/b89a1c11-d17f-4047-bcea-b1afa82383be" width="25px"> This icon opens up the [Discipline tab](https://github.com/JohanFalt/Foundry_WoD20/wiki/Sheet:-Vampire-the-Masquerade#disciplines).

<img src="https://github.com/user-attachments/assets/307fab22-afe6-4ae7-936a-2f4288a7067b" width="25px"> This icon opens up the [Combat tab](https://github.com/JohanFalt/Foundry_WoD20/wiki/Sheet:-Vampire-the-Masquerade#combat).

<img src="https://github.com/user-attachments/assets/40805138-055b-4b2b-9b34-74709b701b34" width="25px"> This icon opens up the [Gear tab](https://github.com/JohanFalt/Foundry_WoD20/wiki/Sheet:-Vampire-the-Masquerade#gear).

<img src="https://github.com/user-attachments/assets/8ddb45cb-5e9a-47e8-947a-14fc3863b20d" width="25px"> This icon opens up the [Feature tab](https://github.com/JohanFalt/Foundry_WoD20/wiki/Sheet:-Vampire-the-Masquerade#feature).

<img src="https://github.com/user-attachments/assets/76c094e5-57de-42d2-910f-d665ac69f93b" width="25px"> This icon opens up the [Effect tab](https://github.com/JohanFalt/Foundry_WoD20/wiki/Sheet:-Vampire-the-Masquerade#effect).

<img src="https://github.com/user-attachments/assets/d3361dd5-e42e-48e3-a8ad-661d92fb7b4c" width="25px"> This icon opens up the [Settings tab](https://github.com/JohanFalt/Foundry_WoD20/wiki/Sheet:-Vampire-the-Masquerade#settings).

<img src="https://github.com/user-attachments/assets/c768bcc4-25b0-4ad7-b975-83ee151885ac" width="25px"> This icon opens up this Wiki page.


## Macro

### Roll for Frenzy

<img src="https://github.com/user-attachments/assets/52705dbd-a229-4c1b-a10f-3bb3f2e40678" width="25px"> Rolls a frenzy roll. Select your difficulty and then roll. The dialog keeps coming up until enough successes has been aquired.

<img src="https://github.com/user-attachments/assets/ecb49e4f-9a0b-4325-a33f-9986d6146270" width="300px"> 


### Roll for Initiative

<img src="https://github.com/user-attachments/assets/1fe95c9e-1a8a-4fe5-8087-c4c32d5f0edd" width="25px"> Rolls the sheets initiative and if a things are setup in the Scene the result will be added to the Combat Tracker. Requires that an Encounter has been created and an Token connected to the Sheet is located in the Scene itself.


### Roll for Soak

<img src="https://github.com/user-attachments/assets/f080e6aa-23a2-4050-a119-8c00ff017fac" width="25px"> Rolls a soak roll. Select what type of damage that are to be soaked and then set the difficulty the soak roll is.

<img src="https://github.com/JohanFalt/Foundry_WoD20/blob/main/doc/vampire_dialog_soak.jpg" width="300px">


### Roll generic dices

<img src="https://github.com/user-attachments/assets/6799ace2-c4b0-4c6b-9bbf-c18ff5e61afe" width="25px"> Rolls a generic roll.

- If Ignore Pain is checked then any Wound Penalties are ignored in all rolls.
- If Frenzy us checked then any Wound Penalties are ignored in all rolls.


# Sheet tabs

## Bio

<img src="https://github.com/user-attachments/assets/ab33c72b-7782-4024-8694-e6103a1db9dc" width="500px">

### Icon

If you want to change the image your sheet is using, unlock the sheet then klick on the image.


### Generation

You set generation by unlocking the sheet and that unlocks the selection function. The selected generation then adapts the sheet based on the generation's stats. 

If you need to add temporary generation you set the sheet to edit mode and then click on the the ![{ED6E382B-FF41-4260-9590-4F831D384059}](https://github.com/user-attachments/assets/d3f58f3a-ef9a-4902-9096-c9f1d4b56888) icon. That lowers the set generation one step at the time. If you then wish to clear it again you click on the ![{8A331DCC-9CBB-4858-A251-9D802ACE0057}](https://github.com/user-attachments/assets/1e041797-d61c-46b3-bf42-e3e5c2cae9ba) icon.

In v4.2 it was added that you can set a permanent max rating on a discipline. This works outside of the boundries of generation. What you do to set this up is by on the discipline item set the property "Bonus to max rating" to the number of dots you get. This makes it possible for you to have 6 dots even if your generation says you only can have up to 5.

<img src="https://github.com/user-attachments/assets/be718973-ef1b-4897-b693-3379ce427130" width="500px">


## Core

<img src="https://github.com/user-attachments/assets/2988d9f4-e85c-4e59-bb3b-2401f0064216" width="500px">

The Core tab holds attributes, abilities and those advantages that are active on the sheet.


### Attributes

To add a permanent bonus to an Attribute you can do this under Settings Tab -> Attributes.


### Abilities

If an ability is marked with an exclamation point that means you can have an speciality to that one, if it is green then there are a speciality saved, yellow means no speciality has been added.

If you set the sheet to edit then you will be able to change what names an existing ability is called. This is primarily thought to be used with abilities like Craft and so on. The change is in name only.

If you want to add Abilities that aren't listed or if you need to increase the max rating of an ability then you can do this under Settings Tab -> Abilities. See [Secondary Abilities](https://github.com/JohanFalt/Foundry_WoD20/wiki/Feature:-Secondary-Ability) for details.

<img src="https://github.com/user-attachments/assets/29ba1895-b676-4fe5-bae0-553aba817fde" width="500px">


### Advantages

To clear Willpower or Blood Pool, both permanent or temporary you reduce it to 1, then click on '1' again and it will clear.

To set your decided morality e.g Humanity you set this at Settings -> Attributes.

### Health

Health is handled by you left-click on the health boxes and then they add bashing damage to them. Clicking on a box with a damage on it already will increase it one step up. If the damage already was Aggravated then it will be cleared.

If you right-click a health box then it will automatically be cleared.


## Disciplines

To add a Discipline, Discipline Path or a Ritual you can either click on the <img src="https://github.com/user-attachments/assets/9f4da775-3973-41f5-96b9-8975fd454473" width="25px"> icon or you can create them as items in Foundry. Create a Power item, set its type and then you are done. You then drag the power itself to the sheet that are to have it.

How this is done can be read [HERE](https://github.com/JohanFalt/Foundry_WoD20/wiki/Feature:-Powers).

<img src="https://github.com/user-attachments/assets/bd399625-82fc-4807-8d99-a729086a19f6" width="500px">


## Combat

Adding weapons or armors can be done by creating them in the World as create Melee Weapon Item, Ranged Weapon Item or Armor Weapon item and then drag them to the sheet, or click on the <img src="https://github.com/user-attachments/assets/9f4da775-3973-41f5-96b9-8975fd454473" width="25px"> icon.

Armor Ratings are automatically added if the armor is marked as equipped. More than one armor can be equipped at the same time.

<img src="https://github.com/user-attachments/assets/519284f6-1b40-4e36-ab43-0d909b8cc2e9" width="500px">


## Gear

<img src="https://github.com/user-attachments/assets/6e4d5db3-d363-47f3-a0d0-e94afa04d7c4" width="500px">


## Feature

By clicking on the <img src="https://github.com/user-attachments/assets/9f4da775-3973-41f5-96b9-8975fd454473" width="25px"> icon you add the type of feature you wish to add to the sheet. 

<img src="https://github.com/user-attachments/assets/7cf31998-701d-4375-9d31-b593a1e3c77b" width="500px">


## Effect

On the Effect tab you see all bonuses that the sheet has listed on itself. Here you can activate or deactivate these.

<img src="https://github.com/user-attachments/assets/2b76b191-6e0c-411b-be4c-682bc8dc23a6" width="500px">


## Settings

### Attributes

<img src="https://github.com/user-attachments/assets/67ccd510-a8d2-4c0b-b5e7-cc681f76771c" width="500px">


**Altering values**

You are able to change the base values of an attribute by either giving it a permanent bonus or increase its maximum base value.

* **Value** is the value of the attribute in itself.

* **Bonus** is if you wish to add a permanent dice bonus to the attribute.

* **Total** is the calculated value of the attribute.


**Character path**

If you use other than Humanity you change that under Character path and add the type of Bearing you use.


**Selected Virtues**

If other than Conscience or Self-Control is used just change that here.


**Give bonus to frenzy rolls**

Adds an automatic dice (or removes) to the base dice pool of frenzy rolls.

### Abilities

If you need to add an ability that are not displayed on the sheet you just press eye icon.

<img src="https://github.com/user-attachments/assets/fb9c4c0f-1ca7-4922-8e45-377d2b298a98" width="500px">


#### Secondary Abilities

To read more about [Secondary Abilities](https://github.com/JohanFalt/Foundry_WoD20/wiki/Feature:-Secondary-Ability) click the link.

### Combat

If you need to alter which type of damage you are allowed to soak. The total soak value is also listed per type of damage in the first box. The second one holds the number of bonus dices you might have in a particular type of damage.

If you for some reason have more health boxes than normal you can alter this in the value box under Health.\
Altering the penalty box alters the wound penalty for that level.

<img src="https://github.com/user-attachments/assets/f2b1e182-7cd2-46b2-a3c3-2776db48a87a" width="500px">


### Sheet settings

<img src="https://github.com/user-attachments/assets/b3b4d591-d11c-42a1-ba41-38a81bad78e2" width="500px">

**Era**

By default the sheet belongs to Modern Era. But if you wish to shift a sheet to an alternative Era just click the appropriate button. This will shift the abilities around so correct abilities are visible.

**Graphics**

- Use special sheet font - This setting is for if you wish the sheet to show the typical creature font or not.
- Dice settings - This setting is for if you want to have the dices show that the roll comes from a vampire or if you want to change the color of your rolls into something else.


