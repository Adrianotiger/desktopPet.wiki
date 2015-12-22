If you want set a position of the image, you can insert a number but you can also insert a calculation.

It is impossible to set an absolute value if every user has a different screen and every animation has a different size.

If you want, instead of a value for the **x** position, you can insert something like that:

```
screenW-50*random-imageW
```

Defined strings will be replaced with a number.

Here a list of possible strings, you can use:
* **screenW** size - WIDTH - of the current user screen
* **screenH** size - HEIGHT - of the current user screen
* **areaW** size - WIDTH - of the current desktop. Normally this value is equal to screenW.
* **areaH** size - HEIGHT - of the current desktop. ==> screen height - taskbar height = working area
* **imageW** size - WIDTH - of the animation
* **imageH** size - HEIGHT - of the animation
* **random** an integer, random value, from 0 (inclusive) to 100 (exclusive).
