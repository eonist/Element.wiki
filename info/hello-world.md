## Hello world w/ Element

### Swift code:

```swift
let style = Style("Button",[],[StyleProperty("fill",NSColor.blue)])
StyleManager.addStyle(style)
let btn = addSubView(Button(96,24))
func onClick(event:Event){
	if(event.type == ButtonEvent.upInside){Swift.print("Hello world")}
}
btn.event = onClick
```

### Demo:
<img width="1048" alt="img" src="https://raw.githubusercontent.com/stylekit/img/master/hello world.mp4.gif">