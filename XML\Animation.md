The XML element contains the animation data (frames, movements and directives).

You need at least one animation element. This element describe how the pet should move around the screen and what should happens if the pet detects a collision or has ended the animation.
At the end, it gives the next animation that should be executed.

An animation is started after a spawn or after another animation was finished.

Example:
```xml
<animation id="1">
    <name>walk</name>
    <start>
      <x>-4</x>
      <y>0</y>
      <interval>150</interval>
    </start>
    <end>
      <x>-4</x>
      <y>0</y>
      <interval>150</interval>
    </end>
    <sequence repeat="20" repeatfrom="0">
      <frame>2</frame>
      <frame>3</frame>
      <next probability="10" onlytaskbar="true">7</next>
      <next probability="90">1</next>
    </sequence>
    <border>
      <next probability="100">2</next>
    </border>
    <gravity>
      <next probability="100">5</next>
    </gravity>
</animation>
```

# animation element
Is the child of the [root](https://github.com/Adrianotiger/desktopPet/wiki/XML%5CStructure) of the XML document.

### id ![attribute](http://esheep.petrucci.ch/Images/attribute.png) ![required](http://esheep.petrucci.ch/Images/required.png)
_Type: Number_

Beginning with 1, you can add more animation elements (each with another ID - incremented by 1).

This ID is used to identify an animation. This value is represented in the "next" element.

### &lt;name&gt; ![element](http://esheep.petrucci.ch/Images/element.png) ![optional](http://esheep.petrucci.ch/Images/optional.png)
_Max occurs: 1_

_Type: String_

Name of the animation. This is used only for debug purposes to see what kind of animation was executed.

**2 animation-strings are predefined:**

|string|description|
|---|---|
|`fall`| if you use this name on your animation, the pet will use automatically this animation if a gravity-loss is detected.
|`drag`| if you use this name on your animation, the pet will use automatically this animation if you pick it up with the mouse.

### &lt;start&gt; ![element](http://esheep.petrucci.ch/Images/element.png) ![required](http://esheep.petrucci.ch/Images/required.png)
_Max occurs: 1_

_Type: Element_

Start values for the animation: frame move values. This element has always 3 childrens:

> ### &lt;x&gt; ![element](http://esheep.petrucci.ch/Images/element.png) ![required](http://esheep.petrucci.ch/Images/required.png)
> _Max occurs: 1_

> _Type: String_

> Single frame move in the X-axis (horizontal movement for each step). 0 means it doesn't move on this axis. Open defined [strings for coordinates](../XML%5CCoordinate) if you want insert dynamic values.

> ### &lt;y&gt; ![element](http://esheep.petrucci.ch/Images/element.png) ![required](http://esheep.petrucci.ch/Images/required.png)
> _Max occurs: 1_

> _Type: String_

> Single frame move in the Y-axis (vertical movement for each step). 0 means it doesn't move on this axis. Open defined [strings for coordinates](../XML%5CCoordinate) if you want insert dynamic values.

> ### &lt;interval&gt; ![element](http://esheep.petrucci.ch/Images/element.png) ![required](http://esheep.petrucci.ch/Images/required.png)
> _Max occurs: 1_

> _Type: String_

> Time between frame moves (timeout to next step). Don't be too fast... Don't use 100% of the CPU for this application! Select a value of at least 50, best value is from 100 to 150. Open defined [strings for coordinates](../XML%5CCoordinate) if you want insert dynamic values.




