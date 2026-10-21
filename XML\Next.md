The XML element contains the next animation data.

This element is used in the **sequence**-element, **border**-element and **gravity**-element to describe the next animation sequence.

Example:
```xml
<next 
    probability="10" 
    only="window">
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
|none|next animation is set if hitting ANY border|
|taskbar|next animation is set only if pet is on the taskbar|
|window|next animation is set only if pet is on the window|
|windowSide|next animation is set only if pet reached the left or right of a window|
|horizontal|next animation is set only if pet reached the horizontal (top, bottom) screen borders|
|horizontal+|next animation is set only if pet reached the horizontal (top, bottom) screen borders or top window|
|vertical|next animation is set only if pet reached the vertical (left, right) screen borders|
|vertical+|next animation is set only if pet reached the vertical (left, right) screen borders, window side or pet side borders|
|petSide|next animation is set only if pet reached the left or right of another pet*|

\* petSide animations have special functionality to allow the pets to interact. When pets collide, 3 different things could happen:
1. Both pets play the same random animation

2. One pet has a 50% chance to mimic the other pet's animation.
   * ex: eSheep64 has all its sleeping animations set as petSide animations with 0 probability. This way, if a sheep encounters a sleeping sheep, it has a 50% chance to sleep as well.
   <img width="550" height="250" alt="image" src="https://github.com/user-attachments/assets/29b8a0cd-9d22-4633-8d64-508417115b62" />

3. If the pets have no animations in common, they both pets play different random animations



### &lt;#text&gt; ![element](http://esheep.petrucci.ch/Images/element.png) ![required](http://esheep.petrucci.ch/Images/required.png)
_Max occurs: 1_

_Type: Number_

Next animation ID