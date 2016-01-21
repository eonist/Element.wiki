[progress has moved here](http://www.stylekit.org/)

## SVG support

<img width="300" alt="img" src="https://www.dropbox.com/s/b5h6e77u8de93zh/Screen%20Shot%202016-01-01%20at%2018.51.56.png?raw=1">

Use these IOS9 colors when debugging: 
<img width="420" alt="img" src="https://dl.dropboxusercontent.com/u/2559476/92402Colors.jpg">

```
light blue #5AC8FA
medium blue #007AFF
yellow #FFCC00
orange #FF9500
green #4CD964
red #FF3B30
magenta #FF2D55
gray #8E8E93
light gray #EFEFF4
medium gray #CECED2
black #000000
```

- [x] SVGPolygon with color fill support
- [ ] SVGPolygon with color line support
- [ ] SVGShaow support like this: http://www.svgbasics.com/filters3.html
- [ ] make the old osx close minimize and maximize icons work, then find and make the new ones
- [ ] start using ios9 colors for tests, grab them in the drobbox folder.

## **No conditional back-referencing in swift RegExp**

When you want to assert if a digit is a digit i used to use a simple conditional back referencing pattern. As this is not possible in swift i did the next best thing:

```swift
let testCases:Array<String> = ["2.3","2","44","22.11","-2.3","-2","-44","-22.11","20.",".10",".3","1.",".","-20.","-.10","-.3","-1.","-."]
        
let g1:String = "(?=\\s|^)"/*must be preceeded by a space char or the begining*/
let g2:String = "\\-*\\d+?"/*optional minus sign followed by one or more digits*/
let g3:String = "(?=\\.\\d|\\s|,|$)"/*Must be followed by a dot with a digit or space, comma or end*/
let g4:String = "((?<=\\d)\\.(?=\\d))*"/*zero or one dot char that must be preceeded with a digit and subseeded wutha digit*/
let g5:String = "((?<=\\d\\.)\\d+?)*"/*zero or more digits that must be preceeded with a digit and a char*/
let g6:String = "(?=$)"/*followed by an end or */

let pattern:String = g1 + g2 + g3 + g4 + g5 + g6
for testCase in testCases{
    Swift.print(testCase.test(pattern))
}
```

With conditional backreferencing you could have written this as simple as: 

```swift
let pattern:String = "\\-?\\d*?(\\.?)(?(\\1)\\d+?)"//where the ?(\\1) asks if a dot was found or not
```

- [ ] Check the RegExp books, there may be a ref to objc RegEx about this subject in one of them. 
- [ ] read the reg ex specs on apple.com again, maybe you missed a reg ex class init flag or alike to support conditionals

## **UI Graphic framework for OSX**

<img width="650" alt="img" src="https://dl.dropboxusercontent.com/u/2559476/Screen Shot 2015-12-26 at 10.30.58.png">

The swift code for the above example:  

```swift
/*Gradients*/
let gradient = Gradient(Gradients.red(),[],GradientType.Linear,π/2)
let lineGradient = Gradient(Gradients.teal(0.5),[],GradientType.Linear,π/2)
/*Styles*/
let fill:GradientFillStyle = GradientFillStyle(gradient);
let lineStyle = LineStyle(20,NSColorParser.nsColor(Colors.green()).alpha(0.5),CGLineCap.Round)
let line = GradientLineStyle(lineGradient,lineStyle)
/*Rect*/
let rect = RectGraphic(40,40,200,200,fill,line)
addSubview(rect.graphic)
rect.draw()
/*Ellipse*/
let ellipse = EllipseGraphic(300,40,200,200,fill.mix(Gradients.teal()),line.mix(Gradients.blue(0.5)))
addSubview(ellipse.graphic)
ellipse.draw()
/*RoundRect*/
let roundRect = RoundRectGraphic(40,300,200,200,Fillet(50),fill.mix(Gradients.orange()),line.mix(Gradients.yellow(0.5)))
addSubview(roundRect.graphic)
roundRect.draw()
/*Line*/
let lineGraphic = LineGraphic(CGPoint(300,300),CGPoint(500,500),line.mix(Gradients.deepPurple()))
addSubview(lineGraphic.graphic)
lineGraphic.draw()
```

The graphics framework is open source and can be found on github [here](https://github.com/eonist/swift-utils)   

**Features:**
- Supports Rect,RoundRect,Ellipse,Line
- Built on Quartz and Core Graphics. 
- Supports animation (Core animation layers)
- Supports Linear and Radial Gradient Stroke (This isn't supported in Paint code for instance)
- Supports Linear and Radial Gradient Fill
- Supports outside inside and centered strokes (Uniform center align coming soon)
- Easy to extend through subclassing or decoration. (Extensions should be used for custom initializers)
- Supports custom paths
- 2-layer system for stroke and fill (can be updated individually)
- inner-shadow
- outer-shadow
- Built with a decorator design pattern (Think Matryoshka doll) 
- Performant drawing directly to the graphics card for cached reuse while animating etc
- Draws directly to the CALayer CGContext 

**Features coming soon:**
- Path Decorator (closed paths)
- SVG Asset Decorator (closed paths)
- Blend-modes
- Axial gradient (think spread out fan)
- Multiple point gradients (maybe if its applicable)

**NOTE:**  
The system uses an NSView as the container for the CALayer that contains 2 CALayers (Fill and Stroke) The system is Layer-hosted so that the subchildren isnt clipped by the parent frame etc. Its done this way to fully support NSText etc. Its possible to not use NSView by creating a new Graphic class that extends CALayer instead. The benefit would be performance the drawback would be that you would need to add the layer to a Root NSView. This could be a good solution where performance is key, like where there is a lot of animation, or many items. 

**NOTE:**  
The actual drawing is done in a Custom Shape layer that has a Graphics class instance. This Graphics instance does all the drawing to CGContext. 

**Tasks:**  
- [ ] What if you made a graphic framework that has a param called uniform. Which toggles how the graphic is aligned. Uniform means that outlines go outside the 0,0 coordinate system. and if uniform is false then its drawn from the 0,0 coordinate system
- [x] Find that medium article on axial gradients
- [ ] Find the research on multiple point gradients. There is that Russian guy that did this somewhere in an online help doc.  
- [ ] make the GraphicLayer class that can be used when using NSLayer isn't performant enough.
- [ ] make a nice test Platform for graphics, use dashed grid, and top and left rulers with numeric height and with. This is useful for showcasing the power of StyleKit graphics engine and for future tests. Also gives great contextual value. 
- [ ] Try making the PathGraphic with many paths closed and open. We need this for the grid and rulers
- [ ] research file loading in swift both external and internal
- [ ] research gestures, add a zooming test like you did before. 
- [ ] add many SVG shapes (think Karim Rashid)

**NOTE:**  
An idea is to separate out the Graphics part of StyleKit to another repo named: GraphicsKit. And also seperate out SVGKit or SVGLib, depending on the avialability

## **Copyable instances in swift** 

**NOTE:** The great thing about this approach to copying Class instances is that it doesn't rely on NSObject or objc code, and most importantly it doesn't clutter up the "Data-Style-Class". Instead it extends the protocol that extends the "Data-Style-Class". This way you can compartmentalize better by having the copy code in another place than the data it self. The inheritance between classes is also taken care of as long as you model the protocols after the classes. Here is an example of this approach:

```swift
protocol IA{var text:String {get set}}
class A:IA{
    var text:String
    init(_ text:String){
        self.text = text
    }
}
extension IA{
    func copy() -> IA {
        return A(text)
    }
}
protocol IB:IA{var number:Int {get set}}
class B:A,IB{
    var number:Int
    init(_ text:String, _ number:Int){
        self.number = number
        super.init(text)
    }
}
extension IB{
    func copy() -> IB {
        return B(text,number)
    }
}
let original = B("hello",42)
var uniqueCopy = original.copy()
uniqueCopy.number = 15
Swift.print("uniqueCopy.number: " + "\(uniqueCopy.number)")//15
Swift.print("original.number: " + "\(original.number)")//42
```

## **Dynamic instance creation:**

**NOTE:** it does require that each class extends the same protocol and that they have similar init method

```swift
class A:IA{required init(){}}
protocol IA{init()}
func test(classType:IA.Type){
    let instance:IA = classType.init()
    Swift.print("instance: " + "\(instance)")
}
test(A().dynamicType)//instance: A
test(A.self)//instance: A
```


## **Contemplating a name change**

**The hazy look and feel** is a pointer to the use of translucency that OSX and IOS offer within modern UI (TranclucentSkin TM). The void like design is also a symbol that the StyleKit it self is just an empty framework. Its What you express with it that counts. The stylekit is just the enabler. The simplicty of the logo represents how simple it is to use it.   

<img width="380" alt="img" src="https://dl.dropboxusercontent.com/u/2559476/stylekit_idea_01.png">


**Quick design idea for inspiration:**   
1. The helvetica neue thin works well.   
2. the shape works well.  
3. The feel of the color works well  
4. but its not there yet. Needs substance, something you will remember, something related  
5. Take cue from Monocle magazine etc. Something Lab esque. Maybe stacked layers?   

**NOTE:** Contemplating changing the name from Element to StyleKit, stylekit resonates better with what it is. People get it, even if they dont, they may be tempted to check it out on the notion of what their subconscious think it is. It also feels better to add a lib to your project that is named the same as what it is. Element feels like its own thing, not something you add. And people are reluctant to adding things to their precious projects. StyleKit also works well not only with apple products bit with android etc. Even if the suffix "kit" is usually an established apple naming convention. Do check if something of significant is named StyleKit as well. And spell check this paragraph!!  

**NOTE:** The current ElementExplorer.app could be renamed to StyleLab, and could even be its own project on github, ot could even just be called lab, implicitly put

**NOTE:** Future help documentation idea: StyleManual, simply Manual

- StyleKit is more identifiable on google. And people google what they have in their periferal view. Element will drop way down on google. 



## It's possible to implement a delegation without resorting to a strong ref. 

**NOTE:** The basic concept is that you forward the delegate call to a selector call

1. Create a selector instance in the NSView you want to get the delegation from  
2. implement the drawLayer(layer,ctx) in the NSView you want to get the delegation from call the selector variable with the layer and ctx vars  
3. set the view.selector to a handleSelector method where you then retrieve the layer and ctx (this can be anywhere in your code, weak or strongly referenced)

To see an example of how you implement the selector construction:(Permalink) https://github.com/eonist/Element/wiki/Progress#selectors-in-swift  
TO re-delegate a delegate to avoid extending NSObject idea. with insp from the twitter article you made about button delegation etc  
    
1. what you do is that you setup Graphic to be the delegatee of the fillShape and the lineShape. so whenever they get a setNeedsDisplay call then this is always the delegate method beeing caled  
2. then in the drawLayer(context,layer) method in graphic, you set the ctx and layer to the selector variable, then whatver is in the selector gets the call,   
3. this way you can have the decorator class get the delegate call with out the messy extending of NSObject etc.  
- [x] TODO:Test your selector theory first in a local variable as this is the main benefit of this approach, if it could fix this part. (This works)
- [x] Try to implement the idea

**NOTE:** why are we doing this? because creating a variable outside methods whenever you want to use the Graphic class is non-sensical  
**NOTE:** And you also get the benefit that the receiver of the delegation doesn't need to extend NSView or NSObject  

## **CALayer and implicit animation**
The animation was left in intentionally for this test. Animation wont be apart of Element yet.   
<img width="240" alt="img" src="https://dl.dropboxusercontent.com/u/2559476/2f289u9384f34.gif">

## **Stop implicit animation on a layer in swift:**
```swift
override func actionForLayer(layer: CALayer, forKey event: String) -> CAAction? {
    return NSNull()
}
```
Remember to set the delegate of your CALayer instance to an instance of a class that at least extends NSObject. In this example we extend NSView.

## **The css box model**

Finally made it past the layer-backed vs layer-hosted issues. And Element is working as intended. Here is a RoundRect. The inner rect is 200px and the border is 20px, total size is then 240px. Even though the Element is set to 200px. as intended. Through out the project there will be information about why this approach is preferable over other box model types. Amongst other its easier to embed children inside the Element. and have them behave like they would on a website. Although the box-model type may change if the project needs it. But this has worked great in the past. 

<img width="554" alt="img" src="https://dl.dropboxusercontent.com/u/2559476/Screen Shot 2015-12-21 at 06.56.03.png">

## **CALayer and Context**
It seems you can only get the context of a calayer only within the drawInContext method or the displayLayer method. The downside of this is that you have to either use the CALAyer delegate, which can only handle one delegate, or can it? why not handle 2 CALAyers with one delegate? And then toggle between the initialize calls with an  if(layer == lineShape) else if(layer == fillShape) **This works so we will go with this for now**    

**The second way** to solve this is to utilize only 1 CALayer. and do the clipping of the stroke purely in Quartz.  

**The third way** to solve this is to create a Graphics class that stores all the drawing calls in an array, then pops the calls from the array when its ready to draw. This way of doing things could simplify The graphic and graphics class and its supporting code, but its also another level of complexity. 
- [ ] Research storing method calls and running them when desired. 

**The fourth option** would be to implement a clip variable in the Graphics class, if set the following quartz drawing would be clipped until end of drawing. Could also be a mask. (this option would be more in-tune with the original concept)
- [ ] research implementing mask in the current Graphics class. 


## **CALayerDelegate**
Since there is little information about this class on the internet I thought id write a small notice.  
1. set the layer.delegate = self  
2. override drawLayer(_ layer: CALayer, inContext ctx: CGContext) or displayLayer(layer: CALayer)) the later enables you to get the context in the same manner you would get the context within a drawRect call, the former allows you to easier get to the context, if you use the later the former wont be called.  
3. add all your drawing code inside the NSView drawLayer method.  

**NOTE:** You don't have to extend CALAyerDelegate, as it is just a formal interface. There are a couple of more methods you can use here: [link](https://developer.apple.com/library/mac/documentation/QuartzCore/Reference/CALayerDelegate_protocol/index.html#//apple_ref/occ/instm/NSObject/layoutSublayersOfLayer:) 

**NOTE:** The layoutSublayersOfLayer(_ layer: CALayer) method may come in handy if you have sublayers attached to the layer. 

**NOTE:**  
If you want to use a class that doesnt extend NSView as the delegation instance, Then you must extend NSObject because the CALayerDelegate is only able to call the methods if the respondToSelector method is implemented, which it is via NSObject. 
- [x] Find away around this. NSObject isnt a good solution (there seem to be non)

## **The odd case of luck**
I was just testing the Graphic.swift class to implement the "new" css box model when all of a sudden the "old" css box model started to work in a layer-backed view. What was different from before was that the Graphic class did the quartz drawing inside the drawInContext and not in the drawRect as i was testing in Playground. Then later it turned out that if you use layer-hosted NSView with NSView children and only use the layer-hosting for the drawing of the graphics in each NSView, then there will be no Clipping. So to sum it up. Use NSView's with layer-hosting to have a unclipped hierarchy of NSViews. If you choose to use NSDraw rect in any of the sub-children you need to set the frame for this NSView only. 

IN this example: NSText and an NSView with regular drawRect is added to the lower-level square. then its offset outside the lowerlevel square to demonstrate the non-cliping approach. 

<img width="320" alt="img" src="https://dl.dropboxusercontent.com/u/2559476/Screen Shot 2015-12-19 at 10.36.56.png">

In this example you have a layer-hosted skin. With a NSView child that also has a layer-hosted skin: The great thing about this is that now we can have outer shadow, focus rings you name it in the skins. And not have to worry about clipping. Children are not clipped to their parents etc. Not even by the window view?  But what happens if you add NSText as a child? or a  NSview with drawrect? does it start to clip again? and if so does it matter? Since Text doesn't need to reside outside its frame unlike outer shadow etc.  

<img width="320" alt="img" src="https://dl.dropboxusercontent.com/u/2559476/Screen Shot 2015-12-19 at 09.47.55.png">

NOTE: a small cavity is that all drawing must be within its own frame. But at least its not clipped by its parent like it was with the layer-backed approach. The frame of a drawing can be calculated based on the needed space on the fly so not a big deal. 

- [x] DO a test with NSSKin with drawrect in your current setup
- [x] If the above task works then try NSText
- [x] Try to add a layer backed NSView to an layer backed NSView, and see if the later clips. If it doesn't then there is no reason to implement a hierarchy of CALayer at all. This is amazing and shows why you should cast a wide research net when in trouble. 
- [ ] test if the winview doesn't need to clip the frame-size as well
- [ ] Make sure that you don't have the same problem with overlapping siblings that you had before.
- [x] Complete the box model 
- [ ] Start testing with Element code (the fill shape and line shape shouldn't do any style setting of their own)
- [x] Test if you can add outer shadow to the Graphic instance.
- [x] Look into CAShapeLayer (Doesnt support gradient)

## **The layer-backed approach**
What if Skin extended CALayer, and each decoratable also was a CALayer. As skin has no benefit of being an NSView, except for the TextSkin. So no go. Keep skin as an NSView that is layer-backed with many decoratables with 2 shape composited. FillShape and LineShape

**NOTE:**   
Theoretically Skin could be a CGContext drawer not extending anything. (as it was setup in the begining), although CALayers have the added benefit that they are cached to the graphics card individually. And if you update one layer, then the other layers doesn't need to updating etc.

**NOTE:**  
Use the layout method in layer-backed view to setup the text, and then you call needsLayoutUpdate when you call the setText() method, this way you don't update the graphics behind etc. 

**NOTE:**  
an upside by going with the layer backed approach is that it will be way easier to port Element to IOS as well, since you then can utilize the TextField class in IOS. and not have to worry about implementing ca-texx-tlayer for ios. (unless ios has a great calayertextfield)

**NOTE:**  
With layer-backed views you will have to add margin in order for outer shadows to show. its a drawback that layerhosted views doesn't have. 

**NOTE**   
Unlike the original Element concept, the css-box-model is a little different in that everything needs to fit inside the width and the height you set to an Element. This has its negatives and its positives. A positive is that the floating algorithm becomes much easier to implement. as you can rely on the with and the height by it self, 

**NOTE**  
You have to call needsDisplay to update the graphic and then needsLayout to update the TextFiled

**NOTE**
padding and margin needs to be applied to the frame of the skin. skin can be a calayer but then textskin needs to be an nsview and you will need to create two base skin classes.

- [x] Watch the entire layer-backed view video again (so that you pick up any thing you have missed)
- [ ] Review all the notes on layer-backed views
- [ ] also study the core animation book
- [ ] study the drawkit code, does he use calayers?
- [x] test how padding and margin works with the old element
- [ ] Start implementing the new box model



## **"Good news everyone"**
Turns out that in the original concept of Element, the borders aren't drawn outside the frame of the Element. Its drawn inside, and then the fill is offset in order to support this. (the concept of outside border vs inside border still applies, inside means the side that is inside is also hidden) If you think about it, it actually makes more sense. since you want a button to be exactly 100x20. not 100x20 + or - border width + or - margins etc. If you want a button that is 100x20 w/ a 2px border you simply make the size: 96x16. this way everything fits snuggly inside a 100x20 block. And also if a border was drawn outside of the actual frame then you couldn't set a button at x:0 it would then be hidden outside of the window. 

This is great news because it will allow for the framework to use an NSView hierarchy that is layer backed. Opposed to a layer-hosted approach. (Layer-hosted wouldn't let children add NSViews) 

The only drawback I can think of is that you have to make sure that "Container views" needs to allocate enough width and height for its children to be drawn in. You cant simply add a container and have it automatically not clip. 

Why is using layer-backed views so important? Because you need NSLayer, and handling interactivity on each individual view seems like a better approach. Also utilizing the rich NSTextField class simplify things a lot. 

**NOTE:**
A way to avoid having the Skin class editing the size of the element class (major design flaw) is to always draw the border of an Element inside the frame of the Element. The only difference would be that you would have to add the thickness of the border to your button width if you really needed the fill to be the exactly say 100px. then the size would be 104px if the border thickness is 2px. (This isn't exactly "the css box model way" of doing things) **It would keep the project moving** and implementing "the pure Core Animation approach" wouldn't be that much work later if it is needed. One could argue that the way the css box model works its easier to embed an image and have the image have a border around it self, or similarly with an SVG asset. However you could still do this by using the skin layers. then either set a padding or an individual offset on this skin layer. 

**NOTE:**
When using RoundRect fillet and combined with a stroke, the line that makes up the stroke needs to be adjusted to fit snuggly with the round rect. 

**NOTE**
When you have time, try to combine the 3 links mentioned in this post and make an effort to support Core Animation. It could be really great. Keep in mind that you will have to solve the interactivity problem and setup the outer shadow to be applied to the layer instead of drawn using Quartz. These problems seem solvable though. The custom "selectable & editable" CATextLayer seems more difficult. And is out of scope for now.

- [x] Take a look around and see if this can be a potential problem before you settle on this solution.  
- [x] Take a look at the old notes about the box model

**Note:**  
Remove the notion of center line-offset. as it is not used in the old Element concept  

**NOTE:**
You cant add a dropshadow on a layer-backed view and have it be visible outside of its frame. However this could be implemented either via the framework (offseting the frame etc) or manually by adding some margin or padding to achieve the same result. The later would be preferred since it makes the framework easier to grasp. And the cost of manually being aware that you need to add some padding for the dropshadow to be visible, isn't that big of a deal. (same with the focus ring) Moving on!

- [ ] **Start implementing the new border paradigm (that is closer to the original concept), test it with a basic element then make a button etc**
- [x] Figure out how you archived dropshadow before. You need to be able to draw a dropshadow on layer-backed views without resorting to padding and margin etc. If this doesn't work, then we are back to the pure Core Animation approach again. 
- [x] Make a project search in atom first to see if anything uses it. doubtfully
- [x] Research if you can draw a shadow on a layer. (this could work great as a focus ring) (you cant)
- [x] You could test if you can add a layer-backed view to a View that doesn't clip its frame. If this works it could enable you to have more freedom. (This didn't work, as soon as you add a layer-backed view, the entire hierarchy starts to adhere to clipping fo the frame)
- [x] Also do more research into bound vs frame as this seems to be unclear at present time of writing. 

**Note:** TWUI has a class that enables CaTextLayer to be edited and selected: [link](https://github.com/twitter/twui/blob/49d3062006e0fb4d6e904dbcebfb4ffdfb629f21/lib/UIKit/TUITextEditor.m) 

**NOTE:**  
Also apple has some information on how one could implement text selection and editing etc: (this may come in handy if you choose to implement your own textView that has selection and editing capabilities) [link](https://developer.apple.com/library/ios/documentation/StringsTextFonts/Conceptual/TextAndWebiPhoneOS/LowerLevelText-HandlingTechnologies/LowerLevelText-HandlingTechnologies.html) 

TWUI uses CALayer for everything, the drawback with this approach is that you also get a lot of overhead. You have to manually implement as it seems a complex custom CATextLayer subclass, in order to be able to edit any text etc. 
This could revive the CALayer approach on a later date though. If it is needed for animation etc. or there is a roadblock in the layer backed approach.

**Resources:**
A discussion on Core Text customization in IOS: [here](https://www.cocoanetics.com/2011/01/befriending-core-text/)   

**Conclusion:** 
So going forward we will go with the Layer-backed scheme. However this may be changed in the future, if Core Animation is needed for animation purposes (this requires an effort to make an editable CATextLayer, think TWUI) But it probably will be alot faster aswell something like the list view may actually require this. So go with plan A but revert to plan B if plan A fails.

## **Cross-roads**
**"NSView & CALayer combo"**  
**Pro:**  
- Support for NSTextView  
- No need for a root view that extends an interactivity-manager,NSView children manage their own up,down,over,out,moved.  
- Cognitively easier to grasp the framework  

**Con:**  
- You have to manually manage offsetting the frame of your "Visual" children (which sometimes you cant with moving objs etc)  , **what if a subchild has a stroke that extends beyond the frame of the NSView parent etc.** (trouble)  
- The only way to support borders would be to have all borders draw inside the frame. NO support for center. and outside would actually hide borders. 
- It will be trickier to implement animation  
- Tricker to implement drag and drop inside a window (drag and drop between windows is as easy/hard)
  

**"Root NSView w/ CALayer"**   
**Pro:**  
- You don't have to manually manage setting the frame of your "Visual" children (which sometimes you cant with moving objs etc)  
- It will be easier to implement animation  
- Could be faster  
- Easier to port to IOS (IOS uses CALayer)  

**Con:**  
- You will have to manage the interactivity from the root NSView. (passing down,up,over,moved etc down to the up-most visual child)  
- You will have to manage the hit-area of the "visual" children by using the built in isPointWithin(rect/path/circle/ellipse/etc)  
- Root NSView will need to extend a form of Interactivity manager.  
- It will be harder to implement the full features NSTextView (this will need to be manually implemented in the root view etc etc)  
- you have to use layer.addSubLayer(Element()) or implement an add(Element()) that would do the same. Its both slightly cognitively harder to grasp  

**Todo:**  
- [x] Make sure you got layer hosted vs layer backed right. That both doesn't work w / o clipping
- [x] test the CATextField with a few of the most important Text API calls
- [ ] try pinch to zoom, and other gestures (must work on a CALayer aswell)
- [ ] play around with the catextlayer and see what you can do. If this works its major anyway. (Apple docs has a ref to a way to geometricaly measure core text etc)
- [x] **CATextLayer cant be selected, CALayer has no Interactivity, So look for ways to add functionality to CATextLayer** (TWUI has an example)
- [ ] create a test case for the "Root NSView w/ CALayer" scheme
  - [ ] Test the button interactivity cases. 
    - [ ] over,out,down,up,upinside,upoutside,moved
    - [ ] take a look at how slider is implemented in the old Element project
    - [ ] make an example where you add an event-listener to the window interactivity manager. 
      - [ ] Can you get to the window from a CALayer?
    - [ ] Make sure you can disable a CALayer so that the CALayer under it actually gets the mouse action (this is required to get drag and drop working)

NOTE:
It seems if you set wantsLayerUpdate to false, you can have a NSView and a CALayer in the same root NSView, this isnt revolutionary, but it may allow for NSText to be implemented in the future . no within the CALAyer hierarchy but in the root NSView at least.

**SIDE-NOTE:**    
There is a third option: Going back to using drawRect with the sibling overlapping problem. But then experimenting with different ways one could seperate the calculation of the graphics and the actual drawing, the drawing would have no calculation and the calculation would only happen if the graphic needed an update. THen you could setup a way for the siblings to notify its parent that would then drawRect both siblings in the order they were first drawn. 

## **NSView and CALayer combo**
NSView's for interactivity and CALayers for displaying graphics. CALAyers doesn't have interactivity (this can be injected through a root NSView, but this seems hacky) So the best approach seems to combine both. This also solve the sibling overlapping problem, but poses a problem with clipping the frame. This can be mitigated by separating the stroking and filling. This will now be done in the BaseGraphic class. 

**Why are we doing it this way?** Why not use layer.fill and layer.line? Because Layer doesnt support Gradient as is, and CAGradientLayer doesnt support Radial gradient. And Quartz doesn't support gradient lines at all. This needs to be faked. This is why we use the "NSView & CALayer combo"

Examples will come. 

## **Overlapping tracking-areas:**

**Solution** (for the mouseOver / mouseOut problem)  
All you have to do is hitTest from view you are in. if this is true: 

```swift
window.view.hitTest(window.mousePos) === self/*Sudo code*/
``` 

<img width="240" alt="img" src="https://dl.dropboxusercontent.com/u/2559476/kldfjif329842899f932.gif">

What this code does is that it returns the view under the mouse position. Now all you have to do is setup a few if and else clauses to verify that your mouse is of or on the view. It works after initial testing. Example coming soon. Now this only works for NSView. CALayer still needs the root NSView to do its mouse handling. So we will use NSView scheme in the continuation of the project. 

[Gist](https://gist.github.com/eonist/537ae53b86d5fc332fd3)

## **CALayer interaction**

**A possible solution:**
All windows have views, all views have layers. So place a generic NSView in all windows. The window we use could have this NSView placed inside it on init so we would just extend this window, call it "InteractiveWindow" The NSView named InteractiveView has a NSTrackingArea that handles all the mouse events for all subViews and sublayers. The root NSView would call IInteractive methods: mouseDown,mouseUp,mouseEnter,mouseExited,mouseMove. Why do we do it this way? Because this is the only way to support mouseEnter/mouseExit that respects other views that may cover it. If a view is partly covered, we only want the top-most view to receive the interaction. This is also the only way to support CALayers with interaction. 

- [ ] DO a little more research/digging into covered up views and interactions. 
- [ ] Test mouseDown on your current TempNSView demo
- [x] What if we hittest from the window with the cur mouse pos. From the subview. refToWin.view.hittest(mousePos,nil), then assert if self == to the returned view? (this was it!!!)

A hit "sort-of" solution for CALayer: [link](http://stackoverflow.com/questions/1861961/pragmatic-way-of-handling-mouse-in-core-animation-layers) 

**HitTesting:**
Because the NSView has an unknown number of layers in its hierarchy, we cannot assume which layer is being clicked just by its location. Fortunately, CALayer has a -hitTest: method designed to solve
this issue. When CGPoint is passed to the root CALayer, it returns the deepest CALayer that the point falls within. This enables you to quickly determine which CALayer has been clicked so that your app can act accordingly.

## **CALayer research:**

**Conclusion**
CALayers are great, but they dont have any interaction support, you have to do all interaction tasks in a root NSView. One option is to create and attach a custom nsView to all windows. And have this window setup a hitTest method on the views root layer, then you call a custom mouseDown method on the CALayer instance, The same for mouse enter exit up. mouseMove. The clipping of the frame when drawing CGContext is something we just got to live with and can be mitigated by compositing a stroke and a fill CALayer and the outer shadow can be done the layer it self. 

- [x] Do a quick test with round corners and the CAlayer layer shadow, and can it have a path?
- [ ] **Test how to handle CALayer with a sublayer , how do you get the root layer to be the hitTester so to speak**
- [x] Test if you can get the current NSView setup working concerning the overlapping mouseDown problem. Since this is solved with CALayer. 
- [x] Create 2 NSViews that overlap, add trackingarea to both, and have them overlap, which gets the mouse enter?
- [ ] Are you 100% sure that sibling nsviews cant overlap and have their cgcontext updated? since this may actually be a problem with mouse enter etc. Test this theory again to make sure. 
- [ ] CALayer and text, does it work? Could we allow a special container class in Element to allow NSView with NSTextViews?
- [ ] For maximum compatibility could we do the "do-all-NStracking-in-root-then-test-with-hittest-scheme" with NSViews for maximum compatibility?

**Testing Overlapping NSView with NSTrackingArea:** (not working)  
<img width="320" alt="img" src="https://dl.dropboxusercontent.com/u/2559476/owirgo4i2.gif">

**NOTE**
Overlapping NSTrackingArea's are not working, so it seems you have to do mouse-tracking in a topmost nsview anyway, so then the CALayer-scheme is the only way to go. 

**NOTE:**
It seems apple struggles with clipping of layer-backed views them selfs. Namely with focus rings. So in lion they introduced the methods: focusRingMaskBounds, drawfocusRingMask, noteFocusRingMaskeChanged to mitigate this problem. Which seems convoluted to me, instead they could just fix the problem in the first place, Since dropshadow isn't effected 

**Best Solution so far**  
So what if you do as the original Element code and have the stroke in a separate view of the fill view, then you align the stroke view according to your positing rules. And since outer dropshow can be applied to the layer it self nothing else needs to be offset. the drawback is that dropshadow gets separated into two places and the extra bit of overhead concerning the extra view for the line. All in all it may not pose that big of an issue. Do more research though but this seems to be a good solution to keep the boat going forward. This approach also lends it self to easily be interchanged with the "correct" solution. (one could also maybe add the outer shadow it self as layer, which is something quartz probably does anyway behind the scene, given how the frame plays such an important role in displaying things correctly) I really think this kind of composition is the way to go, its mentioned many places that composition is a good thing for optimization. So why not composite the stroke the fill and the shadow. ? you will need to test mouse behavior with this and also gestures i presume. when it comes to hit-testing it seems this can be done from any ca layer parent, and then you sort of return true or false from the sublayers if it was hit. this needs testing. 

**A new solution**
It seems by using CALayer you wont have access to NSTextViews spell checker etc. But the current way Element is implemented you acutaly use NSView, and overlapping is working, you only have a problem with the frame clipping. (check if sub layers are unclipped, because if they are then you may just offset the line and shadow etc as described in the best solution so far scenario)

- [ ] search for focus ring layer clip problem
- [ ] You might want to look at the code from DrawKit as well, since the problem of clipping may relate to struggles he had, see what he uses for hees views/layers
- [ ] look at that icon xcode tutorial that that guy who makes stream2me made. it may have clues to CALAyer tricks
- [ ] test if you can have a custom path and then add the outer shadow to the layer of that path, does the shadow fit the path? or is there a method that sets the shadow path? 
- [ ] Make a simple test with CALayer with sublayers and a hit test that works among the layers. sending events up the hirearchy, and also blocking events midway etc

**NOTE**
Argument: One reason not to use Core Animation is the lack of any Accessibility support.
Answere: It's true that a built-in view like NSTableView or NSTextView has accessibility support that a custom view built from CALayers does not, but it's mostly the same for a custom view whose entire contents is drawn directly into a graphics context. I think this is really more about implementing accessibility support in custom views in general.

You can add accessibility support to Core Animation-based user interfaces, and there was actually an entire session about this exact topic at WWDC 2007. I don't remember offhand if there was one at WWDC 2008.



**NOTE:**  
CAShapeLayer is great for animating between path states

**CAGradientLayer**   
only supports linear gradients apparently (confirm this) and does it work for osx? (confirm this)

**Updating sublayers**
Apparently you have to set the layercontentredrawpolacy to ....onsetneedsdisplay in order for sublayers to update correctly when using a custom layer hierarchy. see video at 47:02 session 217 layer backed views from apple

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
- [x] Keep digging though. cast a wiiiidddeee research net on this one and keep writing things down that you find that may be usefull in the future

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