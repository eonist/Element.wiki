**Drawing a gradient line in OSX/IOS isnt easy**   
There are a couple of ways to do it:

- [ ] Try to work with the UIGraphicsGetCurrentContext
- [ ] Try to work with general drawing, get a basic understanding and make some utility classes

1. CGContextReplacePathWithStrokedPath(context) (This seems to be the correct answere) // which creates a sort of outline og the stroke that you fill  
[here](http://stackoverflow.com/questions/1303855/how-to-draw-a-gradient-line-fading-in-out-with-core-graphics-iphone)   
and [here](http://stackoverflow.com/questions/20632365/draw-gradient-along-a-curved-uibezierpath) 

2.  CAGradientLayer to get the gradient effect, and use the CAShapeLayer as a mask. (backdraw: uses layer)  
[here](http://stackoverflow.com/questions/20630653/apply-gradient-color-to-arc-created-with-uibezierpath) 

3. Use blend mode and set the line -stroke as source-in  (reports of slow performance)  
[here](http://stackoverflow.com/questions/2366571/applying-a-texture-to-stroke-a-cgcontextstrokepath) 

4. CGContextClip(context)  can also be used (masking i guess)  
its mentioned [here](http://stackoverflow.com/questions/1303855/how-to-draw-a-gradient-line-fading-in-out-with-core-graphics-iphone) 

5. A bit of a stretch but might work: Graham Cox's excellent GCDrawKit has a -strokedPath  
CGContextReplacePathWithStrokedPath() method to retrieve a path that is the outline of the stroked path. Graham Cox's excellent GCDrawKit has a -strokedPath category method on NSBezierPath that will do this for you without needing to drop down to Core Graphics.


**So what im thinking** is that I start with the Quartz books and try to make shapes etc, then make examples of masking, different lines, then make utility methods for all of this to have it all in a convenient place. You need to dig down to core graphics anyway at some point so just do it now already. Start small and make examples

**Note:** the CGContextReplacePathWithStrokedPath method it also uses a gradient that clips the path. Here is the basic setup:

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