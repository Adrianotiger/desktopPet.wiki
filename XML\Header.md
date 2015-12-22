The XML element contains the animation information.

Example:
```xml
<header>
    <author>Adriano</author>
    <title>sheep</title>
    <version>1.0</version>
    <info>Info about this animation and maybe a link to the author webpage.</info>
    <application>1</application>
    <home><![CDATA[iVBORw0KGgoAAAANSUhEUgAAA ... AAAAAElFTkSuQmCC]]></home>
    <icon><![CDATA[AAABAAIAEBAAAAAAIABoBAAAJ ... AAAAAAAAAAAAAAAA]]></icon>
</header>
```

# header element
Is the child of the [root](https://github.com/Adrianotiger/desktopPet/wiki/XML%5CStructure) of the XML document.

This element doesn't have any attributes, only child elements.

### &lt;author&gt; ![element](http://esheep.petrucci.ch/Images/element.png) ![required](http://esheep.petrucci.ch/Images/required.png)
_Max occurs: 1_

_Type: String_

Author of the animation, can be a username, name or email.

### &lt;title&gt; ![element](http://esheep.petrucci.ch/Images/element.png) ![required](http://esheep.petrucci.ch/Images/required.png)
_Max occurs: 1_

_Type: String_

Title of the animation, can be a simple title or the name of your pet. This text is used also on the webpage to list up the animation.


### &lt;version&gt; ![element](http://esheep.petrucci.ch/Images/element.png) ![required](http://esheep.petrucci.ch/Images/required.png)
_Max occurs: 1_

_Type: String_

Version of the animation. Once the animation is ready to be used Worldwide, you can upload it to the webpage (http://esheep.petrucci.ch).


### &lt;info&gt; ![element](http://esheep.petrucci.ch/Images/element.png) ![required](http://esheep.petrucci.ch/Images/required.png)
_Max occurs: 1_

_Type: String_

A description of your animation. This text is visible on the webpage if a user want to see some information about the animation and is visible in the info-dialog box on the application itself.


### &lt;application&gt; ![element](http://esheep.petrucci.ch/Images/element.png) ![required](http://esheep.petrucci.ch/Images/required.png)
_Max occurs: 1_

_Type: Number_

Application version. With a new application, it is possible that some xml doesn't work anymore. With this application version, you can specify for what application it was designed. **You need to insert the value "1"**

### &lt;home&gt; ![element](http://esheep.petrucci.ch/Images/element.png) ![required](http://esheep.petrucci.ch/Images/required.png)
_Max occurs: 1_

_Type: String/CDATA_

The home image for your application. This is an image located on the bottom right of your screen and let the user to add more pets on the desktop, to see the about dialog box (with your informations) and to exit the application. There is no limit to the size, but it should be between 64x64px and 128x128px. Bigger images are not welcome by the users and your animation will probably get a negative vote.
The image is a base64 encoded string, use this tool: [image to base64](http://esheep.petrucci.ch/?p=tools&s=base64) to generate the string from your PNG image.

(*) Transparency is allowed, but only with 100% or 0%! If you add a 50% alpha, the pixels will be replaced by the window background color. This, because C# doesn't allow half transparency on the windows-form.

### &lt;icon&gt; ![element](http://esheep.petrucci.ch/Images/element.png) ![required](http://esheep.petrucci.ch/Images/required.png)
_Max occurs: 1_

_Type: String/CDATA_

The icon for your application. This is an icon used to show the application image with "ALT-TAB" or in the taskbar. Must be a .ico windows file.
The image is a base64 encoded string, use this tool: [image to base64](http://esheep.petrucci.ch/?p=tools&s=base64) to generate the string from your ICO image.





