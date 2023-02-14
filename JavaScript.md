<details>

  <summary>Syntax & Semantics</summary>

  ## Syntax & Semantics
  
  ### Code Structure
code structure  

  ### Variables
variables  

  ### Loops/Conditionals
lops  

**CONDITIONALS:**  
coditional  

**LOOPS:**  
While:  

For:  

  ### Functions
funions  

  ### Comments
comets  

  ### Exceptions  
eptions  

</details>

<details>
  <summary>Supported Paradigms</summary>

  ## Supported Paradigms
  

</details>

<details>
  <summary>Data Structures and Libraries</summary>

  ## Data Structures and Libraries
  ### Data Structures
Primitive types:  
According to [MDN web docs](https://developer.mozilla.org/en-US/docs/Glossary/Primitive), JavaScript claims primitive types to be data that is not an object, and has no methods or properties. These types are: `string`, `number`, `bigint`, `boolean`, `undefined`, `symbol`, and `null`. Despite having no properties or methods, JavaScript's implementation makes them appear as if they do. An example from the assignment:
![image](https://user-images.githubusercontent.com/64525452/218863325-1562f39b-de16-4737-a734-db6a57755054.png)  

Complex types:  
JavaScript supports some complex data structures, those important to the assignment were objects, arrays, and dictionaries.  
As with most object-supporting languages, JavaScript allows programmers to create their own complex types through the use of objects. These can be created as shown [here](https://www.tutorialspoint.com/What-are-Complex-Data-types-in-JavaScript#:~:text=The%20typeof%20operator%20is%20used,are%20called%20complex%20data%20types.), or through the use of a class as a template. And, of course, the language has some built-in objects for programmers to use as well.  
Like python's lists, JavaScript's arrays are more versatile than most. They allow the use of `push()` to append items, and `pop()` to remove them.  
JavaScript's dictionaries fit the standard implementation of values accessed by keys.

### Libraries
prompt-sync:  
I used this library to concurrently receive user input before beginning the api calling process. It allows the user access to a method which prints the parameter string to console, then blocks until input is received. [Here's where I discovered it.](https://sebhastian.com/javascript-console-input/) Example of import and use:  
![image](https://user-images.githubusercontent.com/64525452/218868575-a06c356c-5efd-474b-a30c-252fdc51dbc7.png)  
![image](https://user-images.githubusercontent.com/64525452/218868665-fe274bdd-f12e-4fdf-93fc-b6b432565f01.png)  

fs:  
This library enables easy synchronous reading of a text file into a string variable. I used the method readFileSync, which takes in as parameters the filepath as a sring, as well as encoding options as the second parameter. [Found from this article](https://nodejs.dev/en/learn/reading-files-with-nodejs/). Example of import and use:  
![image](https://user-images.githubusercontent.com/64525452/218869682-e622769b-befd-46d5-9b1c-03a1ab9fda7b.png)  
![image](https://user-images.githubusercontent.com/64525452/218869817-c6e75573-3d03-4681-a8e2-735166ee78a9.png)  

axios:  

</details>

<details>
  <summary>Under-the-hood</summary>

  ## Under-the-hood

JavaScript is meant to be run in a browser, rather than as a standalone executable on a pc. For this reason we need to use node.js to handle the execution of the code. Node.js is what is called a runtime environment, and it's purpose is to provide the computer with the tools to turn the code into a executable. [Info about Node](https://www.simplilearn.com/tutorials/nodejs-tutorial/what-is-nodejs).  

Node is built on the V8 JavaScript engine, which compiles code using "Just in time" compilation, where at first it is interpreted, and then compiled on further executions in such a way that maximizes efficiency. [Info about V8](https://www.geeksforgeeks.org/how-v8-compiles-javascript-code/).  

Node manages memory in the background, not requiring any user input to allocate or free it. As with many other languages, node uses a garbage collector system to manage memory. [On the Node.js garbage collector.](https://blog.risingstack.com/node-js-at-scale-node-js-garbage-collection/#:~:text=Memory%20Management%20in%20Node.,-js%20Applications&text=Memory%20management%20provides%20ways%20to,can%20be%20manual%20or%20automatic.)  

JavaScript is best used as part of the HTML5/CSS/JavaScript trio, and as such it interfaces very well with that system.  

</details>