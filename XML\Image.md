The XML element contains the image for all animations.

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

_Type: String/CDATA_

The main image for your application. This image contains all possible frames for your animations. With the sample image, it is possible to create 2 animations: **walk** and **run** animations.

**Note: each animation frame must have the same size! So you can't create an animation frame of size 40x40 and another with the size of 60x60.**

The image is a base64 encoded string, use this tool: [image to base64](http://esheep.petrucci.ch/?p=tools&s=base64) to generate the string from your PNG image.

(*) Transparency is allowed, but only with 100% or 0%! If you add a 50% alpha, the pixels will be replaced by the window background color. This, because C# doesn't allow half transparency on the windows-form.

### &lt;transparency&gt; ![element](http://esheep.petrucci.ch/Images/element.png) ![required](http://esheep.petrucci.ch/Images/required.png)
_Max occurs: 1_

_Type: String/Color_

On Windows, each window has a background color. This application use a C#-function that remove the background from the window. To do this, a transparency color must be defined. So each pixel in the window with exactly this color will be transparent. Default value is "Magenta", but if you use magenta for your pet, you should insert another color. Use one of the .NET colors: [Microsoft colors](https://msdn.microsoft.com/en-us/library/system.windows.media.colors(v=vs.110).aspx#Anchor_4)