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

### header ![element](http://esheep.petrucci.ch/Images/element.png) ![required](http://esheep.petrucci.ch/Images/required.png)
Animation description (Author, Info, Icon).
This element is described in the [header](https://github.com/Adrianotiger/desktopPet/wiki/XML%5Cheader) page.





