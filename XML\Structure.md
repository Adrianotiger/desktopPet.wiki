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

### xmlns <sup style="color:red;">[attribute]</sup> <sup style="color:red;">required</sup>
<font color=red>test</font>
