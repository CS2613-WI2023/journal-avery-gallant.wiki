<details>

  <summary>Syntax & Semantics</summary>

  ## Syntax & Semantics
  
  ### Code Structure
JavaScript, unlike python, does not have significant whitespace. Subsections of code are surrounded by curly braces, and it is up to the programmer to determine how code should be indented. Curly braces aren't necessary for single-line blocks of code. Individual lines are ended by semicolons rather than whitespace, but these are not mandatory since JavaScript has an automatic semicolon insertion feature (but this is based on whitespace which can result in [problems](https://stackoverflow.com/questions/38146185/is-whitespace-important-in-javascript)). 

  ### Variables
[Variable definition](https://www.tutorialsteacher.com/javascript/javascript-variable#:~:text=Variables%20can%20be%20declared%20and,of%20where%20they%20are%20declared.) in JavaScript is signified by one of three keywords: `let`, `var`, and `const`. `let` and `var` both define variables, but they imply scope differently from one another. Variables defined with `let` are scoped only to the current block, while `var` scopes a variable to the current function. `const` defines a constant, meaning it's value cannot be changed after definition. Constants have the same scope as variables defined with `let`. Following the keyword, one needs only provide the name of the variable, equals, and the value.  
Defining variables and a constant:  
![image](https://user-images.githubusercontent.com/64525452/218895763-47cdc546-fc2c-4642-84c0-e9134508e292.png)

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
  From what I've seen, JavaScript has a very heavy focus on asynchronous programming and callbacks. The presence of promises makes asynchronous behavior very easy to work with, and along with being able to define callback functions in parameters it makes for some very unique code structure. This focus on asynchronicity was likely brought about due to JavaScript often being used to build websites, which brings about a lot of variable-time operations like api calls and user interactions. As can be seen in [this thread](https://stackoverflow.com/questions/107464/is-javascript-object-oriented#:~:text=JavaScript%20is%20object%2Doriented%2C%20but,languages%20like%20JavaScript%20and%20Self.&text=Save%20this%20answer.,-Show%20activity%20on) that I found, there is some contention over whether or not JavaScript can be considered object oriented. Generally though, it seems as though its object oriented enough for most to consider it that. One of the points people bring up is that it doesn't technically have classes, instead having prototypes with some syntax that makes them look like classes ([More info here](https://stackoverflow.com/questions/2752868/does-javascript-have-classes)). These pseudo classes support inheritance, but not multiple inheritance. JavaScript is very dynamically typed, similarly to python, although you can not provide type hints. The syntax overall is very reminiscent of java, but still has some unique elements.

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

fs:  
This library enables easy synchronous reading of a text file into a string variable. I used the method readFileSync, which takes in as parameters the filepath as a sring, as well as encoding options as the second parameter. [Found from this article](https://nodejs.dev/en/learn/reading-files-with-nodejs/).  
Example of import and use:  
![image](https://user-images.githubusercontent.com/64525452/218869682-e622769b-befd-46d5-9b1c-03a1ab9fda7b.png)  
![image](https://user-images.githubusercontent.com/64525452/218869817-c6e75573-3d03-4681-a8e2-735166ee78a9.png)  

axios:  
The code snipped I used axios for was provided by [rapidapi](https://rapidapi.com/googlecloud/api/google-translate1). Axios is used for sending requests to an api, as well as receiving the response. I used the asynchronous function request(), which returns the response to a callback function.  
Example of import and use:  
![image](https://user-images.githubusercontent.com/64525452/218875197-0f98169a-0115-4355-a5fb-256e009581f2.png)  
![image](https://user-images.githubusercontent.com/64525452/218875267-8e56e0e0-d832-409f-a4e7-2f56efc28c41.png)  

jest:  
Jest is a unit testing library, which provides the ability to create tests and assertions (as well as some other stuff outside the scope of this assignment). I followed [this tutorial](https://zetcode.com/javascript/jest/) provided on the assignment to build my tests. The test declaration takes two parameters. The first is a string descriptor of what the test does, and the second is a callback function which contains the test. Tests are built using the expect().toBe() sequence. Both of these take in a  value as a parameter, and if the values match then that test case passes.  
Example of use:  
![image](https://user-images.githubusercontent.com/64525452/218877693-e2979da3-29ad-412e-83fd-23ac41b27784.png)

</details>

<details>
  <summary>Under-the-hood</summary>

  ## Under-the-hood

JavaScript is meant to be run in a browser, rather than as a standalone executable on a pc. For this reason we need to use node.js to handle the execution of the code. Node.js is what is called a runtime environment, and it's purpose is to provide the computer with the tools to turn the code into a executable. [Info about Node](https://www.simplilearn.com/tutorials/nodejs-tutorial/what-is-nodejs).  

Node is built on the V8 JavaScript engine, which compiles code using "Just in time" compilation, where at first it is interpreted, and then compiled on further executions in such a way that maximizes efficiency. [Info about V8](https://www.geeksforgeeks.org/how-v8-compiles-javascript-code/).  

Node manages memory in the background, not requiring any user input to allocate or free it. As with many other languages, node uses a garbage collector system to manage memory. [On the Node.js garbage collector.](https://blog.risingstack.com/node-js-at-scale-node-js-garbage-collection/#:~:text=Memory%20Management%20in%20Node.,-js%20Applications&text=Memory%20management%20provides%20ways%20to,can%20be%20manual%20or%20automatic.)  

JavaScript is best used as part of the HTML5/CSS/JavaScript trio, and as such it interfaces very well with that system.  

</details>