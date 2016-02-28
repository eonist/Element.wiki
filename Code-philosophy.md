1. Alot of comments. I sprinkle comments everywhere when i code. Especially if im unsure about the code. The idea comes from spatial relationships. The more personal context you can add to a piece of code the easier it will be to trigger the idea/mind-set you had at the time of writing. I write so much code and research so many different things that keeping it all in my head is impossible. So i leave behind clues to help out. This can also help other developers grasp the thinking behind a code descision etc. comments dont hurt readability, if it does just turn down the font kontrast on comments in general. Voila you now have clean code. 

2. Small classes. With clear responsibilities. Think how nature designs its objects. There is no room for fluff in the natural world. Things are refined to be less not more. Also scrolling is cognativly taxing.

3. As little empty space as possible. Again derived from the natural world. Readability increases if you dont have to scorll. Your eyes are much faster if they dont have to account for motion aswell. Do you think you will spot a cheata in the bushes if you stand still or if you passed by in a car?

4. Create distict classes rather than long variable names: getScrollWheelInMomentumDeltaY Or just ScrollWheelParser.momentumDeltaY(scrollWheel) why? Try to find that getScroll.... Method in a class with 300 other similarly long named methods. Its cognativly much ligther to think of classes that has few methods than fewer classes that have many methods. Again from spatial relationships. 

5. Subclassing rather than composition or prototype scripting. Subclassing is closer to Nature. Composition is cognativly taxing which you dont need when your trying to solve conplex abstarct mathematic models. Composition should only be used if its better for performance than subclassing. Views are notoriously performance draining, this would justift using composition in place of subclassing. But use an abstract base class so that you dont have to implment all methods in the interface/protocol. Prototype is closer to magic than nature. A cat cant suddenly swim. Its hard to understand how classes gets their magical prototype abilities from. And therefor its cognativly taxing. More stuff to remember. I use prototypes to attach functionality to classes i want to keep small. This is great if you keep the prototype methods close by or in the same class. 

6. Instance classes should have as few methods as possible. Preferably only have methods that a subclass can override. Private methods that can be static should be outsourced to private or public classes with static class methods, this keeps instance classes small and easy to subClass, also functional programming aspect of static methods is great. 

7. 



Spatial relationships: https://en.wikipedia.org/wiki/Method_of_loci