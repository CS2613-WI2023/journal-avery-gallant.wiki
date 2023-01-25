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
The range() function can be helpful for recreating the functionality of most languages' standard for loops. More on that in functions.
  ### Functions
Functions are defined with the `def` keyword. following `def` is the name of the function, then the required parameters, separated by commas, all wrapped in parentheses. Parameters may be typehinted or/and optional, but all optional parameters must follow all mandatory ones. Typehints follow the same format as in variable definition. optional parameters have a full variable definition as a parameter, with the specified value used as the default in the case that the user does not provide a value. Example:  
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

</details>

<details>
  <summary>Data Structures and Libraries</summary>

  ## Data Structures and Libraries
</details>

<details>
  <summary>Under-the-hood</summary>

  ## Under-the-hood
  
</details>