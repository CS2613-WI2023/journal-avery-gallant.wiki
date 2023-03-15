<details>

  <summary>Syntax & Semantics</summary>

  ## Syntax & Semantics
  
  ### Code Structure
Racket is wildly different from the other languages covered so far in this course, in many ways. Syntactically, aside from the special characters  ( ) [ ] { } " , ' ` ; # | \ as well as number constants, almost every sequence of characters is treated as an identifier. An identifier is used in conjunction with the word define and an expression (and optionally some other identifiers as parameters) to bind that identifier to the expression. Ex: (define (name arg1 arg2 ... argN) expression). From there on the identifier, along with it's args if defined with some, will act like an alias for the expression it was defined with. Depending on the expression used, this can act as a constant or a function call.   

  ### Data Structures  
[Arrays](https://www.w3schools.com/js/js_arrays.asp) are defined like any other variable, but the value has to be of the format `[item1, item2, ... itemN]` or just `[]` for an empty array. To access elements of the array one just has to give the variable name alongside `[index]`, where `index` is a positive integer or string number corresponding to an element of the array.  
Defining and indexing an array:  
![image](https://user-images.githubusercontent.com/64525452/218897830-232fcd36-21d4-4aa6-8b01-ab922387a310.png)  

[Dictionaries](https://pietschsoft.com/post/2015/09/05/javascript-basics-how-to-create-a-dictionary-with-keyvalue-pairs) don't explicitly exist in JavaScript but can be created using objects. The syntax for this is similar to arrays but uses curly braces: `{key1:value1, key2:value2}` or just `{}`. They are indexed just like arrays, but the key can be anything, not just a number.  
Defining and indexing a dictionary:  
![image](https://user-images.githubusercontent.com/64525452/218899299-3fdc7db9-53b4-4c9c-a2cc-f1176059ac12.png) 

  ### Loops/Conditionals
All the standard loops and conditionals that one would expect are present in JavaScript.

**CONDITIONALS:**  
Javascript follows the classic `if:` `else if:` `else:` format that many other languages do. The description of their behaviour is similar to [that of python's](https://github.com/CS2613-WI2023/journal-avery-gallant/wiki/Python#loopsconditionals), but rather than accepting on a boolean true, they accept on any [truthy](https://developer.mozilla.org/en-US/docs/Glossary/Truthy) value.  
Example:  
![image](https://user-images.githubusercontent.com/64525452/218906783-c10b7766-7749-41c1-a19d-0e79085f37f9.png)

**LOOPS:**  
[While](https://www.w3schools.com/js/js_loop_while.asp):  
While loops operate like if statements, but they repeat their associated code until their condition is no longer truthy, re-evaluating it at the start of every loop.  
Example:  
![image](https://user-images.githubusercontent.com/64525452/218904925-c09d251d-1ff2-401b-b28a-2652699273c3.png)  

[For](https://www.w3schools.com/js/js_loop_for.asp):  
JavaScript uses the common three parameter model of for loop: `for(initial; condition; repeat)`. the `initial` statement executes once at the beginning of the loop, `condition` is checked each loop to determine if it should continue or break, and the `repeat` statement is run every loop.  
Example:  
![image](https://user-images.githubusercontent.com/64525452/218905957-5bc0c4e8-6aa7-4f90-b566-50ef5563a7e4.png)

  ### Functions
[Functions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions) in JavaScript are defined with the `function` keyword. Following the keyword, a name and parameters must be provided. Parameters can be given [default values](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Default_parameters) by simply making them equal a value in the definition. All parameters are optional, and default to `undefined` if no default value is provided. Calling a function looks much the same as defining one, but the keyword is dropped, and the parameters are replaced with the intended values. A function has the option of returning a value, in which case one can put that value in a variable by setting it equal to the function call.  
Example of Function:  
![image](https://user-images.githubusercontent.com/64525452/218908861-74158997-8adf-4400-b8b1-c3da51a96d10.png)

[Anonymous functions](https://www.javascripttutorial.net/javascript-anonymous-functions/) are functions defined without a name. These are often used as callback functions, and get defined in the parameters of another function call. There are two syntaxes for anonymous functions, both of which can be seen in this example, which provides two callback functions as parameters for `someFunc`:  
![image](https://user-images.githubusercontent.com/64525452/218909725-9f405f53-1cc8-4920-950c-79787545ceb7.png)   

  ### Comments
JavaScript supports both single and multi-line [comments](https://www.w3schools.com/js/js_comments.asp). Single line comments are signified by `//` and multi-line comments start with `/*` and end with `*/`.  
</details>

<details>
  <summary>Supported Paradigms</summary>

  ## Supported Paradigms
  Racket is fundamentally very different from the previous two languages we worked with in this course. First of all it's a [functional language](https://www.tutorialspoint.com/functional_programming/functional_programming_introduction.htm), meaning it is very heavily declarative, with little focus on imperative programming. Because of the different flow control, it makes heavy use of recursion rather than iteration, with the former often being the easier and more apparent solution. [Typed racket](https://docs.racket-lang.org/ts-guide/types.html) supports the data types string, char, boolean, numbers (various subtypes), and each identifier is it's own type. Polymorphism is supported according to [this page](https://docs.racket-lang.org/ts-guide/types.html#%28part._.Polymorphism%29), via abstract data structures and function definitions. Classes, as well as inheritance, are provided by the racket/classes library. This functionality wasn't used anywhere in the assignment, but more info can be found [here](https://docs.racket-lang.org/reference/mzlib_class.html#:~:text=inheritance%3A%20An%20object%20of%20a,replaced%20in%20the%20derived%20class.).

</details>

<details>
  <summary>Data Structures and Libraries</summary>

  ## Data Structures and Libraries
  ### Data Structures
Primitive types:  
According to [MDN web docs](https://developer.mozilla.org/en-US/docs/Glossary/Primitive), JavaScript claims primitive types to be data that is not an object, and has no methods or properties. These types are: `string`, `number`, `bigint`, `boolean`, `undefined`, `symbol`, and `null`. Despite having no properties or methods, JavaScript's implementation makes them appear as if they do. An example from the assignment:
![image](https://user-images.githubusercontent.com/64525452/218863325-1562f39b-de16-4737-a734-db6a57755054.png)  

Complex types:  
JavaScript supports some complex data structures, those important to the assignment were objects, [arrays](https://www.w3schools.com/js/js_arrays.asp), and [dictionaries](https://pietschsoft.com/post/2015/09/05/javascript-basics-how-to-create-a-dictionary-with-keyvalue-pairs) (which don't explicitly exist but can be faked using objects).  
As with most object-supporting languages, JavaScript allows programmers to create their own complex types through the use of objects. These can be created as shown [here](https://www.tutorialspoint.com/What-are-Complex-Data-types-in-JavaScript#:~:text=The%20typeof%20operator%20is%20used,are%20called%20complex%20data%20types.), or through the use of a class as a template. And, of course, the language has some built-in objects for programmers to use as well, such as the very important promises.  
Like python's lists, JavaScript's arrays are more versatile than most. They allow the use of `push()` to append items, and `pop()` to remove them.  
JavaScript's dictionaries fit the standard implementation of values accessed by keys.

### Libraries
prompt-sync:  
I used this library to concurrently receive user input before beginning the api calling process. It allows the user access to a method which prints the parameter string to console, then blocks until input is received. [Here's where I discovered it.](https://sebhastian.com/javascript-console-input/)  Example of import and use:  
![image](https://user-images.githubusercontent.com/64525452/218868575-a06c356c-5efd-474b-a30c-252fdc51dbc7.png)  
![image](https://user-images.githubusercontent.com/64525452/218868665-fe274bdd-f12e-4fdf-93fc-b6b432565f01.png)  



</details>

<details>
  <summary>Under-the-hood</summary>

  ## Under-the-hood

JavaScript is meant to be run in a browser, rather than as a standalone executable on a pc. For this reason we need to use node.js to handle the execution of the code. Node.js is what is called a runtime environment, and it's purpose is to provide the computer with the tools to turn the code into a executable. [Info about Node](https://www.simplilearn.com/tutorials/nodejs-tutorial/what-is-nodejs).  

Node is built on the V8 JavaScript engine, which compiles code using "Just in time" compilation, where at first it is interpreted, and then compiled on further executions in such a way that maximizes efficiency. [Info about V8](https://www.geeksforgeeks.org/how-v8-compiles-javascript-code/).  

Node manages memory in the background, not requiring any user input to allocate or free it. As with many other languages, node uses a garbage collector system to manage memory. [On the Node.js garbage collector.](https://blog.risingstack.com/node-js-at-scale-node-js-garbage-collection/#:~:text=Memory%20Management%20in%20Node.,-js%20Applications&text=Memory%20management%20provides%20ways%20to,can%20be%20manual%20or%20automatic.)  

JavaScript is best used as part of the HTML5/CSS/JavaScript trio, and as such it interfaces very well with that system.  

</details>