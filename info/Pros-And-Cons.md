###Pros
**Why not just use UI Builder and xib files??** writing Interface code as code is preferable if you need to use a version control system. And you need to use a version control system.

**Easy to understand for newbies** since classes are kept as simple as possible, extra functionality can be added via extension or via creating new components that conform to the core Element class

**Familiar to webdeveloper** since it uses the basic css3 syntax with some extra sass like features

**Easily switch between "looks"** simply by swaping .css files and .svg files

**Plays nice outside xcode**. you can use Atom.io or Sublime with Element, since its all regular swift cod. no .xib files etc



###Cons
Does not come with a visual editor. This is for code only. For now. Visual Editor is in the works. 

Does not work in IOS. The core is built with quartz and core graphics. CALayers are used when applicable. So porting or even sirectly supporting IOS is on the drawing table. 


