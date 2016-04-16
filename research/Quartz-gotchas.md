## Clearing Context
When you want to clear context you can do this by:  
1. CGContextClearRect(context,NSRect(0,0,100,100)) this option will make a black hole in your context that sees through everything. So it has limited use.  
2. Redraw the NSView by calling setDisplay(), or some other method to call drawRect()  
3. Clipping?   