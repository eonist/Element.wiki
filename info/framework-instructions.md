1. Download [Element](https://github.com/eonist/Element)  and [swift-utils](https://github.com/eonist/swift-utils) 
2. make .framework from swift-utils files
3. make .framework from Element files (drag Utils.framework into framework project)
4. make a new App project. (drag both Element.framework and Utils.framework into app-project)
5. Add both frameworks under Embedded binaries in the app's General settings
6. Add Hello world code from [here](https://github.com/eonist/Element#installation) 

**Note:** [How to make .framework](http://stylekit.org/blog/2017/01/14/framework/) 


Alternatively you can drag and drop [these](https://github.com/carg0/framework) Binaries into your XCode project and test Element right away. Don't forget Adding the frameworks to the Embedded binaries section. And you should be able to test Element in no time.