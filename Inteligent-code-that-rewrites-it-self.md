Dynamic decorators:

1. You need a parser that returns all decorators from an instance

2. All decorators needs to work in any order

3. Then you create a list of decorators from the style.

 4.  Then you add or remove depending on the diff from the two lists

 5.  Its difficult to remove from a decorator. 

Another solution:

1. When you setSkin you Remove the graphics from the skin

2. And then recreate the decorator hierarchy based on the newest skinState
