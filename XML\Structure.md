The XML contains images and animation directives.

schemaLocation is http://esheep.petrucci.ch and the xsd file is located on github.

So, every XML need this section:

```xml
<?xml version="1.0" encoding="utf-8"?>
<animations xmlns="http://esheep.petrucci.ch/" 
            xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
            xsi:schemaLocation="http://esheep.petrucci.ch/ https://raw.githubusercontent.com/Adrianotiger/desktopPet/master/Resources/animations.xsd">
  ...
   [XML ELEMENTS]
  ...
</animations>
```

# animations element
Is the root of the XML document.

### xmlns ![attribute](http://esheep.petrucci.ch/Images/attribute.png) ![required](http://esheep.petrucci.ch/Images/required.png)
This is always **http://esheep.petrucci.ch/**

### xmlns:xsi ![attribute](http://esheep.petrucci.ch/Images/attribute.png) ![required](http://esheep.petrucci.ch/Images/required.png)
It follows the W3C standards schematics from 2001 and is always **http://www.w3.org/2001/XMLSchema-instance**

### xsi:schemaLocation ![attribute](http://esheep.petrucci.ch/Images/attribute.png) ![required](http://esheep.petrucci.ch/Images/required.png)
Namespace is **http://esheep.petrucci.ch/** and the location is on github:
**https://raw.githubusercontent.com/Adrianotiger/desktopPet/master/Resources/animations.xsd**

### &lt;header&gt; ![element](http://esheep.petrucci.ch/Images/element.png) ![required](http://esheep.petrucci.ch/Images/required.png)
_Max occurs: 1_

Animation description (Author, Info, Icon).
This element is described in the [header](XML%5Cheader) page.

### &lt;image&gt; ![element](http://esheep.petrucci.ch/Images/element.png) ![required](http://esheep.petrucci.ch/Images/required.png)
_Max occurs: 1_

Animation image, an image with all possible positions and description of the image.
This element is described in the [image](XML%5Cimage) page.

### &lt;spawns&gt; ![element](http://esheep.petrucci.ch/Images/element.png) ![required](http://esheep.petrucci.ch/Images/required.png)
_Max occurs: 100_

Spawns description, where the animation should begin (start location of the animation). Contains a list of spawns described in the [spawn](XML%5Cspawn) page.

### &lt;animations&gt; ![element](http://esheep.petrucci.ch/Images/element.png) ![required](http://esheep.petrucci.ch/Images/required.png)
_Max occurs: unlimited_

Animations description, how the image should move on the screen. Contains a list of animations described in the [animation](XML%5CAnimation) page.

### &lt;childs&gt; ![element](http://esheep.petrucci.ch/Images/element.png) ![required](http://esheep.petrucci.ch/Images/required.png)

Childs description, how the image should move on the screen. Contains a list of animation childs described in the [child](XML%5CChild) page.





