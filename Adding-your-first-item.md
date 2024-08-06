Heres the tutorial for adding your first item!
## PREREQUISITES
It is highly encourged to check out these pages before continuing!
- [Item Formatting](https://github.com/Kaplin86/OneTurret-ExampleMod/wiki/Item-Formatting)
- [Proper Spriting](https://github.com/Kaplin86/OneTurret-ExampleMod/wiki/Proper-Spriting)

# Dataside
We will start with the dataside of your mod. In any folder of your mod, add a new json. The json's name can be anything, but I typically set it to the item's name for simplicity.

![image](https://github.com/user-attachments/assets/7deacf82-90e4-4965-aafc-1ceba06b93bd)

First, Lets add in the following values to this json:

"internalname", which in this case i will be calling "examplyitem"

"displayname", which for this example i will be setting to "Example-like item"

"bulletdamage", which i will set to `{"damage":3}`

then finally

"recipedata", which i will be putting as `{"def:furnace":"def:copper"}`

> In this example, exampleyitem will go into a default furnace then turn into default copper

![image](https://github.com/user-attachments/assets/1705b5f2-1e4e-4658-865f-9f0e5abb9424)

# Visualside
In any folder, add this png to your mod. Feel free to change it however you see fit, or make your completely own texture. [Proper Spriting](https://github.com/Kaplin86/OneTurret-ExampleMod/wiki/Proper-Spriting) has sources you can take from to help you create!

![ExampleItem](https://github.com/user-attachments/assets/5292e579-7862-4f40-bc76-a5c358a4e26a)

![image](https://github.com/user-attachments/assets/c0be2151-6719-4a1c-bd69-a14f360a53fc)

Now that you have your image imported, simply rename the image to the internalname in the json. So in this example, it would be "examplyitem".

![image](https://github.com/user-attachments/assets/ebcdb055-9f13-4daf-8655-d8daa51b66e4)

# Overwriting recipes
But wait, if you think about it, we have nothing that turns into our new examplyitem! So we will need to overwrite a recipe to create this new item.

In this tutorial we will have it so when wood goes into a furnace, rather than making charcoal it makes examplyitem.

Inside of your recipedata value, add "def:wood":{}

![image](https://github.com/user-attachments/assets/0071413e-4ab6-465e-b1ea-772101b1bfce)

Anything thats inside of that {} will replace that item for wood. So to replace the furnace recipe, we simply add "def:furnace":"examplyitem"

![image](https://github.com/user-attachments/assets/52aa0abb-d2f9-41cd-be2a-add295c3105a)

# Congrats!
You added your item!

![image](https://github.com/user-attachments/assets/50c0b43b-b48c-4e06-8f39-d562d78970d6)
