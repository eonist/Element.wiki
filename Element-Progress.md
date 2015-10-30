**Drawing a gradient line in OSX/IOS isnt that easy**  
There are a couple of ways to do it:

1. CGContextReplacePathWithStrokedPath(context) (This seems to be the correct answere) // which creates a sort of outline og the stroke that you fill 
[here](http://stackoverflow.com/questions/1303855/how-to-draw-a-gradient-line-fading-in-out-with-core-graphics-iphone)   
and [here](http://stackoverflow.com/questions/20632365/draw-gradient-along-a-curved-uibezierpath) 

2.  CAGradientLayer to get the gradient effect, and use the CAShapeLayer as a mask. (backdraw: uses layer) 
[here](http://stackoverflow.com/questions/20630653/apply-gradient-color-to-arc-created-with-uibezierpath) 

3. Use blend mode and set the line -stroke as source-in  (reports of slow performance)  
[here](http://stackoverflow.com/questions/2366571/applying-a-texture-to-stroke-a-cgcontextstrokepath) 