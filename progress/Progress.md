## **CALayer research:**

**NOTE:**
It seems apple struggles with clipping of layer-backed views them selfs. Namely with focus rings. So in lion they introduced the methods: focusRingMaskBounds, drawfocusRingMask, noteFocusRingMaskeChanged to mitigate this problem. Which seems convoluted to me, instead they could just fix the problem in the first place, Since dropshadow isn't effected 

**Best Solution so far**  
So what if you do as the original Element code and have the stroke in a separate view of the fill view, then you align the stroke view according to your positing rules. And since outer dropshow can be applied to the layer it self nothing else needs to be offset. the drawback is that dropshadow gets separated into two places and the extra bit of overhead concerning the extra view for the line. All in all it may not pose that big of an issue. Do more research though but this seems to be a good solution to keep the boat going forward. This approach also lends it self to easily be interchanged with the "correct" solution. (one could also maybe add the outer shadow it self as layer, which is something quartz probably does anyway behind the scene, given how the frame plays such an important role in displaying things correctly) I really think this kind of composition is the way to go, its mentioned many places that composition is a good thing for optimization. So why not composite the stroke the fill and the shadow. ? you will need to test mouse behaviour with this and also gestures i presume.

- [ ] search for focus ring layer clip problem
- [ ] You might want to look at the code from DrawKit aswell, since the problem of clipping may relate to struggles he had, see what he uses for hees views/layers
- [ ] look at that icon xcode tutorial that that guy who makes stream2me made. it may have clues to CALAyer tricks
- [ ] test if you can have a custom path and then add the outer shadow to the layer of that path, does the shadow fit the path? or is there a method that sets the shadow path? 

**NOTE:**  
CAShapeLayer is great for animating between path states

**CAGradientLayer**   
only supports linear gradients apperantly (confirm this) and does it work for osx? (confirm this)

**Updating sublayers**
Apperantly you have to set the layercontentredrawpolacy to ....onsetneedsdisplay in order for sublayers to update correctly when using a custom layer hirarchy. see video at 47:02 session 217 layer backed views from apple

**NOTE**
A good thing about using CALayers is that its almost cross platform from OSX to IOS (source: "6 coreanimation.mov")

```swift
// This is the code to make an NSView a layer HOSTING view
 /*
 The view simply serves as a host for the layer
The layer can be manipulated, sublayers can be added, etc. (more flexibility in terms of Core Animation, but less flexibility when it comes to operating as a standard NSView)
You cannot draw into the view itself, all drawing has to be handled by the view's layer (and its sublayers)
 */
[view setLayer:[CALayer layer]];
[view setWantsLayer:YES];
 
// This is the code to make an NSView a layer BACKED view
/*
In a layer-backed view...

The contents of the view are just cached onto a backing CALayer
Enables you to use some of the Core Animation goodness with the NSView with no changes to the actual drawing code
You cannot manipulate the layer directly, it is owned entirely by the view itself
*/
 
[view setWantsLayer:YES];
```
- Layer-backed views does not refresh sublayers if the parent gets the display = true call

**Idea 1**
To solve the layer-backed view problem with clipping things drawn in CGContext by the frame, one could create an automatic padding and repositioning of the frame if needed. Say if you add -12px y.shadow, then offset the frame by -12px in the y dir. This is definitely not a great solution, but its there. Now investigate further.

**Idea 2**
Another solution would be to offset the frame only when dealing with the stroke. I.e outside, center strokes. and use layer properties for the outer shadow and regular CGContext drawing for the inner shadow. Which ,ay not complicate things that much since offseting a frame is more intune with how things were done in the old Element code. 
- [ ] Keep digging though. cast a wiiiidddeee research net on this one and keep writing things down that you find that may be usefull in the future

**THIS IS KEY:**  
Unlike the single NSView design, layer-backed views are subclasses of NSResponder. Therefore, it is possible to accept mouse and keyboard input at a much lower level.
- [ ] Layer-Backed Views  
- [ ] and watch the vids  

**Discussion:**
When adding animation to your applications, the following guidelines will help you choose the appropriate technology:  

- For the portions of your user interface that only require static, non-rotated, Aqua controls, use Cocoa views.  
- For the portions of your user interface that require simple animation of a view or window's frame, consider using the animator proxy support provided by Cocoa views and windows.  
- For the portions of your user interface that require the ability to display and interact with rotated Aqua controls, use layer-backed Cocoa views.  
- If performance testing indicates that your custom view is processor or time intensive, consider using layer-backed Cocoa views. Remember that layer-backed views use more memory than non-layer-backed views.  
- If your custom views requires extensive user events handling consider using layer-backed Cocoa views.  
- For the portions of your user interface that have considerable graphics and animation requirements and does not rely on Aqua controls, consider using Core Animation layers directly. Using layers directly does require you to handle all user events (mouse and keyboard interaction) yourself by overriding the view that hosts the root layer.  
- Core Animation layers, on the other hand, have the advantage of being computationally much lighter-weight than instances of Cocoa views. This allows you to create interfaces from smaller constituent parts when using Core Animation layers. This can also give Core Animation layers the edge when your application needs to display hierarchies consisting of thousands of layer objects.  



**Layer Advantages**
- Layers support several visual properties that are not exposed in layer-backed views. For example, corner radius and borders.  
- Sublayers can reside outside of a layer’s bounds.  
- Layers support complex masking.  
- Layers are computationally lightweight.  
- Layers support complex transforms.  
- Layout managers provide more flexible control over layer placement.  

**Layer-Backed Views**
- Layer-backed views participate in the responder chain.  
- Layer-backed views receive user events.  
- Layer-backed views support drag and drop.  
- Layer-backed views support accessibility.  
- Layer-backed views support all the standard Aqua controls and views.  
- Layer-backed views support scrolling.  
- Layer -backed views support text input.  

**Common Capabilities**
- Both layers and layer-backed views support a nested hierarchy model with parent-relative coordinate systems.  
- Both layers and layer-backed views support cached contents that require no application interaction for damage redrawing.  
- Both layers and layer-backed views support the full range of media types.  
- Both layers and layer-backed views support overlapping of layers/views with other layers/views outside of the sublayer/subview.  

