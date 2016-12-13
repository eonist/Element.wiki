# How does it work:

1.  [Element](#)
2.  [Skin](#)
-  [GraphicsSkin](#)
4.  [Graphics](#)
5.  [Style](#)
5.  [SkinState](#)
6.  [StyleManager](#)
7.  [Layout alignment](#)
8.  [Custom graphics](#)

### Element (is an NSView)

- Element has 3 parts: Skin, Style and State
- Every GUI component has 1 Element

### Skin (There are 2 types of Skin classes)
1. GraphicsSkin
2. TextSkin (NSTextField)

#### GraphicsSkin (is a NSView)
And has 1 or more Graphics classes 

#### Graphics (is an NSView)
The Graphics class has 2 CAShape classes attached:
1. LineShape 
2. FillShape

There are 2 Shape layers so that we can update each one separately. 

A core Graphic class is decorated to allow for many variations, Gradient, Solid, Translucent, with or without drop-shadow, SVGGraphic etc

### Style

A style has Selectors, StyleProperties
1. A StyleProperty contains all the graphics attributes that can style a Skin
2. A Selector contains the address of which Element should be styled

### SkinState

The state is just a string that changes over time when the user interacts with the Element. Can be overDownCheckedFocused etc. then the Element is styled accordingly, by looking for a style that matches this combination of states. 

### StyleManager
The StyleManager derives its styles by parsing a .css file
It supports chain importing other .css files 

#### Layout alignment
GUI components are aligned and positioned through .css layout rules.
Float, clear, display etc. components can also be positioned manually with swift code. 

#### Custom graphics:
Multiple SVG vector graphics can be easily inserted in any Skin. 