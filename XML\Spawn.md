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

Position of the upper/left corner of your image.

### &lt;tilesy&gt; ![element](http://esheep.petrucci.ch/Images/element.png) ![required](http://esheep.petrucci.ch/Images/required.png)
_Max occurs: 1_

_Type: Number_

How many images in a column (rows). If your image has a height of 80px and tilesy is 2, every frame will have a height of 40px (80px / 2).

### &lt;png&gt; ![element](http://esheep.petrucci.ch/Images/element.png) ![required](http://esheep.petrucci.ch/Images/required.png)
_Max occurs: 1_

_Type: String/CDATA_

The main image for your application. This image contains all possible frames for your animations. With the sample image, it is possible to create 2 animations: **walk** and **run** animations.

**Note: each animation frame must have the same size! So you can't create an animation frame of size 40x40 and another with the size of 60x60.**

The image is a base64 encoded string, use this tool: [image to base64](http://esheep.petrucci.ch/?p=tools&s=base64) to generate the string from your PNG image.

(*) Transparency is allowed, but only with 100% or 0%! If you add a 50% alpha, the pixels will be replaced by the window background color. This, because C# doesn't allow half transparency on the windows-form.

### &lt;transparency&gt; ![element](http://esheep.petrucci.ch/Images/element.png) ![required](http://esheep.petrucci.ch/Images/required.png)
_Max occurs: 1_

_Type: String/Color_

On Windows, each window has a background color. This application use a C#-function that remove the background from the window. To do this, a transparency color must be defined. So each pixel in the window with exactly this color will be transparent. Default value is "Magenta", but if you use magenta for your pet, you should insert another color. Use one of the .NET colors: [Microsoft colors](https://msdn.microsoft.com/en-us/library/system.windows.media.colors(v=vs.110).aspx#Anchor_4)