**Similar project for styling UI xib files(IOS):**  
Pixate [here](https://github.com/Pixate/pixate-freestyle-ios) 

Origami by facebook: [here](http://facebook.github.io/origami/) (uses quartz) 

Facade (ui layout framework) [here](https://github.com/mamaral/Facade)  

Materialkit [here](https://github.com/GraphKit/MaterialKit) 

Neon UI framework: [here](https://github.com/mamaral/Neon)   

TWUI by twitter : [here](https://github.com/twitter/twui)   

Chameleon by IconFactory: [here](http://chameleonproject.org)   

Snapkit w/masonry and Fuse should be mentioned

Paint code app (doesnt have line gradient! so its not a good solution for design)

**Class-Name of in a custom class in swift**:
```swift
var className: String? {
    return __FILE__.lastPathComponent.stringByDeletingPathExtension
}
//Now you can simply call the class name on your object like so:

myObject.className
//Please note that this will only work if your class definition is made within a file that is named exactly like the class you want the name of.

//As this is commonly the case the above answer should do it for most cases. But in some special cases you might need to figure out a different solution.

//If you need the class name within the class (file) itself you can simply use this line:

let className = __FILE__.lastPathComponent.stringByDeletingPathExtension
```

**Better solution for custom class name in swift:**
```swift
//To get class name as String declare your class as following
@objc(YourClassName) class YourClassName{}
//And get class name using following syntax
NSStringFromClass(YourClassName)
```

Some greate stuff here related to Element style selctors (Specificity of  cascade ordering):
```
http://nshipster.com/swift-comparison-protocols/
http://www.w3.org/TR/CSS2/cascade.html#cascading-order
```

**Optimizing Array, Dictionaries and other datastructures** (great stuff also saved as pdf): http://www.raywenderlich.com/79850/collection-data-structures-swift

**Indexable dictionary:** http://www.raywenderlich.com/82572/swift-generics-tutorial (wow!!!, also saved as pdf)

**Similar project:**
pluralsight - Qt Quick Fundamentals (great inspiration)