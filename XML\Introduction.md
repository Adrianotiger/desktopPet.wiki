The entire animation is stored in this text-file.

Images, movements and behaviours are described here. This allows everyone to develop a new pet and to share it with other users with a single file!

Maybe in future, the extension could be ".pet", so that the application can load automatically this kind of file. At the moment you can drop this xml to your home if you want to load it. Or select one of the animation stored on the webpage.

To edit your XML file, you can use this free tool from Microsoft:

[XML Notepad](https://microsoft.github.io/XmlNotepad/)

## Begin with your own animation!
This is one of the simpliest animation you can write:<br />
```xml
<?xml version="1.0" encoding="utf-8"?>
<animations xmlns="http://esheep.petrucci.ch/" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://esheep.petrucci.ch/ https://raw.githubusercontent.com/Adrianotiger/desktopPet/master/Resources/animations.xsd">

  <header>
    <author>Adriano</author>
    <title>ball</title>
    <petname>Ball</petname>
    <version>1.0</version>
    <info>Simple ball, bouncing from left to right on the screen</info>
    <application>1</application>
    <icon><![CDATA[AAABAAIAEBAAAAAAIABoBAAAJgAAACAgAAAAACAAqBAAAI4EAAAoAAAAEAAAACAAAAABACAAAAAAAEAEAAAAAAAAAAAAAAAAAAAAAAAA////Af///wH///8B////AREAu0kVBbmZEgW0/xcMsf8YDrH/GAu0/xQFuMMSALtxEgC8Ff///wH///8B////Af///wH///8BEgC8FRIAu48SB6//CQag/wsLnv8fH6b/NTWu/0VFtf87OrP/HRaw/xMDuc0SALwV////Af///wH///8BEgC8FRIBudcNB6j/AACa/wAAmf8NDZ//IiKn/zg4r/9ISLb/S0u3/z09sf8aGKj/EgO2/xIAvD3///8B////ARIAu48NB6n/AACa/wAAmv8AAJn/CAic/xoapP8rK6r/Njav/zc3r/8wMKz/Hh6m/w0Kov8TA7nNEgC8FRIAvB8SBrLrAQGa/wAAmf8AAJr/AACa/wEBmf8KCp7/GRmk/x8fpv8gIKb/HByl/xAQoP8DA5v/DAWp/xIAu3ESAbuFCwan/wsLoP8KCp//AACd/wAAnP8AAJ3/AACe/wYGof8KCqP/Cgqk/wgIpP8CAqL/AACh/wQDpv8TBLnDEwS5rQQDqP8nJ7P/KSm0/wAApv8AAKb/AgKo/wkJq/8JCaz/CQms/wICq/8AAKr/AACr/wAAq/8AAK3/EQa5/xQGu/8HBrD/RkbF/zo6wf8BAbD/AwOx/x4euv8wMMD/MjLC/zExwv8cHLz/BAS1/wAAtf8AALX/AAC2/xMKvP8UBrz/Bga7/xQUv/8BAbr/ISHD/yoqxv9AQM3/W1vU/2Fh1v9bW9X/Pz/O/x0dxv8BAb//AADA/wAAwf8TCsH/EwS+rQQDxP8BAcP/NjbP/5aW5/+UlOb/bm7e/3194v+MjOb/fn7j/1RU2v8rK9L/CQnL/wEByv8AAMv/EQXC/xIBvIULBsr/MDDW/6Sk7f+7u/L/yMj0/9DQ9v/GxvT/wcHz/6Oj7v96euf/WVni/ycn2v8HB9X/BQPU/xMEwcMSALwfEgbF6xcX2/+iovD/1NT4/9/f+v/h4fr/29v5/8/P+P+8vPb/lJTw/2Rk6v8pKeL/BQXe/wwF0v8SALxx////ARIAu48OB9X/Li7o/8zM+f/19f3/6Oj8/9bW+v/Bwfj/q6v2/4aG9P9WVvD/FRXq/wgF4/8TA8HNEgC8Ff///wESALwVEgG/1w4H3P8qKvH/mJj4/9LS+//Kyvv/sbH6/5SU+P9ZWfX/GRnz/wkG6v8RA8b/EgC8Pf///wH///8B////ARIAvBUSALyPEQbS/wgE7P8VFff/KCj6/ycn+/8UFPr/BwTz/w4G3/8SAsDNEgC8Ff///wH///8B////Af///wH///8B////AREAu0kUA8CZEQPJ/xsR1/8bEdv/FAfN/xMExZkSALxxEgC8Ff///wH///8B////AQAA//8AAP//AAD//wAA//8AAP//AAD//wAA//8AAP//AAD//wAA//8AAP//AAD//wAA//8AAP//AAD//wAA//8oAAAAIAAAAEAAAAABACAAAAAAAIAQAAAAAAAAAAAAAAAAAAAAAAAA////Af///wH///8B////Af///wH///8B////Af///wH///8BEgC8FRIAvDMSALwzEgC7/xQDu/8WBbr/FQW5/xMDuP8VBbn/FQS6/xMBu/8RALvXEgC8MxIAvDMSALwL////Af///wH///8B////Af///wH///8B////Af///wH///8B////Af///wH///8B////Af///wH///8B////ARIAvGcRALujEwK6/xkKt/8PBK//FQ2s/xsUqv8YE6f/FxOm/yEbq/8hGa3/Fgyv/xQIs/8YCLj/EgC7/xEAu4USALxT////Af///wH///8B////Af///wH///8B////Af///wH///8B////Af///wH///8B////Af///wESALx7EgC6/xYItf8RCar/EQ2j/wYFnf8KCp7/ExOh/x0dpf8nJ6n/MTGt/zc3r/84OLD/Liyu/yEcrf8YD7D/FAS4/xIAu+sSALxd////Af///wH///8B////Af///wH///8B////Af///wH///8B////Af///wESALxTEgC8zRMBu/UWDa3/Cgeg/wMCm/8AAJn/CAid/xUVov8gIKb/LCyq/zg4r/9CQrT/TU24/1dXvP9WVrz/SEi2/y0srf8bF6r/FQm0/xIAu+sSALxT////Af///wH///8B////Af///wH///8B////Af///wH///8BEgC8XRIAu/8TBLf/Eg6o/wEBm/8AAJr/AACa/wAAmf8ICJz/EhKg/x0dpf8oKKn/NDSu/z8/sv9JSbb/UFC5/1FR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7/8YGOz/AgLr/wQD6v8UC9f/EgC76xIAvF3///8B////Af///wH///8B////ARIAvFMSALz/EgTH/wwI3/8DA+r/ISHt/3Z29P/Gxvr/5+f9/+np/P/e3vz/0tL7/8fH+v+5ufn/ra35/6Gh+P+Wlvf/gID2/2Vl9f8+PvL/GBjw/wMD7/8FBe7/Dwjb/xICwf8SALzN////Af///wH///8B////Af///wH///8B////ARIAvF0SALz/EwXE/xMO4f8CAvP/Dg7w/zc38/98fPf/tbX6/8vL+//Ozvz/wsL7/7W1+/+pqfr/mZn6/4CA+f9UVPb/LCz1/wwM8/8CAvT/BwXy/xQL2P8SAsH/EgC8/xIAvCn///8B////Af///wH///8B////Af///wH///8B////ARIAvFMSALzNEgC99RMK1/8LCO7/AgL0/wAA9f8YGPf/NTX4/0ZG+f9PT/r/UFD6/0BA+f8vL/n/HBz5/wQE+f8AAPj/AwL2/xAM7f8TBsv/EgC76xIAvFP///8B////Af///wH///8B////Af///wH///8B////Af///wH///8B////Af///wESALx7EgC8/xQFx/8PBtz/DQjq/wUE9v8CAvn/AwP7/wYG/P8GBvz/BAT8/wMC+/8CAfr/CQbz/wwH5/8TCNf/EwPB/xIAu+sSALxd////Af///wH///8B////Af///wH///8B////Af///wH///8B////Af///wH///8B////Af///wESALxnEQC8oxIAvf8WBsT/DwTR/xII2v8dFuX/IR3x/xsZ9f8hHe3/GhLg/w8E1v8TBsz/FATB/xIAvP8SALyFEgC8U////wH///8B////Af///wH///8B////Af///wH///8B////Af///wH///8B////Af///wH///8B////Af///wESALwVEgC8MxIAvDMRALz/EwK9/xcGwf8YCcT/FgfG/xgIw/8WBb//EgG8/xIAvDMSALwzEgC8MxIAvAv///8B////Af///wH///8B////Af///wH///8B////AQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA]]></icon>
  </header>
  <image>
    <tilesx>1</tilesx>
    <tilesy>1</tilesy>
    <png><![CDATA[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]]></png>
    <transparency>Magenta</transparency>
  </image>
  <spawns>
    <spawn probability="100" id="1">
      <x>-imageW-10</x>
      <y>(random*(areaH-imageH))/100</y>
      <next probability="100">1</next>
    </spawn>
  </spawns>
  <animations>
    <animation id="1">
      <name>goright</name>
      <start>
        <x>5</x>
        <y>0</y>
        <interval>50</interval>
      </start>
      <end>
        <x>6</x>
        <y>0</y>
        <interval>50</interval>
      </end>
      <sequence repeat="20" repeatfrom="0">
        <frame>0</frame>
        <frame>0</frame>
        <next probability="100">1</next>
      </sequence>
      <border>
        <next probability="100" only="vertical">2</next>
      </border>
    </animation>
    <animation id="2">
      <name>goleft</name>
      <start>
        <x>-5</x>
        <y>0</y>
        <interval>50</interval>
      </start>
      <end>
        <x>-6</x>
        <y>0</y>
        <interval>50</interval>
      </end>
      <sequence repeat="20" repeatfrom="0">
        <frame>0</frame>
        <frame>0</frame>
        <next probability="100">2</next>
      </sequence>
      <border>
        <next probability="100" only="vertical">1</next>
      </border>
    </animation>
  </animations>
  <childs>
  </childs>
</animations> 
```

Details about this schema and how to create your own xml, are described [here](https://github.com/Adrianotiger/desktopPet/wiki/XML%5CStructure).