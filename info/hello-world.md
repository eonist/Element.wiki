## Hello world in Element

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

### Playground Demo:
<img width="1048" alt="img" src="https://raw.githubusercontent.com/stylekit/img/master/hello world.mp4.gif">

### Resources:
[NSView in playground](https://gist.github.com/eonist/0aa86f28aaec7f94729f3cbfdab83636)   
  
[Third party frameworks in playground](http://stylekit.org/blog/2017/01/16/playground-and-framework/)   