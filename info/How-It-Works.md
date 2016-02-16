
**Here is a normal workflow for setting up an app with StyleKit:**

1. Start by importing the default styles:  
```swift
StyleManager.addStyles("Button{fill:blue}")
```

2. Add Component instances: Buttons, Lists, textFields etc
```swift
let btn addSubView(Button(72,24,self)) as! Button
```

3. Hock up a few event handlers to perform actions when interactions occur  
```swift
func onEvent(event:Event){
    print("do something")
}
btn.event = onEvent
```
4. Subclass the classes you want to add custom functionality to
```swift
class SpecialButton:Button{
    override onMouseUpInside(event:MouseEvent){
        print("special up inside")
        super.onMouseUpInside(event)
    }
}
```

5. Add your own UI design through css and your own svg files
`StyleManager.addStyles("~/desktop/custom.css")`

6. Compile and save your app. 
`cmd + r`

