The XML element contains the image for all animations.

**Note: each animation frame must have the same size! So you can't create an animation of size 40x40 and another with the size of 60x60.**

Example:
```xml
<image>
    <tilesx>2</tilesx>
    <tilesy>2</tilesy>
    <png><![CDATA[iVBORw0KGgoAAAANS ... wuDY9z7axAAAAAElFTkSuQmCC]]></png>
    <transparency>Magenta</transparency>
</image>
```
Sample image:

![2x2 image grid](http://esheep.petrucci.ch/Images/sheep2x2.png)

# image element
Is the child of the [root](https://github.com/Adrianotiger/desktopPet/wiki/XML%5CStructure) of the XML document.

This element doesn't have any attributes, only child elements.

### &lt;tilesx&gt; ![element](http://esheep.petrucci.ch/Images/element.png) ![required](http://esheep.petrucci.ch/Images/required.png)
_Max occurs: 1_

_Type: Number_

How many images in a row (columns). If your image has a with of 80px and tilesx is 2, every frame will have a width of 40px (80px / 2).

### &lt;tilesy&gt; ![element](http://esheep.petrucci.ch/Images/element.png) ![required](http://esheep.petrucci.ch/Images/required.png)
_Max occurs: 1_

_Type: Number_

How many images in a column (rows). If your image has a height of 80px and tilesy is 2, every frame will have a height of 40px (80px / 2).

### &lt;png&gt; ![element](http://esheep.petrucci.ch/Images/element.png) ![required](http://esheep.petrucci.ch/Images/required.png)
_Max occurs: 1_

_Type: Number_

How many images in a column (rows). If your image has a height of 80px and tilesy is 2, every frame will have a height of 40px (80px / 2).