The XML element contains the spawn data (animation initialisation).

You need at least one spawn element. This element describe the initial position and direction of your pet.
It gives also the next animation that should be executed.

If you create 2 or more spawn elements, the pet could use one of them to enter in the desktop (use probability to increase the probability to use one or another spawn).

Example:
```xml
<spawn probability="100" id="1">
    <x>screenW+10</x>
    <y>areaH-imageH</y>
    <direction>left</direction>
    <next probability="100">1</next>
</spawn>
```

# spawn element
Is the child of the [root](https://github.com/Adrianotiger/desktopPet/wiki/XML%5CStructure) of the XML document.

### probability ![attribute](http://esheep.petrucci.ch/Images/attribute.png) ![required](http://esheep.petrucci.ch/Images/required.png)
_Type: Number_

Probability to execute this spawn at beginning. If this is the only spawn element, you can insert whatever you want. Else, try to have a sum of 100 (with all spawn elements), so you can see the probability in %.

### id ![attribute](http://esheep.petrucci.ch/Images/attribute.png) ![required](http://esheep.petrucci.ch/Images/required.png)
_Type: Number_

Beginning with 1, you can add more spawn elements (each with another ID - incremented by 1).

This ID is not yet used, but in future, after an animation is over without a "defined next animation", one of the ID can be selected as spawn.

### &lt;x&gt; ![element](http://esheep.petrucci.ch/Images/element.png) ![required](http://esheep.petrucci.ch/Images/required.png)
_Max occurs: 1_

_Type: String_

X-position of the upper/left corner of your image at beginning.
Open defined [strings for coordinates](../XML%5CCoordinate) to see what you can insert.

### &lt;y&gt; ![element](http://esheep.petrucci.ch/Images/element.png) ![required](http://esheep.petrucci.ch/Images/required.png)
_Max occurs: 1_

_Type: String_

Y-position of the upper/left corner of your image at beginning.
Open defined [strings for coordinates](../XML%5CCoordinate) to see what you can insert.

### &lt;next&gt; ![element](http://esheep.petrucci.ch/Images/element.png) ![required](http://esheep.petrucci.ch/Images/required.png)
_Max occurs: 1_

_Type: Number_

Next animation ID.

