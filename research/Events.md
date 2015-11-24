- SterlingEvent system in the actionSwift project
try these: https://github.com/craiggrummitt/ActionSwift3/tree/master/ActionSwift3/com/actionswift/events


- Figure out how to use NSResponer with custom Events
- Research GCD GrandCentralDispatch

- Maybe make your own event system based on the need of the "Main project" and with the design of the observer pattern?


- take a look at this [apple docs](https://developer.apple.com/library/mac/documentation/Cocoa/Conceptual/EventOverview/HandlingMouseEvents/HandlingMouseEvents.html) 
- look for drag and drop and the origin of the event 

<img width="2144/2" alt="img" src="https://dl.dropboxusercontent.com/u/2559476/Screen Shot 2015-11-22 at 16.04.19.png">


NSNotificationCenter vs Delegation analysis: [here](http://www.andrewcbancroft.com/2015/02/05/nsnotificationcenter-vs-delegation-analysis/) 