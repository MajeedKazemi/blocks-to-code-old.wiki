Welcome to the blocks-to-code wiki!

# Transition Steps
Here is a list of all transitions that will happen in the blocks-to-code environment, starting from Scratch and transitioning to Python.

## From block-based Scratch to block-based Python:
* function name changes: `ask` -> `input`, `say` -> `print`
* adding syntax: `print` -> `print( )`
* unlocking new operators: `>=`, `<=`, and `%`
* the `=` operator changing to `==`
* unlocking new blocks: `for  in  :`, `elif`
* unlocking importing: along with `randint`, `choice`, and other functions.
* unlocking type conversions: `str` and `int`
* changing array indexing: 1-based to 0-based
* defining lists and variables: using a GUI -> inline
* using the + operator to join strings
* initializing lists: using the assign operator
* changing from `repeat until` to `while`

### Challenges in the above transitions:
* how to perform type-checking? and how to show warnings/errors (we want them to learn from their mistakes)
* how to check if a module is imported or not for a function? (these could change dynamically: e.g. the user to first use an import random block, then use the randint block, and then suddenly remove the import random. Here's where the tool should display some error/warning message)
* how to add/remove variables and lists when the user adds or removes them in the blocks of code?
* how to programatically add/remove/change blocks and their behavior

### The last step in the block-based environment is introducing the magic block:
* a block that can be instantiated when the user double clicks anywhere in the canvas
* it allows typing in Python code
* it shows suggestions based on what the user has typed in
* it converts itself to the selected or matched block (similar behavior is seen in CodeStruct when typing code)


## From block-based Python to text-based Python:
At this point, the block-based canvas will be switched with a text-based editor (like Monaco) and there will be a number of transition layers that will happen.

### First text-based environment
* be able to point-and-click to insert code from the toolbox into the editor (similar to grasshopper)
* be able to double click on places in the editor (holes, beginning of lines) to open up a search box with code suggestion (similar to the magic block)
* the selected code will be inserted in the double clicked hole or line
* editing code will be a combination of using the keyboard (e.g. deleting something) and then double clicking to open the search box and insert code, or scrolling through the toolbox

### Second text-based environment
* be able to write code similar to CodeStruct in the environment

### Third text-based environment:
* be able to type code freely
* there will be a lot of automatic syntax checkers that will immediately detect syntax and semantic issues 
* the syntax checkers will provide detailed suggestions on how to fix them

### Final text-based environment:
* a simple editor like VS Code (Monaco)

