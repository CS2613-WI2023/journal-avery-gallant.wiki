<details>

  <summary>Syntax & Semantics</summary>

  ## Syntax & Semantics
  
  ### Code Structure
  Python code, unlike many others, treats whitespace as significant. While it is standard practice to control indentation for the sake of readability in all languages, python as incorporated this into the syntax. This removes the need to have loop-defining braces {}, instead considering everything with the same indentation (locally) to be in the same loop/other structure. The beginning of this indent is signified by a colon (:) at the end of the line defining the structure. This leads to some cleaner-looking code but can cause confusion when whitespace is lost ore removed for some reason or another, as the ends of structures aren't rigidly defined.

The overall syntax of python is similarly simplified, as will be seen in the further sections. All in all it results in a language that is very easy to read and use.
  ### Variables
Variable definition is at its simplest in python. It requires no type definition (although type hints do exist)  
To declare/instantiate a variable one just needs the basic format: `name = value`.  
Type hinting follows this format: `name: type = value`. Specifying a value is optional.  

Theres some syntax specific to indexing complex typed variables. It involves surrounding an index value in square braces next to the name of the variable, which will return a value depending on the rules defined by that particular complex type.

List variables use this syntax. To access a particular element of a list, the index value used is an int n, and will return the nth element in the list. ex:  
`list = [1, 2, 3, 4]`  
`list[3]` will return the value 4

Dictionaries also use this indexing syntax. They store data in a key/value format, both of which can be of any type. ex:
`dict = {'a':1, 'b':2, 'c':3}`  
`dict['a']` will return the value 1
  ### Loops/Conditionals
All the standard loops and conditionals one would expect are present in python.  

**CONDITIONALS:**  
For conditional statements, python has the well-known `if:` `elif:` `else:` format. Elif and else must have an if statement preceding them, but an if statement can exist on it's own. When one has both elif and else conditions, elif must precede else. There can only be one else per if, but there can be multiple elifs.  
If statements and elif statements must have a condition. This is always just a single boolean value, or expression to be evaluated into a boolean value. If True, the associated code is run. Otherwise, it is skipped. The format of these can be seen in the example below:  
`if boolean_expression:`  
`     # do something`  
`elif another_boolean_expression:`  
`    # do something else`  
`else:`  
`    # do another thing`

**LOOPS:**  
While:  
While is somewhat similar to if, but rather than executing it's associated code only once, it executes it repeatedly, re-evaluating the condition on every loop until it comes out False. Its syntax is as follows:  
`while boolean_expression:`  
`    # do something repeatedly`  

For:  
Python's for loops operate like most other languages' for each loops. They take a variable name and an iterable, and execute the associated code once for each item in the iterable, with the item accessible through the given variable name. The syntax is as follows:  
`for item in iterable:`  
`    # do something that probably involves item and iterable`  
The range() function can be helpful for recreating the functionality of most languages' standard for loops. It returns a numeric iterator, which can be useful for indexing lists or other purposes that require knowing which iteration is occurring.
  ### Functions
Functions are defined with the `def` keyword. Following `def` is the name of the function, then the required parameters, separated by commas, all wrapped in parentheses. Parameters may be typehinted or/and optional, but all optional parameters must follow all mandatory ones. Typehints follow the same format as in variable definition. optional parameters have a full variable definition as a parameter, with the specified value used as the default in the case that the user does not provide a value. Example:  
`def example_function(mandatory_param, typed_param:type, optional_param=default_value):`  
`    #do something`  

Function calls look much like function definitions, but without the `def` keyword or trailing colon. The parameters are ordered, requiring the same order in the function call as in the definition. An example function call is as follows:  
`example_function(input_1, input_2, optional_param = input_3)`  
  ### Comments
Comments in python are very simple. All text that follows a # for the rest of the line will be considered a comment. Multi-line comments do not exist in python.
  ### Exceptions  
Although we didn't work with exceptions in the assignment, I'll include some info about handling them anyway. In python exceptions are handled with a try and one or more except statement(s). These go hand in hand, you cannot have one without the other. The try statement contains the line of code liable to raise an exception, and optionally some other code associated with or requiring it. The except statement can specify a particular exception to catch, or just blindly catch all exceptions raised. Upon catching an exception, the code associated with the except block will be run. Some example syntax is as follows:  
`try:`  
`    # code that can throw an exception`  
`except exception_type:`  
`    # code to run on except`
</details>

<details>
  <summary>Supported Paradigms</summary>

  ## Supported Paradigms
Python is an object-oriented language, but doesn't follow object-oriented design as strictly as languages like java. For example, I could write and run a small script without all of the class and function definition that java requires. 

Python is very abstracted. Best example of this is the variables. A lot of the work involved in considering types and memory usage is abtracted away, resulting in python variables being very easy to use. As a result of this any programs written in the language will run slower than their other-language counterparts. This is a result of all of the extra processing offloaded from the user onto the interpreter. This can be beneficial or detrimental depending on the context.  
Related to this, and as mentioned in the syntax section, variables in python are dynamically typed, but it allows type hinting.

Python has no pointer functionality, it operates solely on reference.

Python supports most common class structure related concepts, like inheritance, and overriding. It does not support overloading, however, in part because function parameters are not typed.  

Polymorphism is supported in python. Many built in functions (for example, len()) can operate on a variety of different data types, and users can create functions with similar functionality. This is made very easy by the dynamically typed variables.
</details>

<details>
  <summary>Data Structures and Libraries</summary>

  ## Data Structures and Libraries
  ### Data Structures
Primitive types:  
The main few primitive types I consider important are boolean, int and float.  

Strings:  
Strings are a derived data type, so they have lots of useful function calls associated with them. To define a string, the " or ' characters are used. Any piece of text wrapped in those characters is considered a string. String functions that came in handy doing the assignment were: split(), which splits a string into a list of substrings, split on every instance of a substring specified in split's parameters.  

Complex types:  
Python's most useful built-in complex datatypes (in my opinion) are lists [] and dictionaries {}. The list shares syntax with most other languages' arrays, but the functionality of them is much more like an arraylist. The main difference from arrays is that lists are not fixed length, allowing append() and extend() to be used to add elements and pop() to remove elements. Dictionaries are similar to lists, but rather than indexing elements by their position in the object, each value has a user defined key that is used as an index.

### Libraries
Math:  
The math library is full of many useful math functions. In the assignment, I used it for the rounding functions ceil() and floor(), which round a number up and down, respectively. Other functions I've used in the past are pow() to work with exponents, sqrt() to take the square root of a number, and it has pretty much any other math function one can think of.

Csv:  
The csv library contains utilities for working with csv files. I used this in the assignment specifically for its functionality of writing lists to csv files as rows.

</details>

<details>
  <summary>Under-the-hood</summary>

  ## Under-the-hood
Python is compiled into bytecode which is then interpreted by a virtual machine. This makes it very portable, and runnable by any device with the virtual machine installed.  
Python very extensively abstracts away memory management, the programmer has little to no control over what happens to things stored in memory or when. This is handled in part by the garbage collector, which is able to decide when to do away with stale data to free up memory.

Python intends to achieve the functionality of both scripting and programming focused languages. It has the feature set and functionality to be used as either, as it's very quick and easy to write and run a script but also robust enough to make more advanced apps.

I know from experience that python interfaces with c very well, and also from my knowledge of it being built using c. I even came across the fact that the range() function is taken directly from c, in my research on function definitions.
</details>