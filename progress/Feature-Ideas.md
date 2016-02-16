## **Support for "Hex-Uint-RGB" Colors** in the css like this: 16711680
```
let css:String = "Element{fill:\(Colors.RED);fill-alpha:1.0;}"
//or like this
let css:String = "Element{fill:\(0xFF0000);fill-alpha:1.0;}"
//or ike this
let css:String = "Element{fill:16711680;fill-alpha:1.0;}"
```

**Add an extension folder** within the utils folder that has extension for the UI elements. Initializing convenience methods etc. keep the element classes as tiny as possible. 

**Create an index builder** for the style retrival system like this one: http://www.raywenderlich.com/82599/swift-functional-programming-tutorial
(Also stored on your local maschine:Swift Functional Programming Tutorial - Ray Wenderlich.pdf)
```swift
import Foundation
typealias Entry = (Character, [String])
let words = ["Cat", "Chicken", "fish", "Dog","Mouse", "Guinea Pig", "monkey"]
println(buildIndex(words))

func buildIndex(words: [String]) -> [Entry] {
  func firstLetter(str: String) -> Character {
    return Character(str.substringToIndex(
            advance(str.startIndex, 1)).uppercaseString)
  }
 
  return distinct(words.map(firstLetter))
    .map {
      (letter) -> Entry in
      return (letter, words.filter {
        (word) -> Bool in
        firstLetter(word) == letter
      })
    }
}

[(C, [Cat, Chicken]),
 (D, [Dog]),
 (F, [fish]),
 (G, [Guinea Pig]),
 (M, [Mouse, monkey])]
```

Dont forget to set all references to parent to weak, for better memory managment:
```swift
weak var parent: Node?
```

Dont forget about osx cocoa example sin apple docs: help - osx 10.11 - cocoa layer - appkit - sample-code
```swift

```

**Pretty cool CSSSelector** (does it work better than you current implementation) Found on NSHipster (nice inspiration)  

```swift
import Foundation

struct CSSSelector {
    let selector: String

    struct Specificity {
        let id: Int
        let `class`: Int
        let element: Int

        init(_ components: [String]) {
            var (id, `class`, element) = (0, 0, 0)
            for token in components {
                if token.hasPrefix("#") {
                    id++
                } else if token.hasPrefix(".") {
                    `class`++
                } else {
                    element++
                }
            }

            self.id = id
            self.`class` = `class`
            self.element = element
        }
    }

    let specificity: Specificity

    init(_ string: String) {
        self.selector = string

        // Naïve tokenization, ignoring operators, pseudo-selectors, and `style=`.
        let components: [String] = self.selector.componentsSeparatedByCharactersInSet(NSCharacterSet.whitespaceCharacterSet())
        self.specificity = Specificity(components)
    }
}

```