[apples own core anim overview](https://developer.apple.com/library/mac/documentation/GraphicsImaging/Conceptual/Animation_Overview/AnimationBasics/AnimationBasics.html#//apple_ref/doc/uid/TP40004952-CH7-SW3) 

**HitTesting:**
Because the NSView has an unknown number of layers in its hierarchy, we cannot assume which layer is being clicked just by its location. Fortunately, CALayer has a -hitTest: method designed to solve
this issue. When CGPoint is passed to the root CALayer, it returns the deepest CALayer that the point falls within. This enables you to quickly determine which CALayer has been clicked so that your app can act accordingly.

**Discussion**  
I think what they mean here is that you can travel up the parent view stack from the NSView point of view. Wait a minute. Doesnt this also mean that all interaction code needs to reside in the Root NSView?, unless you can override hittest etc. Hmmm

**Handle mouse event (click) in CALayer sublayers**:  
The GeekGameBoard sample app demonstrates this. Look in the BoardView class. [link](https://www.google.no/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=0ahUKEwiWwtu9qNHJAhWLthQKHb-iAR4QFgggMAA&url=https%3A%2F%2Fgithub.com%2Fcherifya%2FGeekGameBoard&usg=AFQjCNEJOeAdXbgvB2gu8JUvMLnCeGrQSw&bvm=bv.109395566,d.d24) 

**Apple CALayer class reference:** [link](https://developer.apple.com/library/ios/documentation/GraphicsImaging/Reference/CALayer_class/#//apple_ref/doc/uid/TP40004500-CH1-SW65) 

## **Animation in quartz**

- [ ] investigate this, it may have the solution to the sibbling clipping problem. Do some tutorial examples etc to get a better understanding of it. Make some post describing your solution, and contribute back to stackoverflow (2-3 days)

- [ ] also finish your current open research tabs on calayer

 Core Animation has rich support for controlling the timing of animations through the CAMediaTiming protocol,
 
 **Links:**  
 [Apples core anim programing guide](https://developer.apple.com/library/mac/documentation/Cocoa/Conceptual/CoreAnimation_guide/Introduction/Introduction.html) 

**Books:**  

Core Animation: Simplified Animation Techniques for Mac and iPhone Development

## **Contemplating a name change**
Contemplating changing the name from Element to StyleKit, stylekit resonates better with what it is. People get it, even if they domt, they may be tempted to check it out on the notion of what their subconciouse think it is. It also feels better to add a lib to your project that is named the same as what it is. Element feels like its own thing, not something you add. And people are reluctant to adding things to their preciouse projects. StyleKit also workes well not only with apple products bit with andoid etc. Even if the suffix "kit" is usualy an established apple naming convention. Do chekck if something of significant is named StyleKit aswell. And spell check this paragraph!!

## **Overlapping Views in OSX**
Research indicates that to solve the overlapping sibling View problem in OSX one needs to look into:   

1. CALayers (overriding the drawInContext seems to be the equivalent to drawRect) (drawLayer:inContext: could also be tested) (also look into CAShapeLayer) [link](http://stackoverflow.com/questions/466297/is-there-a-proper-way-to-handle-overlapping-nsview-siblings/34096780#34096780) 
2. Setting "WantsLayer = true" and overriding wantsUpdateLayer:Bool = false (the problem here is that the view gets clipped) more research needed

**NOTE:** The ordering of views works out great when you initiate an app, but as soon as you start updating individual views with new graphics, the sibling views will not overlap in the order it was initiated, but rather pop to the front if it has been updated. (this can probably be mitigated by overriding the mouseEnter method and not passing on the event)

**NOTE:**
If you setup the root NSView with "self.wantsLayer = true" the subsequent children siblings will not overlap on redraw, how ever now the  override var wantsDefaultClipping:Bool{return false}, which takes care of not clipping the view, doesnt work anymore. 
- [ ] Research wantsDefaultClipping and wantsLayer or wantsDefaultClipping and using CALayer

**NOTE:**
A problem has surfaced while working with overlapping siblings, the mouseOver event fires in areas that are covered by another element above it. This is undesired behavior.

**Discussion 1:**
So either keep using NSView and figure out the clipping problem, or figure out how to use CALayer with zero clipping. 

**Discussion 2:**
Maybe clipping isn't that important after all, think this through. If the children are clipped by their own frame, this poses a problem if you want to add a dropshadow to them. As dropshadows usually are outside the bounds of a child view frame. (It is important, think shadows,outside-line, animation)

**Discussion 3:**
It seems if you use CALayer you can set the "layer!.masksToBounds = false" and if you set the frame to an arbitrary size say 100px x 100px. this will cause the layer to be drawn with out clipping to the frame. Note that the root NSView will have to be set at a frame size that has space enough for its children. The problem left is to then sort out how to deal with mouse over,out,down, up its hit target etc. 

**Solution:**
The overlapping mouseover problem can be solved by not passing on the mouseover event (think next NSResponder)

**SIDE-NOTE:**
Note that if you want to draw shadowed **text**  that is both stroked and filled, you may need to use transparency layers to achieve the effect you most likely will want. See “Drawing with Transparency Layers (Pan- ther)” (page 522) for a discussion of transparency layers and shadows.

**NOTE:**
The CALayer has a method named addObserver, which may enable observing of the layer, similar to NSView

## **TabBar**
Introducing the TabBar made with Element:

<img width="240" alt="img" src="https://dl.dropboxusercontent.com/u/2559476/3wfe32fewfw.gif">


The pure swift code:
```swift
StyleManager.addStyle(css)
let btn1 = SelectTextButton("first",64,24,false,nil,"first")
btn1.setPosition(CGPoint(10,20))
self.addSubview(btn1)

let btn2 = SelectTextButton("second",64,24,true,nil,"second")
btn2.setPosition(CGPoint(74,20))
self.addSubview(btn2)

let btn3 = SelectTextButton("third",64,24,false,nil,"third")
btn3.setPosition(CGPoint(138,20))
self.addSubview(btn3)

addSubview(SelectGroup([btn1,btn2,btn3],btn2));/*We add the SelectGroup to the view, even though it isnt visible its needed for picking up Events etc*/
```

**The css:**

```css
/*TextButton*/
#tabBarSection SelectTextButton{
	float:left;
	width:64px;
	height:20px;
	fill:<ButtonBase>;
	line:grey7;
	line-offset-type:outside;
	line-alpha:1;
	line-thickness:1px;
	drop-shadow:none;
	margin-bottom:20px;
}
#tabBarSection SelectTextButton Text{
	float:left;
	clear:none;
	width:100%;
	height:20px;
	margin-top:0px;
	autoSize:left;
	font:<DefaultFont>;
	size:12px;
	align:center;
	color:black;
	wordWrap,embedFonts:true;
	selectable,mouseEnabled:false;
}
#tabBarSection SelectTextButton#first{
	corner-radius:4px 0px 4px 0px;
	clear:left;
}
#tabBarSection SelectTextButton#second{
	corner-radius:0px;
	line-offset-type-right,line-offset-type-left:inside;
}
#tabBarSection SelectTextButton#third{
	corner-radius:0px 4px 0px 4px;
}
#tabBarSection SelectTextButton:selected{
	fill:<ButtonBase:selected>;
	drop-shadow:<InsetShadow>;
}
#tabBarSection SelectTextButton:selected Text{
	color:white;
}
```


## **Equality between protocols**
Drop this in playground and your on your way:
```swift
protocol IPositional:class{}
class A:IPositional{}
class B:IPositional{}
let a:IPositional = A()
let b:IPositional = B()
let c:IPositional = a
a === b //false
a === c //true
```

## **NSBezierPath vs CGPath**

Seems simpler than its CGPath brethren, however I currently have the impression that CGPath has more support in quartz. For instance the case of gradient line uses heavly CGPath and at the current time of writing its unsure if Gradient Stroke can even be done with NSBezier. Keep it in mind though. One benefit of usingNSBezierCurve would be that it avoids adding the path to context multiple times when stroking and filling individually. Although quartx may do this anyway behind the scene. 

Example of the NSBezierPath simplicity:
```swift
//// Color Declarations
let color = NSColor(calibratedRed: 0, green: 1, blue: 0.478, alpha: 1)

//// Shadow Declarations
let shadow = NSShadow()
shadow.shadowColor = NSColor.blackColor()
shadow.shadowOffset = NSMakeSize(3.1, -3.1)
shadow.shadowBlurRadius = 5

//// Rectangle Drawing
let rectanglePath = NSBezierPath(rect: NSMakeRect(81, 35, 51, 54))
NSGraphicsContext.saveGraphicsState()
shadow.set()
color.setFill()
rectanglePath.fill()
NSGraphicsContext.restoreGraphicsState()

NSColor.redColor().setStroke()
rectanglePath.lineWidth = 6
rectanglePath.stroke()

```


## **Extracting RGBA values from NSColor:**

```swift
let nsColor:NSColor = NSColor.redColor()
let ciColor:CIColor = CIColor(color: nsColor)!
print(ciColor.red)//1.0
print(ciColor.green)//0.0
print(ciColor.blue)//0.0
print(ciColor.alpha)//1.0 /*or use nsColor.alphaComponent*/
```
**Extension for nsColor:**  
NSColor.redColor().rgba.r//Outputs 1.0

```swift
var rgba:(r:CGFloat,g:CGFloat,b:CGFloat,a:CGFloat){     
   let ciColor:CIColor = CIColor(color: self)!     
   return (ciColor.red,ciColor.green,ciColor.blue,ciColor.alpha)
}
```

## **Inset/Inner Drop-shadow in quartz**
**This css:**
```css
Element{
   fill:red;
   drop-shadow:drop-shadow(0px 0 #000000 0.4 14 14 1 2 true);
}
```
**Combined with this tiny bit of pure swift code:**
```swift
StyleManager.addStyle(css)
self.addSubview(Element(200,200,20,20))
```
**Produces this result:**  
<img width="333" alt="img" src="https://dl.dropboxusercontent.com/u/2559476/Screen Shot 2015-12-09 at 06.46.10.png">


**This is an isolated quartz test:**  
<img width="243" alt="img" src="https://dl.dropboxusercontent.com/u/2559476/Screen Shot 2015-12-06 at 07.51.59.png">


- [x] Complete your "wide-net-research" into "inner/inset shadow" in quartz
- [x] take a look at your quartz research paper again, you have some shadow stuff there
- [x] investigate if you can make the shadow stuff a .filter of your graphic or graphics class, so that adding shadow becomes trivial.
  - [ ] Or simply .filters, where you could as many filter instances you wanted. Blend, DropShadow, Glow,blur,reflection etc. 
  - [x] For now just add .dropShadow to the Graphics class. 
- [x] make sure the inner shadow works with a gradient drawing as well, not just solid colors
- [ ] Investigate the idea that using stroke instead of the current blend scheme, one can achieve the same result.
  - [ ] The idea being that you can just create the shadow on a stroked path with the color set to clear on the stroke, then clip the shadow to the path
  - [ ] This is important because you may want to add blend modes to the graphics as a whole. And then this will interfere with that defines
  - [ ] Make a simple test where you stroke a path and add a shadow to it, take it from there and do the clipping and adding of a filled shape etc later, then make a process out of it similar to the one you have now
- [x] make support for many shapes (trenasperancy layer i presume)
- [x] Do a test where you both stroke and fill a shape and then add an inset dropshadow ot that result
  - [x] The stroke needs to be applied after the inset dropshadow was applied, or else the dropshadow will over-shadow the stroke, so to speak. the implication of this is that one can not use the strokeFill call, but needs to sandwich the dropshadow in between a call to fill and then again a call to stroke. This is consistent with how quartz probably does this anyway so no optimization is lost. 
- [x] Write a action diagram of how inset-shadow vs shadow vs no shadow should sandwich the fill and stroke
- [x] Re-examine the code from the old element project and 
**Action diagram of the various shadow modes:**

**No shadow** (we could do .FillStroke here but for consistency, and simplicity of the code structure we dont)  
1. addPathToContext  
2. fill  
3. addPathToContext  
4. stroke  

**Inset-shadow** (only the fill should receive the inset shadow)  
1. addPathToContext  
2. fill  
3. addPathToContext  
4. initClipping  
5. SetShadow  
6. SetBlendMode (makes the shadow look like an inset shadow)  
7. endClipping  
8. addPathToContext  
9. stroke (the stroke should be over the fill and the inset shadow applied to the fill)  

**Drop-shadow** (only the fill should cast the drop-shadow, the stroke should hover above the fill and not cast a shadow)  
1. addPathToContext  
2. SetShadow  
3. Fill  
4. endGraphicState (ends the dropshadow casting)  
5. addPathToContext  
6. stroke  

**NOTE:**   
The common denominator of the different shadow-modes above is the addPathToContext and its subsequent call to fill and stroke. To support shadow, what you do is that you seperate the stroke related cases from the main switch method in draw() and the fill related cases. Add an if clause that calles the Utiliterian shadow methods that will handle the applying of the shadow. Then you refactor down to the simplest and most intutive worflow. Simple and elegant. 



Example of shape with color fill and color stroke with inset shadow applied to the shape as a whole:  
<img width="240" alt="img" src="https://dl.dropboxusercontent.com/u/2559476/Screen Shot 2015-12-07 at 18.04.32.png">

Example of many shapes using the same inset shadow scheme:  
<img width="262" alt="img" src="https://dl.dropboxusercontent.com/u/2559476/Screen Shot 2015-12-07 at 15.36.53.png">

Lets first define what the drop-shadow css code should look like:   

```css
InsetShadow{
	drop-shadow:drop-shadow(0px 0 #000000 0.4 4 4 1 2 true);/*Used for TabBar*/
}
```
In swift this is then translated to:  
```swift
var distance:CGFloat = 0/*the distance a shadow casts itself*/
var angle:CGFloat = 0/*angle in degrees (-360 to 360) is used instead of as I think its more intuitive than figuring out inverse y values etc*/
var color:UInt = 0x000000/*the color of the shadow*/
var alpha:CGFloat = 0.4/*the opacity of the shadow*/
var blurX:CGFloat = 4/*the max value of blurX and BlurY will be used as a single blur value*/
var blurY:CGFloat = 4/*Same as blurY*/
var strength:CGFloat = 1/*This could be implemented in the future by adding many drop shadows on top of eachother*/
var quality:CGFloat = 2/*this could be implemented in the future and would work by 2x size resized to 1x etc*/
var inner:Bool = true/*if this is true the inner shadow scheme is employed to the cgcontext*/
```

- Inset shadow in quartz tutorial, (from PaintCode): [here](http://blog.helftone.com/demystifying-inner-shadows-in-quartz/)   
- This is a long discussion into inner shadows in quartz, the approach is a little different: [here](http://stackoverflow.com/questions/4431292/inner-shadow-effect-on-uiview-layer) 
- 2 shadows in one path: [here](http://stackoverflow.com/questions/8170678/ios-core-graphics-draw-only-shadows-of-a-cgpath)
- the problem with gradient and shadow, discussion here: [here](http://stackoverflow.com/questions/2577622/how-to-draw-a-drop-shadow-and-gradient-with-quartz2d) And [here](http://stackoverflow.com/questions/3160220/draw-a-rounded-uiview-with-gradient-and-drop-shadow) 

Non-inset-shadow: (DropShadow, also called outer shadow)  
<img width="120" alt="img" src="https://dl.dropboxusercontent.com/u/2559476/Screen Shot 2015-12-08 at 05.35.28.png">


**Example exported from PaintCode:**
```swift
//// General Declarations
let context = NSGraphicsContext.currentContext()!.CGContext

//// Shadow Declarations
let shadow = NSShadow()
shadow.shadowColor = NSColor.blackColor()
shadow.shadowOffset = NSMakeSize(0.1, 0.1)
shadow.shadowBlurRadius = 10

//// Rectangle Drawing
let rectanglePath = NSBezierPath(rect: NSMakeRect(91, 38, 55, 56))
NSColor.grayColor().setFill()
rectanglePath.fill()

////// Rectangle Inner Shadow
NSGraphicsContext.saveGraphicsState()
NSRectClip(rectanglePath.bounds)
CGContextSetShadowWithColor(context, CGSizeZero, 0, nil)

CGContextSetAlpha(context, shadow.shadowColor!.alphaComponent)
CGContextBeginTransparencyLayer(context, nil)
let rectangleOpaqueShadow = NSShadow()
rectangleOpaqueShadow.shadowColor = shadow.shadowColor!.colorWithAlphaComponent(1)
rectangleOpaqueShadow.shadowOffset = shadow.shadowOffset
rectangleOpaqueShadow.shadowBlurRadius = shadow.shadowBlurRadius
rectangleOpaqueShadow.set()

CGContextSetBlendMode(context, kCGBlendModeSourceOut)
CGContextBeginTransparencyLayer(context, nil)

rectangleOpaqueShadow.shadowColor!.setFill()
rectanglePath.fill()

CGContextEndTransparencyLayer(context)
CGContextEndTransparencyLayer(context)
NSGraphicsContext.restoreGraphicsState()

```

**An example that adds outer shadow to the entire layer** (with customshadow path)
```swift
UIColor *color = [UIColor grayColor];
CGColorRef gray = color.CGColor;
self.layer.shadowColor = gray;
self.layer.shadowOffset = CGSizeMake(0, 0);
self.layer.shadowRadius = 2;
self.layer.shadowOpacity = 1;
self.layer.borderColor = red;
self.layer.shadowPath = [UIBezierPath bezierPathWithRect:self.bounds].CGPath;
self.layer.masksToBounds = NO;
```

**NOTE:**
Improving performance when using shadow: You can improve performance by using rasterization (which creates a cached bitmap of a CALayer). layer.shouldRasterize = YES; layer.rasterizationScale = [UIScreen mainScreen].scale;

## **Casting Array<Any> to Array<String>**

```swift
let arrayOfAny:Array<Any> = [1,"2",3.0,CGFloat(4)]
let stringArray:Array<String> = arrayOfAny.map {String($0)}
print(stringArray)//"1", "2", "3.0","4.0"
```

**Conclusion:**  
Sometimes its useful to convert from one array type to another. But be aware that the .map method itterates over the entire array and returns a new copy. The best approach is in most cases not to convert the array type but to either do instance checking before packing the array or instance checking after unpacking the array

## **Style specificity:**
The specificity engine supports 4 kinds of selector types:   
1. Element type selector: "Button"  
2. ID selector: "#id"  
3. class selectors: ".class-id"  
4. State selector: ":state"  

```swift
func styleTesting(){
   var css = ""
   css += "Element#first{fill:red;corner-radius-top-left:40px;}"
   css += "Element#second{fill:blue;corner-radius-bottom-left:40px;}"
   css += "Element#third{fill:yellow;corner-radius-top-right:40px;}"
   css += "Element#fourth{fill:green;corner-radius-bottom-right:40px;}"
   StyleManager.addStyle(css)
   self.addSubview(Element(150,150,nil,"first"))
   self.addSubview(Element(150,150,0,150,nil,"second"))
   self.addSubview(Element(150,150,150,0,nil,"third"))
   self.addSubview(Element(150,150,150,150,nil,"fourth"))
}
```
<img width="412" alt="img" src="https://dl.dropboxusercontent.com/u/2559476/Screen Shot 2015-12-03 at 19.15.15.png">

## **Printable Class**
(Some define this a Describable class)  
This is a great way to add context to "data container classes" as it is then easy to debug all the variables in the instance by Swift.print(instance) //prints whatver you assign in the description return clause  

```swift
class A:CustomStringConvertible{
    var someNumber:Int
    var description: String { get{return String(someNumber)} }
    init(_ someNumber:Int){
        self.someNumber = someNumber
    }
}
print([A(2),A(6),A(-4)])//Output: 2,6,-4
```

**NOTE:** You may also add this description variable to an extension for a cleaner code structure. Just remember to extend the CustomStringConvertible from the extension.

## **Equatable Protocol**
```swift
protocol IA:Equatable{
    var someVariable:String{get set}
}
class A:IA{
    var someVariable:String
    init(_ someVariable:String){
        self.someVariable = someVariable
    }
}
func == <T : IA>(lhs: T, rhs: T) -> Bool {
    return lhs.someVariable == rhs.someVariable
}

let a1 = A("test")
let a2 = A("test")

a1 == a2//true
```


## **Equatable class:**
```swift
class A:Equatable{
    var someVariable:String
    init(_ someVariable:String){
        self.someVariable = someVariable
    }
}
func == (lhs: A, rhs: A) -> Bool {
    return lhs.someVariable == rhs.someVariable
}

let a1 = A("test")
let a2 = A("test")

a1 == a2//true
```
## **SelectButton with SelectGroup**
SelectGroup with NSNotification that targets only the instance and its listener. Add an observer to the selectGroup instance for a simplified many to one observing. Perfect for Lists, TabBars or other UI multiples.
```css
SelectButton{fill:red;}
SelectButton:over{fill:yellow;}
SelectButton:down{fill:green;}
SelectButton:selected{fill:blue;}
```
<img width="320" alt="img" src="https://dl.dropboxusercontent.com/u/2559476/39349f3hf9344.gif">

## **Implicit setter and NSObject**

When you subclass NSObject you cant use explicit and implicit setters at the same time because the compiler is reserving the setSomeValue method name.

```swift
protocol IPositional{
    var name:String{get set}
    func setName(name:String)
    func getName()->String
}
class A:NSObject,IPositional{
    var name:String = ""
    func setName(name:String){
        print(name)
        self.name = name
    }
    func getName()->String{
        return name
    }
}
let a:Any = A()
```
As soon as you remove the NSObject from being the superclass you can use the implicit setter again.  
**Solution:** Rename your explicit getter and setter variable: 

```swift
var nameValue:String = ""
func setName(name:String){
   nameValue = name
}
```

## **TextButton with margin**
The text in the TextButton now supports margin (Its also possible to use percentage and EMS for dynamic vertical centering that follows the size of the font and the element height)  
```css
TextButton Text{margin-top:4px;}/*This will align the text to the vertical center*/
```
<img width="240" alt="img" src="https://dl.dropboxusercontent.com/u/2559476/button_vid02844.gif">

## **Protocols and variable naming**
The solution to the problem bellow is to name your variables differently than your implicit setter:
```swift
protocol IPositional{
   var position:CGPoint
   setPosition(position:CGPoint)
   getPosition():CGPoint
}
class A{
   var position:CGPoint{get{return frame.origin}set{frame.origin = newValue}}
   func setPosition(position:CGPoint){
      //this wont compile, because swift occupies the setPosition method call if your variable is in the for of: {get{} set{}}, it will work if your variable is a regular variable
   }
}
```

Solution: rename your variable to var pos:CGPoint and the problem goes away.

## **Extensions and Protocols problems:**

```swift
//a variable that is a base varaible
protocol IDecoratable{}
class A:IDecoratable{}
//var a:IDecoratable = A()
//a variable that extends the base variable and has a protocol
protocol IPositional{
    var position:CGPoint{get set}
    func setPosition(position:CGPoint)
}
extension IPositional{
    mutating func setPos(pos:CGPoint){
        position = pos
    }
}
class B:IDecoratable,IPositional{
    var position:CGPoint = CGPoint(x: 0, y: 0)
    func setPosition(position:CGPoint){
        print(position)
    }
}
let a:Any = B()
//try to cast the first variable to the second as its protol 
//then try to use the setMethod() of the protocol which is confroming to the second variable
(a as! IPositional).setPosition(CGPoint(x: 2, y: 2))//this compiles
(a as! IPositional).setPos(CGPoint(x: 4, y: 4))//this doesnt compile because it uses an extension to do its work


```

## **A great alternative to subclassing**

This is a great way to add functionality to existing classes and new classes by having a common extension to a common protocol.  
Adding a protocol to NSButton: 
```swift
protocol IButton{
    //func someMethod()
}
extension NSButton:IButton{
    public override func drawRect(dirtyRect: NSRect) {
        someMethod()
    }
}
extension IButton{
    func someMethod() {
        Swift.print("works")
    }
}
let btn = NSButton(frame: NSRect(x: 10, y: 10, width: 100, height: 100))//output: works
/*Ways to call the new method:*/
btn.someMethod()//output: works
(btn as IButton).someMethod()//output: works
func test(button:IButton){
    button.someMethod()
}
test(btn)//output: works
```

## **Protocol support for inout**

When you cast a class to a protocol you end up with an immutable reference, which cant be used in inout function parameters. So you can:   
1. Use Method overloading (which can duplicate your code and make it congenitally harder to read, even if you refactor)  
2. Not use inout (this is what you should do)  
3. Or you can do this: (which is code smell deluxe and not recomended)  

```swift
protocol IPositional{
    func setPosition(position:CGPoint)
}
extension IPositional{
    var positional:IPositional {get{return self as IPositional}set{}}
}
class A:IPositional{
    var position:CGPoint = CGPoint()
    func setPosition(position:CGPoint){
        self.position = position
    }
}
func test(inout positional:IPositional){
    positional.setPosition(CGPointMake(10,10))
}
var a = A()
test(&a.positional)
a.position//(10.0, 10.0)
```
**Conclusion:**   
The benefit of doing it this way: Is that you can now have one "inout method" for all classes that implements IPositional 
But I recommend going with option 2. (Not using inout) 

**NOTE:**  
If you go with option 2 and you still need to change a variable in an instance, what you need to do is not use extension methods, if you use regular implicit setter methods you avoid needing to use inout: Quick example:

```swift
protocol IPositional{
    func setPosition(position:CGPoint)
}
class A:IPositional{
    var position:CGPoint = CGPoint()
    func setPosition(position:CGPoint){
        self.position = position
    }
}
func test(positional:IPositional){
    positional.setPosition(CGPointMake(10,10))
}
var a:Any = A()/*we define a as Any to test the theory*/
test(a as! IPositional)/*the argument now becomes a reference to the orgiginal instance, but it also becomes immutable unfortunatly*/
a.position//(10.0, 10.0)/*not to worry, the implicit settermethod isnt defined by swift as mutable, even though it is. I guess indirectly, so the values are mutated on the orginal instance and all is well*/
```

**NOTE:** 
If you get this warning:  
cannot pass immutable value of type 'IPositional' as inout argument

Then consider skipping Extension methods and stick to the implicit explicit getter and setter scheme described above. The reason you cant use extension method is because then you have to make the extension mutable etc. (This may be mitigated with the protocol :class suffix, research needed)

**NOTE:**  
I could be missing some key concept about protocol here, maybe there is some suffix that makes an protocol mutable after casting, but i havnt been able to find anything related to this on stackoverflow etc. (1-2 hours of research)

**NOTE:**    
Why is this concept so important? Because method overloading generates duplicate code, i like to reduce complexity and amount of code. Therefor i prefere Polymorphism, Yes one could do this with pure struct -> Extension -> extension subclassing. But Classes has benefits over the struct extension scheme, like: (cant recall atm, fill in this when you recall)

## **Drawing graphics**
When you call needsDisplay = true, every NSView that has been added gets called from The first added to the last. The implications of this is that you shouldn't put heavy calculations within the drawRect closures. But rather setup cached variables that the graphics reads from. Also from apples docs: "Although Cocoa windows can manage a relatively large number of views (around one hundred) without suffering noticeable performance problems"

## **Handling events**
More about that here: [Link](https://github.com/eonist/Element/wiki/Events#delegation-vs-nsnotificationcenter-vs-custom-event-system)

## **Selectors in swift**
```swift
class Button {
    var title:String = "The big button"
    var selector: ((sender: AnyObject?, type:String) -> ())?/*this holds any method assigned to it that has its type signature*/
    func click(){
        selector!(sender: self,type: "click")/*call the selector*/
    }
    func hover(){
        selector!(sender: self,type: "hover")/*call the selector*/
    }
}
class View {
    var button = Button()
    init(){
        button.selector = handleSelector/*assign a method that will receive a call from the selector*/
    }
    func handleSelector(sender: AnyObject?,type:String) {
        switch type{
            case "click": Swift.print("View.handleSelector() sender: " + String(sender!.dynamicType) + ", title: " + String((sender as! Button).title) + ", type: " + type)
            case "hover": Swift.print("View.handleSelector() sender: " + String(sender!.dynamicType) + ", title: " + String((sender as! Button).title) + ", type: " + type)
            default:break;
        }
    }
}
let view:View = View()
view.button.click()/*Simulating button click*/
view.button.hover()/*Simulating button hover*/
//Output: View.handleSelector() sender: Button, title: The big button, type: click
//Output: View.handleSelector() sender: Button, title: The big button, type: hover

```

## **TextButton**
Testing some states with some different styles:  

**CSS:**
```css
TextButton{
   fill:red;
}TextButton:over{
   fill:yellow;
}TextButton:down{
   fill:green;
}Text{
   font:Lucida Grande;
   selectable:false;
   size:22px;
   color:blue;
   align:center;
   backgroundColor:orange;
   background:false;
}Text:down{
   color:white;
}
```
**Swift:**
```swift
StyleManager.addStyle(css)
let textButton = TextButton("Hello world",200,80)
self.addSubview(textButton)
```
<img width="320" alt="img" src="https://dl.dropboxusercontent.com/u/2559476/23oifje2424.gif">

## **Hand Cursor on hover**
Drop this code into any subclass of NSView, to enable the hand cursor:
```swift
override func resetCursorRects() {
   let cursor:NSCursor = NSCursor.pointingHandCursor()
   addCursorRect(frame, cursor: cursor)
   cursor.setOnMouseEntered(true)
}
```
<img width="320" alt="img" src="https://dl.dropboxusercontent.com/u/2559476/Screen Shot 2015-11-21 at 19.48.08.png">

## **Button mouse states** 
Current state support: up,over,down
<img width="320" alt="img" src="https://dl.dropboxusercontent.com/u/2559476/23d928ed94.gif">

## **Text Element**
Supports basic css for now. color, size,font, background, align etc
<img width="320" alt="img" src="https://dl.dropboxusercontent.com/u/2559476/Screen Shot 2015-11-21 at 07.51.08.png">

## **Element now has GradientLine**
The line-offset classes aren't working correctly yet. A unit test will sort it out.    

<img width="320" alt="img" src="https://dl.dropboxusercontent.com/u/2559476/Screen Shot 2015-11-19 at 09.10.25.png">

## **Gradient with rotation**
GradientGraphic now supports gradient rotation, albeit its not matrix transformation. It works by finding the distance from the center of the paths bounding-box to one of its corners. It works for now, matrix transformation support in the gradient is already coded but is on hold until its needed.

<img width="339" alt="img" src="https://dl.dropboxusercontent.com/u/2559476/Screen Shot 2015-11-17 at 12.20.06.png">

## **GradientGraphic**
This css code:
```CSS
"Element{fill:linear-gradient(top,red,blue);}"
```
Produces this graphic: (mind the incorrect rotation)
<img width="320" alt="img" src="https://dl.dropboxusercontent.com/u/2559476/Screen Shot 2015-11-16 at 14.46.01.png">

## **Pure swift implementation of comparing types**
```swift
protocol Decoratable{}
class A:Decoratable{}
class B:Decoratable{}
let object:AnyObject = A()
object.dynamicType is A.Type//true
object.dynamicType is B.Type//false
object.dynamicType is Decoratable.Type//true
```
**NOTE:** Notice that it also works with protocols the object may or may not extend
**CAUTION:** If an object is an optional it wont work unless you "unwrap" it with the "!" char


## **Pure swift implementation of dynamic class types**
NOTE: It does require the classes to extend the same protocol.
```swift
protocol ILayout{ init(_ a:String)}   
class A:ILayout{required init(_ a:String)}  
class B:ILayout{required init(_ a:String)}   
var instance:ILayout   
var classType:ILayout.Type

classType = A.self   
instance = classType.init("abc")

classType = B.self   
instance = classType.init("abc")
```

## **Performant Graphics Decorator**
The class structure: 
 
**Protocols:**  
- IBaseGraphic
- IGraphicDecoratable

**Decoratorators support classes:**  
- AbstractGraphicDecoratable:IGraphicDecoratable
- GraphicDecoratable:IGraphicDecoratable

**Decoratorators:**  
- BaseGraphic:AbstractGraphicDecoratable
- RoundRectGraphic:GraphicDecoratable
- RectGraphic:GraphicDecoratable
- CircleGraphic:GraphicDecoratable
- GradientGraphic:GraphicDecoratable

<img width="320" alt="img" src="https://dl.dropboxusercontent.com/u/2559476/Screen Shot 2015-11-15 at 06.25.44.png">

## **Decorator-pattern with NSView:**
Here is a possible solution:  
 
 - you use the decorator pattern
 - you build up your graphics directly to the context.
 - you dont draw inside the DrawRect call
 - you have a container class that hold the decorator structure. 
 - the container creates the decorator-structure inside its drawRect call (So that the CGContext is connected to this) and can be refreshed from here. 
 - you refresh the graphics by calling needDisplay on this Container
 - the decorator-pattern-structure base class does not need to be a view
 - you use transperancy-layer to clear graphic data you dont want to use. 
 - you start and end the transperancy-layer at the beginning and end of the decorator-structure
 - Each Decorator class has a clear method that calls CGContextClearRect() if you want to disregard previous drawn graphics in  
 
 - [x] Do a dummy test in a fresh ViewClass in XCode. Dont use previous code. 
 - [x] Test resizing the window this will refresh the procedure. 
   - [x] Try to also change a variable in the Decorator structure, like Color, use randomColor to see the effect
   
 If all this fails, then an idea is to use Protocol and Extension and just do Polymorphism that way. it will be alot of interfaces to cover all combinations, but you may figure something out.
 
 <img width="307" alt="img" src="https://dl.dropboxusercontent.com/u/2559476/Screen Shot 2015-11-14 at 18.33.17.png">

## **Using drawRect with CGContext**
If you choose to work with context in the drawRect call, make sure you draw and fill in the call. Or else the CGContext gets confused which NSView it belongs to. If you draw and fill outside of the drawRect call the drawing actually happens on the parent NSView. This makes using the "decorator-design-pattern" impossible with NSView. Since you need to be inside the drawRect call if you want clear the view on every redraw.

## **An important distinction between drawRect() and needsDisplay:Bool**
Both are connected to drawing things in the CGContext of an NSView.  

**needsDisplay:Bool:** When you set/call needsDisplay to true, it is not a direct call but rather a request for osx to clear the CGContext and then call drawRect() 

**drawRect()** If you call drawRect() directly and you have your drawing code inside this method. then the drawing will be added on top of whatever is in CGContext at the moment. 

**NOTE:** why is apple making this process so complicated? I assume its because apple wants the actual drawing to happen when and how they want it to. 

**NOTE:** Also setting needsDisplay more than once doesnt result in many calls to drawRect(). Draw rect is only called once. unless you call this variable from a user interaction at which point drawRect() is called. (Verify this threory)


## **Trying to avoid optional variables**
some variables cant be created in the init call, the must be created later in the procedure chain.  
Delaying the creation can be done with Lazy Initialization:
 
```swift
lazy var graphics: Graphics = Graphics()//closures also works: {return Graphics()}() 
```
**NOTE:** this can also work with methods and classes with static class methods and closures

## **Avoid clipping NSView**
Add this code to a subClass of NSView:

```
override var wantsDefaultClipping:Bool{return false}//avoids clipping the view
```

You don't have to change the parent. as long as the parent has a big enough clipping area. But its convenient to also add this variable to the parent.

## **An alternative "clear-procedure" by extending NSView**
The problem with with using the TransparencyLayers to clear CGContext is that you need to know when to end the transparencyLayers. What if you wanted to move the graphic interactivly? once you end a TransparencyLayer it cant be cleared. So lets pursue another idea: The idea is to make a class named Shape which would extend FlippedView which extends NDView. The Shape class has a clear method that calls self.setNeedsDisplay(), which should call the drawRect method. You should try to figure out a way to only call drawRect once on init. Google it.

**Note:** Element also extends NSView but you shouldn't refresh this to clear, because you want to be able to manipulate the graphics inside an Element instance without calling drawRect in Element. Element resolves its graphic every time it is refreshed through drawRect so this wouldn't work. Think how the slider works etc. 


<img width="338" alt="img" src="https://dl.dropboxusercontent.com/u/2559476/Screen Shot 2015-11-14 at 06.09.05.png">

## **A "clear-procedure" for CGContext**
1. Draw a red triangle
2. CGContextBeginTransparencyLayer(context,nil)
3. Draw a  blue circle
4. CGContextClearRect(context,bounds)//will now only clear graphics made after the CGContextBeginTransparencyLayer call was made
5. Draw a yellow square 
6. CGContextEndTransparencyLayer(context)

**Result:** You will now have a red triangle and a yellow square in the view (the blue circle was removed)  

**NOTE:** by using CGContextBeginTransparencyLayer and CGContextEndTransparencyLayer you avoid making a transparent hole that would extend through every graphic in the application context, which would be the case if you used CGContextClearRect without the TransparencyLayer procedure described above.

**NOTE:** Most likely all graphics drawn in the CGContext across all views are drawn together, not separate. This means that most likely there is no cost of extending NSView. So this may be a viable option if the clear procedure doesn't pan out. 

<img width="87" alt="img" src="https://dl.dropboxusercontent.com/u/2559476/Screen Shot 2015-11-13 at 13.31.06.png">

## **Clearing Context**
When you want to clear context you can do this by:  
**1.** CGContextClearRect(context,NSRect(0,0,100,100)) this option will make a black hole in your context that sees through everything. So it has limited use.  
**2.** Redraw the NSView by calling setDisplay(), or some other method to call drawRect()  
**3.** Clipping?  
**4.** Go looking through books about this subject  
**5.** what about calling graphView.setNeedsDisplay() from The Graphic?  
**6.** you may try to use CGContextBeginTransparencyLayer / CGContextBeginTransparencyLayerWithRect and CGContextEndTransparencyLayer  

- [ ] Do more research around CGContext (google,stackoverflow)
- [ ] Verify that all NSViews use the same Context
  - [ ] either by finding the id 
  - [ ] or try clipping in two different elements (use playground)
- [x] Try the transparency Layers for grouping graphics and applying blend,shadow etc to them, this may work with the blend clearing technique you figured out but didnt work 100% (use playground)

```
/* 
   Begin a transparency layer in `context'. All subsequent drawing
   operations until a corresponding `CGContextEndTransparencyLayer' are
   composited into a fully transparent backdrop (which is treated as a
   separate destination buffer from the context). After the transparency
   layer is ended, the result is composited into the context using the
   global alpha and shadow state of the context. This operation respects the
   clipping region of the context. After a call to this function, all of the
   parameters in the graphics state remain unchanged with the exception of
   the following:
     - The global alpha is set to 1.
     - The shadow is turned off.
     - The blend mode is set to `kCGBlendModeNormal'.
   Ending the transparency layer restores these parameters to the values
   they had before `CGContextBeginTransparencyLayer' was called.
   Transparency layers may be nested. 
   */

```

<img width="331" alt="img" src="https://dl.dropboxusercontent.com/u/2559476/Screen Shot 2015-11-13 at 08.08.57.png">

## **Dynamic class types in Swift**
Here is a pure swift implementation of dynamic class types. It does require the classes to extend the same protocol.
```
protocol ILayout{ init(_ a:String)}
class A:ILayout{required init(_ a:String)}
class B:ILayout{required init(_ a:String)}
var instance:ILayout
var classType:ILayout.Type

classType = A.self
instance = classType.init("abc")

classType = B.self
instance = classType.init("abc")
```


## **Corner-radius (Fillet)**
There are a couple of ways to add corner-radius to a rectangle:
```CSS3
corner-radius:10;
corner-radius:10 20 10 20;/*tl,tr,bl,br*/
corner-radius-top-left:10;
corner-radius-top-right:20;
corner-radius-bottom-left:10;
corner-radius-bottom-right:20;
```
## **Supporting 7 Hex color types**

There are 7 hex color formats: ""#FF0000","0xFF0000", "FF0000", "F00", "red", 0x00FF00 , 16711935
```
NSColorParser.nsColor("#FF0000",1)//red nsColor
NSColorParser.nsColor("FF0",1)//red nsColor
NSColorParser.nsColor("0xFF0000",1)//red nsColor
NSColorParser.nsColor("#FF0000",1)//red nsColor
NSColorParser.nsColor("FF0000",1)//red nsColor
NSColorParser.nsColor(0xFF0000,1)//red nsColor
NSColorParser.nsColor(16711935,1)//red nsColor
```
<img width="283" alt="img" src="https://dl.dropboxusercontent.com/u/2559476/Screen Shot 2015-11-10 at 10.38.27.png">

[The Code is here](https://github.com/eonist/swift-utils/blob/2882002682c4d2a3dc7cb3045c45f66ed59d566d/geom/color/NSColorParser.swift) 

## **Creating Style Selectors**  
A Selector is a data container that contains element, classIds, ids and states. These values are derived from a Style name
```swift
"Text#sectionText:down{fill:blue}"
//Element:Text
//id:sectionText
//state:down
```

## **Sibling styles**
CSS code like this:  
```swift
"Section[Button,CheckButton]{fill:red;}"
//Becomes 2 styles: "Section Button" and "Section CheckButton"
```


You can even do this:
```swift
"Section[RadioButton,CheckButton]Icon{fill:red;}"
//Becomes 2 styles: "Section RadioButton Icon" and "Section CheckButton Icon"
```


You can also do this:
```swift
"[RadioButton,CheckButton]Icon{fill:red;}"
//Becomes 2 styles: "RadioButton Icon" and "CheckButton Icon"
```


## **Swift doesnt do Named capturing groups in RegExp**
But if you combine a swift enum with RegExp matches and add ($n ) to your capture groups you can simulate named capturing groups. 
```
Example will come soon
```
[from apple docs](https://developer.apple.com/library/ios/documentation/Foundation/Reference/NSRegularExpression_Class/)    

The text of capture group n will be substituted for $n. n must be >= 0 and not greater than the number of capture groups. A $ not followed by a digit has no special meaning, and will appear in the substitution text as itself, a $.

- [ ] try to get numbered capturing groups working. (You may need them for back referencing etc) 

## **Parsing CSS elements**
When a CSS string has resolved all its links and is free of comments parsing it into Style objects becomes less difficult. The basic setup is as follows (uses a couple of RegExp matches with capturing groups to extract the values):  
```swift
for style in CSS{
   for styleElement in style{
      for property in styleElement{
         let propertyName
         let propertyValue
      }
   }
}
```
## **Removing comments from CSS**
This is actually really easy, just use the RegExp replace method in swift with this pattern:
```swift
let pattern:String = "\\/\\*.*?\\*\\/"
```
then this: 
```swift
"P{color:#00FF00;}"/*this is a comment*/
```
becomes this:
```swift
"P{color:#00FF00;}"
```

## **Resolving CSS links**
Elements has CSS property links: Basically you replace property values with links. 
```swift
var str = "Button{fill:<ButtonBase>;} ButtonBase{fill:green;}"//And the fill of button would become green. 
```
  
Swift doesn't do RegExp.exec so there is no way to implement a direct string replacement routine that adapts as the string gets changed. 

**One way** to do it is to use swifts RegExp matches routine and then for loop backward over the matches. This way the changing length of the string wont matter because you are traversing backwards over it.  

**A second way** would be to offset the NSRanges given NSTextCheckingResult in the matches as you traverse over the string in the forward direction. 


## **A better drawing routine for Quartz**
In order to support GradientLine it was necessary to go all the way down to the core , namely Quartz which is part of CoreGraphics. So currently implementing a routine to support GradientLine Directly. 

**Clickable Button with gradient and 2 states**  (Video):  
<a href="https://vimeo.com/144772908"><img width="345" alt="Vimeo video" src="https://dl.dropboxusercontent.com/u/2559476/giphy23e23e.gif"></a> 

**Cap and Joint style support:**  
<img width="240" alt="img" src="https://dl.dropboxusercontent.com/u/2559476/bevel234234.png">
<img width="240" alt="img" src="https://dl.dropboxusercontent.com/u/2559476/round12493024.png"> 
 
**Radial gradient with Radial gradient line:**  
<img width="140" alt="img" src="https://dl.dropboxusercontent.com/u/2559476/Screen Shot 2015-11-05 at 08.50.10.png">  

**Radial gradient:**   
<img width="140" alt="img" src="https://dl.dropboxusercontent.com/u/2559476/Screen%20Shot%202015-11-05%20at%2008.07.28.png">

**Multiple gradient stops** (with a custom automated stop creator):  
<img width="120" alt="img" src="https://dl.dropboxusercontent.com/u/2559476/Screen%20Shot%202015-11-05%20at%2006.58.46.png">

**Many shapes** implemented in the same context:  
<img width="180" alt="img" src="https://dl.dropboxusercontent.com/u/2559476/Screen%20Shot%202015-11-04%20at%2018.19.32.png">

**GradientLine** and **GradientFill**:  
<img width="120" alt="img" src="https://dl.dropboxusercontent.com/u/2559476/Screen%20Shot%202015-11-04%20at%2017.46.13.png">

GradientStroke:  
<img width="180" alt="img" src="https://dl.dropboxusercontent.com/u/2559476/Screen%20Shot%202015-11-04%20at%2017.31.46.png">

GradientFill and ColorStroke:  
<img width="130" alt="img" src="https://dl.dropboxusercontent.com/u/2559476/Screen%20Shot%202015-11-04%20at%2016.27.03.png">

## **Drawing a gradient line in OSX/IOS isnt easy**  
There are a couple of ways to do it:

1. CGContextReplacePathWithStrokedPath(context) (This seems to be the correct answere) // which creates a sort of outline og the stroke that you fill  
[here](http://stackoverflow.com/questions/1303855/how-to-draw-a-gradient-line-fading-in-out-with-core-graphics-iphone) , [here](http://stackoverflow.com/questions/20632365/draw-gradient-along-a-curved-uibezierpath) and the best:  [here](http://stackoverflow.com/questions/22042717/gradient-for-the-curved-line-drawn-with-quartz-2d) 

2.  CAGradientLayer to get the gradient effect, and use the CAShapeLayer as a mask. (backdraw: uses layer)  
[here](http://stackoverflow.com/questions/20630653/apply-gradient-color-to-arc-created-with-uibezierpath) 

3. Use blend mode and set the line -stroke as source-in  (reports of slow performance)  
[here](http://stackoverflow.com/questions/2366571/applying-a-texture-to-stroke-a-cgcontextstrokepath) 

4. CGContextClip(context)  can also be used (masking i guess)  
its mentioned [here](http://stackoverflow.com/questions/1303855/how-to-draw-a-gradient-line-fading-in-out-with-core-graphics-iphone) 

5. A bit of a stretch but might work: Graham Cox's excellent GCDrawKit has a -strokedPath  
CGContextReplacePathWithStrokedPath() method to retrieve a path that is the outline of the stroked path. Graham Cox's excellent GCDrawKit has a -strokedPath category method on NSBezierPath that will do this for you without needing to drop down to Core Graphics.


**So what im thinking** is that I start with the Quartz books and try to make shapes etc, then make examples of masking, different lines, then make utility methods for all of this to have it all in a convenient place. You need to dig down to core graphics anyway at some point so just do it now already. Start small and make examples

**Note:** the CGContextReplacePathWithStrokedPath method it ~~also uses a gradient that clips the path~~. Here is the basic setup:

```
 const CGContextRef context = UIGraphicsGetCurrentContext();

    // Define your stroked path. You can set up anything you like
    // here.
    CGContextAddRect(context, yourRectToStrokeWithAGradient);

    // Set up any stroking parameters like line width (or dashing).
    CGContextSetLineWidth(context, 1);

    // Use the magic call to create a fillable path.
    CGContextReplacePathWithStrokedPath(context);

    // Turn the fillable path in to a clipping region.
    CGContextClip(context);

    // Draw the gradient (it will clip to the path).
    CGContextDrawLinearGradient(
      context, 
      yourGradient, 
      gradientTop, gradientBottom, 
      0);
```

**Here is another setup for CGContextReplacePathWithStrokedPath: (that doesnt use the CGContextClip):**  


```obj
CGPoint point1 = CGPointMake(50, 70);
CGPoint point2 = CGPointMake(70, 75);

bool drawACurve;
drawACurve = true;

float tangent;
if ((int)(point2.y - point1.y) == 0) {
    tangent = 0.0f;
    drawACurve = false;
}
else {
    tangent = (point2.x - point1.x) / (point2.y - point1.y);
}

UIBezierPath *path1 = [UIBezierPath bezierPath];
[path1 setLineWidth:1.0];

if (drawACurve)
{
    // Draw a curve
    float factor;
    CGPoint controlPoint1;
    CGPoint controlPoint2;

    factor = MAX_FACTOR;

    if (fabs(tangent) >= 1.0 && fabs(tangent) < TANGENT_BOUND_FOR_LINE)
        factor = MIN_FACTOR;

    if (tangent > 0) {
        controlPoint1 = CGPointMake(point2.x - point2.x * factor, point1.y - point1.y * factor);
        controlPoint2 = CGPointMake(point1.x + point1.x * factor, point2.y + point2.y * factor);
    }
    else {
        // For tangent less than zero
        controlPoint1 = CGPointMake(point2.x - point2.x * factor, point1.y + point1.y * factor);
        controlPoint2 = CGPointMake(point1.x + point1.x * factor, point2.y - point2.y * factor);
    }

    [path1 moveToPoint:point1];
    [path1 addCurveToPoint:point2 controlPoint1:controlPoint1 controlPoint2:controlPoint2];
}
else
{
    // Draw a line
    [path1 moveToPoint:point1];
    [path1 addLineToPoint:point2];
}

CGColorSpaceRef colorSpace = CGColorSpaceCreateDeviceRGB(); // You could choose another color space.
CGFloat locations[2] = {0.f, 1.f}; // Locations for a simple linear gradient with a start color and end color at either end of the drawing points.
CGFloat colorComponents[8] = {0.f, 0.f, 1.f, 1.f, // Start blue
                                0.f, 1.f, 0.f, 1.f}; // Finish green
CGGradientRef gradient = CGGradientCreateWithColorComponents(colorSpace, colorComponents, locations, 2); // Create the gradient. Can also be created with CGGradientCreateWithColors().
CGColorSpaceRelease(colorSpace);

CGPathRef outerPath = CGPathCreateCopyByStrokingPath(path1.CGPath, NULL, path1.lineWidth, path1.lineCapStyle, path1.lineJoinStyle, path1.miterLimit); // This function creates a path that outlines another, using various stroke options. Pass in the stroke options from path1.
// From the docs: The new path is created so that filling the new path draws the same pixels as stroking the original path.

CGContextRef context = UIGraphicsGetCurrentContext(); // Get the current graphics context.
CGContextAddPath(context, outerPath); // Add the new path.
CGContextClip(context); // Clip the context to the path.

CGRect boundingBox = CGPathGetBoundingBox(outerPath); // I'm just doing this to get the startPoint and endPoint for the gradient drawing.
CGPathRelease(outerPath);
CGPoint startPoint = boundingBox.origin;
CGPoint endPoint = CGPointMake(boundingBox.origin.x, CGRectGetHeight(boundingBox)); // Different from startPoint in y value, as requested.

CGContextDrawLinearGradient(context, gradient, startPoint, endPoint, 0); // Draw the gradient.
CGGradientRelease(gradient);
```