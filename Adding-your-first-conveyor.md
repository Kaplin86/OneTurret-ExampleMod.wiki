Here is the tutorial for adding a custom conveyor type!

# PREREQUISITES
It is highly encourged to check out these pages before continuing!
- [Typedata](https://github.com/Kaplin86/OneTurret-ExampleMod/wiki/Datatypes#typedata)
- [Proper Spriting](https://github.com/Kaplin86/OneTurret-ExampleMod/wiki/Proper-Spriting)

# Dataside
In any folder we will create a basic json for our custom straight conveyor
>see [Adding your first building](https://github.com/Kaplin86/OneTurret-ExampleMod/wiki/Adding-your-first-building) on how to begin this

for a custom conveyor there are 7 types of conveyors we need to add to fully complete it:
- conveyor
- turnconveyor
- revturnconveyor
- twayconveyor
- othertwayconveyor
- otherothertwayconveyor
- threeoneconveyor

for this tutorial we will be using:
- conveyor
- turnconveyor
- threeoneconveyor

>You can apply the steps in this tutorial to make the other 4

to create a custom conveyor we need a "type" so we will be using "fast" as our conveyor type,
all you need to do is create the conveyor json and then in internal name you need the specific name of the conveyor,
for example "conveyor" and then _[YOUR CONVEYOR TYPE]

so, for our straight conveyor this is what it looks like
>fastconveyor.json
```
{
    "internalname":"conveyor_fast",
    "displayname":"Fast Conveyor",
    "sizex":1,
    "sizey":1,
    "inputside": "east",
    "outputside": "west",
    "showprogress":false,
    "worktime":0.1,
    "freeinput":true,
    "price":500,
    "subtype":"transporters"
}
```

![image](https://github.com/user-attachments/assets/1d3367f5-ef35-4cb5-9d33-92030813f082)

There are only 3 things we need to change throughout our different conveyors
I will show you what changed would have to be made to make this turn conveyor

![image](https://github.com/user-attachments/assets/cebe19cd-36fa-4e01-88db-fc7397e45647)

"internalname"
>here we used "conveyor" for a straight one but for this turn we would use "turnconveyor"

"inputside"
>here we used "east" as we can see items will come in from the right but for the turn it would be "north" as we can see items are supose to come from the top

"outputside"
>here we used "west" as we can see items will exit out to the left but for the turn it would still be east as from the image we can see they still exit out to the right


