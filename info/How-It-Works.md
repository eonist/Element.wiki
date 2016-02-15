**Here I will attempt to explain how Element works:** 


**Here is a normal worflow for setting up an app with StyleKit:**

1. Start by importing the default styles:  
`StyleManager.addStyles("Button{fill:blue}")`

2. Add Component instances: Buttons, Lists, textFields etc
`let btn addSubView(Button(72,24,self)) as! Button`

3. Hock up a few event handlers to perform actions when interactions occur
```swift
func onEvent(event:Event){
    print("do something")
}
btn.event = onEvent
```
4. Subclass the classes you want to add custom functionality to
class SpecialButton:Button{
    override onMouseUpInside(event:MouseEvent){
        print("special up inside")
        super.onMouseUpInside(event)
    }
}

5. Add your own UI design through css and your own svg files
`StyleManager.addStyles("~/desktop/custom.css")`

6. Compile and save your app. 
`cmd + r`



(WORK IN PROGRESS)


Element is a UI framework for OSX 

Element consits of UI components, Styles, Skins, and CSS



Start by Adding a style (can also be added from a .css file):
```swift
StyleManager.addStyle("Button{fill:yellow;} Button:down{fill:green;}")

The css should follow this syntax: elementId:classIds#id:states
```

Create a Button:
```swift
let button = Button(self)//the lets button know who its parent is (its not needed, but if used it speeds things up)
addSubView(button)//add the button to the view
```

Now lets look at the process Button goes through under the hood:

to be continued...

**How it gets its style:**
etc

**How a style gets applied to a component** (The style process)
1. Draw geom
2. Apply style to geom
3. Realize style on geom

**There are a couple of skins available:**   

```
GraphicSkin (starts out as a Decoratable Object and can be wrapped with)
RectDecorator
GradientDecorator
FilletDecorator
AssetDecorator
DropShadowDecorator
```

```
TextSkin (Is not a decorator)
...continue here
```

**How to add styles to Element:**
1. Through a .css file (supports nesting .css files through css import)
2. Through adding css syntax (recomended for quick testing)
3. Creating a Style from the ground up. involves adding a selector and styleproperties to a style (advance use only)