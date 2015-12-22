The XML element contains the next animation data.

This element is used in the **sequence**-element, **border**-element and **gravity**-element to describe the next animation sequence.

Example:
```xml
<next 
    probability="10" 
    onlytaskbar="true"
    onlywindow="true">
    7
</next>
```

# next element
Is the child of the [sequence](XML%5Csequence) or [border](XML%5Cborder) or [gravity](XML%5Cgravity) element.

### probability ![attribute](http://esheep.petrucci.ch/Images/attribute.png) ![required](http://esheep.petrucci.ch/Images/required.png)
_Type: Number_

Probability to set this animation as next animation. Value represent a % of the total of probability. The total is the sum of all next-elements probabilities that can be take for the next animation

### only ![attribute](http://esheep.petrucci.ch/Images/attribute.png) ![optional](http://esheep.petrucci.ch/Images/optional.png)
_Type: Option_

Normally, animations will be set anywhere. But you can force to set this animation only on specific positions. So, it is never played if another border/sequence is detected. Pay attention, if you forget a border, your pet can walk outside the screen and you NEVER see it again ;)

Here the possible options to set:

|Option|Description|
|---|---|
|taskbar|next animation is set only if pet is on the taskbar|
|window|next animation is set only if pet is on the window|
|horizontal|next animation is set only if pet reached the horizontal (top, bottom) screen borders|
|horizontal+|next animation is set only if pet reached the horizontal (top, bottom) screen borders or top window|
|vertical|next animation is set only if pet reached the vertical (left, right) screen borders|



### &lt;#text&gt; ![element](http://esheep.petrucci.ch/Images/element.png) ![optional](http://esheep.petrucci.ch/Images/optional.png)
_Max occurs: 1_

_Type: Number_

Next animation ID