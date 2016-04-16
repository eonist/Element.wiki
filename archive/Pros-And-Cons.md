###Pros
**Why not just use UI Builder and xib files??** writing Interface code as code is preferable if you need to use a version control system. And you need to use a version control system.

**Easy to understand for newcomers** since classes are kept as simple as possible, extra functionality can be added via extension or via creating new components that conform to the core Element class

**Familiar to web-developer** since it uses the basic css3 syntax with some extra sass like features

**Easily switch between "looks"** simply by swapping .css files and .svg files

**Plays nice outside xcode**. you can use Atom.io or Sublime with Element, since its all regular swift cod. no .xib files etc

**Access all areas** Unlike Xcode Interface builder you can see all the underlying code. Everything from how the Scroll bar components works to how the List dataProvider parses XML data to List items. Since everything is open-source nothing is hidden. Everything is open and there are no mysterious private api's. Discover a bug in any of the default Components? File an issue in the GitHub issue tracker and it should be fixed shortly. 


###Cons
Does not come with a visual editor. This is for code only. For now. Visual Editor is in the works. 

Does not work in IOS. The core is built with quartz and core graphics. CALayers are used when applicable. So porting or even directly supporting IOS is on the drawing table. 

Does not support "live" preview of design changes to either svg or css. This is in the works. A work around for now is to start the .app after a change to either css or svg. This is a semi-live workflow that works.