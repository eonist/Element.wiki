## Programatic UI 

Programatic UI is when you program your UI rather than Use a UI builder that does this for you. When you program your UI you start by subclassing the window then the view in that window then you add Default Buttons and Text fields. You Subclass or extend The Components you want more control over. 

**Simplified example:**  

```swift
class CustomWin:Win{}
class CustomView{
	init(){
		super.init()
		let btn = Button()
		let text = TextField()
	}
}
```

**Subclass the Button class to add custom functionality**  

```swift
CustomButton:Button{
	func onUpInside(event:MouseEvent){
		self.x +=50/*Moves the button 50px right every time its clicked*/
	}
}
```

## Note:  
Even if its easier to build an app with a UI builder at first. Down the road there are many benefits of programming the interface with code. Easier to version control is one. Easier to add custom functionality as the underlying framework is very light. And is not bloated by trying to support the legacy of 10 previous OSX versions. StyleKit is built in swift from the ground up with one idea in mind. To make it easier to add your own design and functionality. Its also easier to completely change the design because the design is stored in one central place. In a folder that contains the .css files. You can also opt out of using css if you prefer adding design through Style instances.  


```swift
let buttonStyle = Style("idle",Selector("Button"))
let styleProperty = StyleProperty("fill","0x00FF00")/*NSColor.blueColor().hex will also work*/
buttonStyle.addStyleProperty(styleProperty)
StyleManager.addStyle(buttonStyle)
```

**Although Its a lot easier to use css.**   
You can also use css stored in a string for quick tests etc:  

```swift
let css:String = "Button{fill:blue;}"
StyleManager.addStyle(css)
```

**There are other programatic UI frameworks out there as well:**   
The twitter app in osx uses: [TWUI](https://github.com/twitter/twui) or [Pixate](https://github.com/Pixate/pixate-freestyle-ios)  for IOS and a lot of companies have their own proprietary programatic UI's like [TapBots](http://www.TapBots.com/) or [Airmail](http://airmailapp.com/) and [others](https://github.com/eonist/Element/wiki/Competition) 