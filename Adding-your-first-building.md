Heres the tutorial for adding your first building!
## PREREQUISITES
It is highly encouraged to check out these pages before continuing!
- [Typedata](https://github.com/Kaplin86/OneTurret-ExampleMod/wiki/Datatypes#typedata)
- [Proper Spriting](https://github.com/Kaplin86/OneTurret-ExampleMod/wiki/Proper-Spriting)

# Dataside
We will start with the dataside of your tile. In any folder of your mod, add a new json. The json's name can be anything, but I typically set it to the building's name for simplicity.

![image](https://github.com/user-attachments/assets/1bef0e56-0b67-41cc-ab02-254669f0d60f)

First, Lets add in the following values to this json:

"internalname", which i will set to "newbuilding"

"displayname", which will be "cool building"

"price", which will be set to 250

![image](https://github.com/user-attachments/assets/584e79ea-ea75-4375-b1e6-134a09ed9de2)

Now for some less obvious stuff. We are going to add  "freeinput" and "showprogress"

Set freeinput to false and showprogress to true. Freeinput, when true, will allow tiles to gain any item from all direction like conveyors. Showprogress causes the progress bars to appear over tiles.

![image](https://github.com/user-attachments/assets/e9b4d3be-ee6f-4436-a967-c2ed2754b347)


Now that we have that, we will get to the juicy part and make a producer!

## start of the producer shenanigans

Start out by setting the values sizex and sizey to 1.

Since this is a 1x1 tile, we can format it with a single string stating the side (eg:"north")

"outputside": "west"

since this is a producer, we dont need a inputside

"inputside": "null"

![image](https://github.com/user-attachments/assets/929da2d4-916c-4f0d-bcdb-e2ec1c316a89)

set worktime to 1. Worktime is the amount of seconds it takes for a tile to do its respective action.

This next part is important, add a variable called "subtype". There are three subtypes that being "transporter", "producer", and "converter". Set it to "producer" since thats the tile we are making. 

![image](https://github.com/user-attachments/assets/9331e098-63fb-4cf1-b2e4-0bea99278fd5)

And to finish it off, add a value called "material". Its a value that only matters to producers and it choses what item the producer makes.

In this case, Im going to set the material to "def:wood", that way it makes wood. BUT if you have an item from the previous tutorial, you can simply put in the item's internal name.

![image](https://github.com/user-attachments/assets/997667e4-338f-426b-ab95-d0f0689db43c)



# Visualside
In any folder, add this png to your mod. Feel free to change it however you see fit, or make your completely own texture. [Proper Spriting](https://github.com/Kaplin86/OneTurret-ExampleMod/wiki/Proper-Spriting) has sources you can take from to help you create!

![image](https://github.com/user-attachments/assets/d0a19cdc-2bbc-4b1b-9dcd-303c75f2f1c3)


![image](https://github.com/user-attachments/assets/72cdab56-c1b2-41bb-9427-0880eeef61e3)



Now that you have your image imported, simply rename the image to the internalname in the json. So in this example, it would be "newbuilding".

![image](https://github.com/user-attachments/assets/ba5f9744-5a35-4438-bd64-bc1329f6fcbc)

# Overwriting tile's data
In this section of the tutorial, I will go over how to change things about another tile.

Inside your own tile's json, add in the name of the tile you want to overwrite (remember the identifier syntax still applies!) and set the value of it to {}

This example I will setting it to the default one-turret drill

![image](https://github.com/user-attachments/assets/000f2a31-68ba-4054-a809-19299f6b4e1c)

Now, any value you add in will overwrite that of the tile's. Im going to change the price to make it SUPER cheap!

![image](https://github.com/user-attachments/assets/9eb89b90-8703-4f26-b637-38ab28aba4aa)


# Congrats!
You added your tile!

![image](https://github.com/user-attachments/assets/7c4f5db8-c7c4-4010-b8a5-2a9a7f52fb42)