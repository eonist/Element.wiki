**Avoid calling drawRect in parent NSViews**
The isOpaque method of NSView returns NO by default. To declare your custom view object as opaque, override this method and return YES. If you create an opaque view, remember that your view object is responsible for filling all the pixels within its bounding rectangle using opaque colors. See View Opacity for an example implementation of isOpaque.

**Everything happens in drawRect**
The first technique is to draw the content immediately using display, displayRect: (which calls the drawRect anyway) 

**Window resize optimization**
NSView provides the inLiveResize method to let you know when a live resize operation is taking place. You can use this method inside your drawRect: routine to do conditional drawing, as shown in the following example:

- (void) drawRect:(NSRect)rect
{
    if ([self inLiveResize])
    {
        // Draw a quick approximation
    }
    else
    {
        // Draw with full detail
    }
}

**Maybe NSEvent can be repacked with additional information?**
maybe pass on info with this: An application registers tracking rectangles using the NSView method addTrackingRect:owner:userData:assumeInside:. 

**Resize he cursor rects as well**
Although tracking rectangles are created and used by views, they are actually maintained by a view's window. As a result, tracking rectangles do not automatically move or resize when the view does. It is a subclass's responsibility to remove and re-register tracking rectangles when the frame of the view changes or it is inserted as a subview. This is commonly done by overriding the NSView method resetCursorRects.

**The area the cursor will change**
The addCursorRect:cursor: method allows you to register a rectangle using the view's coordinate system and specify the cursor that should be displayed while the mouse is over that rectangle. 

- [ ] Try to remove an NSView from a view, will the drawRect be called?

**Notifications in NSView**
Beyond resizing its subviews, by default an NSView instance broadcasts notifications to interested observers any time its bounds or frame rectangles change. The notification names are NSViewFrameDidChangeNotification and NSViewBoundsDidChangeNotification, respectively.


**Converting Coordinates in the View Hierarchy**

**Convert to the receiver from the specified view**
convertPoint:fromView:
convertPoint:toView:
convertRect:fromView:

**Convert from the receiver to the specified view**
convertRect:toView:
convertSize:fromView:
convertSize:toView:


**do layout in the layout method or utilize viewWillDraw**
You should probably do layout in the layout method or utilize viewWillDraw, that's the location to add and remove subviews, mark areas as being dirty and whatnot.


**disable clipping can make things faster**
By default, wantsDefaultClipping says yes, meaning your view is going to clip to whatever bounce it is actually drawing to.
Now, if you can strain all your drawing to get Rects being drawn, you can override -wantsDefaultClipping and say no and we won't do that clipping for you and it might be faster for drawing.


**Great discussion on optimizing quartz and core animation:**
http://asciiwwdc.com/2013/sessions/215 and video: https://developer.apple.com/videos/play/wwdc2013/215/