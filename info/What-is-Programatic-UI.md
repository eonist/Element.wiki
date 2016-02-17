## Programatic UI 

Programatic UI is hen you program your UI rather than Use a UI builder that does this for you. When you program your UI you start by subclassing the window then the view in that window then you add Default Buttons and Text fields. You Subclass or extend The Components you want more control over.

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
	func onUpInside{
		self.x +=50/*Moves the button 50px right every time its clicked*/
	}
}
```