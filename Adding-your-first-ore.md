Here is the tutorial for creating a custom ore tile!

## PREREQUISITES
It is highly encouraged to check out these pages before continuing!
- [Proper Spriting](https://github.com/Kaplin86/OneTurret-ExampleMod/wiki/Proper-Spriting)
- [Datatypes](https://github.com/Kaplin86/OneTurret-ExampleMod/wiki/Datatypes)

# Dataside
We will start by creating a simple item which will be the result of a drill mining our ore
>see [Adding your first item](https://github.com/Kaplin86/OneTurret-ExampleMod/wiki/Adding-your-first-item) on how to make a custom item

![image](https://github.com/user-attachments/assets/8c086cd4-31d1-46a8-84de-4e2eb882c65f)

Now we will add a "orelevel" property to our ore
>"orelevel" will make it define how much of our ore we want to appear, -1 for none and 1 for the full map

![image](https://github.com/user-attachments/assets/52110574-3d03-4f1e-98fb-3cd5a07f4242)

Believe it or not, that is all we need for the dataside!!

# Visualside

In any folder we will add 2 textures, one for our ore and one for the ore tile
>The ore tile image has to be called [Your ore]-TILE so in my case im calling it jade-TILE

![image](https://github.com/user-attachments/assets/c25a488d-f28b-4582-a4e7-937077ea1c7d)

and now the ore will work!!

# Testing

make or modify a custom map to add your ores
> When editing your map's ore spawning data reference your mods identifier then your ore 

![image](https://github.com/user-attachments/assets/e8d84df3-23d9-44c1-a7bc-cb7662e8924e)

# Congrats

Now your all set! go test your ore with a drill and let your creativity run wild!!!

![image](https://github.com/user-attachments/assets/3e331d0e-0e1b-4b32-868b-34cf3d2af0f2)
