Public Link for all current datatypes [Link!](https://drive.google.com/drive/folders/1-x56ZiLBlJx0b2_0WEu4C6xVW0LdS4Mn?usp=sharing)

In one turret, there are three main data types. That being:
- recipedata
- bulletdata
- typedata

# recipedata
recipedata is what determines the crafting recipe for items. The first json key is the base item (e.g: wood), The second one is the converter (e.g: furnace), then the value of the second one is the final product (e.g: charcoal).

Here is an example with copper being refined into copper bullets `"copper":{
		"refiner":"copperbullet"
	}`

recipedata for each item isn't limited to one converter, but instead can by any amount. `"ironore":{
		"furnace":"iron",
		"refiner":"cog"
	},`

## Constructor Building
The constructor building (that one that takes two inputs) handles recipes a bit differently. It first takes its two items (e.g: woodbullet and cog), both **sorted alphabetically** (e.g: cog and woodbullet), then with a "." in the middle (e.g: cog.woodbullet)

Here is an example with superscatter bullets `"bronzebullet.reinforcedbullet":{
		"constructor":"superscatter"
	}`

# bulletdata
Bulletdata is where item's combative traits are stored. bulletdata has only one required property, that being damage.

Heres an example with ironbullet `"ironbullet":{
		"damage":7
	}`

> **NOTE: The market gives 5 * damage currency of the item that is inputted, so keep that in mind when balancing items!**

bulletdata can have the following additional effects. Some will also require additional values, and the ones that do, you will see the recommended value:
- burn
- scatter (3)

Heres an example with effects `"superscatter":{
		"damage":13,
		"scatter":3,
	}`

# typedata
Here is each value in typedata:

"internalname"
>This is the name you will use to reference your item in your mod

"displayname"
>The visual name of your item in things like UI

"sizex"
"sizey"
> for the time being, both should have the same value. They should both be 1 or 2

"inputside":
> a string of the name of the input side. (e.g: "east")

"outputside"
> a string of the name of the output side. (e.g: "west")

"freeinput"
> set to true or false depending if you want your tile to behave like conveyors (they take input from all sides)

"inputcount"
> Recommended to set to 1, but is the amount of inputs the tile can have at once.

"outputcount": 1
> Recommended to set to 1, but is the amount of outputs the tile can have at once.

"showprogress"
> When set to true, it will cause progress bars to appear over the tile when its running

"worktime"
> The amount of time it takes for the tile to do its action

"price"
> Price of the item

"subtype"
> The subtype isnt just a visual category, but entirely chooses the action the tile will do. There are three main subtypes, that being "transporters", "producers" and "converters".

 ## typedata for 2x2
The only thing that changes for 2x2 tiles is inputside and output side
It is nice to imagine your 2 by 2 tile as this:

![image](https://github.com/user-attachments/assets/55760692-c84e-408b-a6f0-46d2c74bc256)

No matter the rotation of your tile it always stays like this. 0,0 is always in bottom left.

The new inputside and outputside are formatted like this: `{"pos":"(0, -1)","side":"north"}`

First, its the position (refer to the image above) then the side its on. This example has its inputside/outputside on the bottom-left's south face. `{"pos":"(0, 0)","side":"south"}`


## typedata for producer subtype
Producers create resources from thin air, and thus gain a new value in their typedata called 'material'. This material is the item they create. It uses the same identifier syntax like every other item reference.

Heres an example: `"material":"def:wood"`