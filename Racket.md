<details>

  <summary>Syntax & Semantics</summary>

  ## Syntax & Semantics
  
  ### Code Structure
Racket is wildly different from the other languages covered so far in this course, in many ways. Syntactically, aside from the special characters  ( ) [ ] { } " , ' ` ; # | \ as well as number constants, almost every sequence of characters is treated as an identifier. An identifier is used in conjunction with the word define and an expression (and optionally some other identifiers as parameters) to bind that identifier to the expression. Ex: (define (name arg1 arg2 ... argN) expression). From there on the identifier, along with it's args if defined with some, will act like an alias for the expression it was defined with. Depending on the expression used, this can act as a constant or a function call.  
Racket code is very simple, consisting almost entirely of parentheses and identifiers. For this reason, there's not nearly as much to describe as in other languages, but I'll cover some situations I found important in addition to the basic syntax.  

  ### Data Structures  
[Lists](https://docs.racket-lang.org/reference/pairs.html) are defined with `'(list contents)`, or one of the several list-building functions provided by racket.

  ### Loops/Conditionals
Racket handles loops and conditionals much differently from other languages.

**CONDITIONALS:**  
The if conditional in racket follows this format: `(if (cond. expression) (true expression) (false expression))`, where if cond. expression returns true, then true expression will be executed. otherwise, false expression gets executed.

**LOOPS:**  
Because of the de-emphasization of iteration in racket, loops are also de-emphasized. While loops remain unimplemented without importing a library, and for loops exist as a executable identifier, rather than a keyword.  
For loops follow the format: `(for ([sequence expr]) (body expr))`, where `body expr` will be executed once per item in the sequence returned by `sequence expr`.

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
  Racket is fundamentally very different from the previous two languages we worked with in this course. First of all it's a [functional language](https://www.tutorialspoint.com/functional_programming/functional_programming_introduction.htm), meaning it is very heavily declarative, with little focus on imperative programming. Because of the different flow control, it makes heavy use of recursion rather than iteration, with the former often being the easier and more apparent solution. Typing is technically dynamic, since type errors are only detected at runtime, but typing definitely feels different since variables don't exist in quite the same way as other languages. Polymorphism is supported according to [this page](https://docs.racket-lang.org/ts-guide/types.html#%28part._.Polymorphism%29), via abstract data structures and function definitions. Classes, as well as inheritance, are provided by the racket/classes library. This functionality wasn't used anywhere in the assignment, but more info can be found [here](https://docs.racket-lang.org/reference/mzlib_class.html#:~:text=inheritance%3A%20An%20object%20of%20a,replaced%20in%20the%20derived%20class.).

</details>

<details>
  <summary>Data Structures and Libraries</summary>

  ## Data Structures and Libraries
  ### Data Structures
The main data structure I used in the assignment is the basic [list](https://docs.racket-lang.org/reference/pairs.html). It is defined with `'(list contents)`, or one of the several list-building functions provided by racket.  

### Types  
Due to the way racket programming works, types are not often mentioned explicitly. However, [Typed racket](https://docs.racket-lang.org/ts-guide/types.html) does support data types string, char, boolean, numbers (various subtypes), and each identifier is it's own type.

### Libraries
Aside from the standard library, I used only one library.  
math/special-functions provided the gamma function, which I used to calculate the factorials in question 3.  

</details>

<details>
  <summary>Under-the-hood</summary>

  ## Under-the-hood

Racket can be used very effectively for scripting due to it's lack of boilerplate and simple syntax, but it also has applications in larger scale programming.

According to [this page](https://docs.racket-lang.org/reference/compiler.html#:~:text=Racket%20programs%20and%20expressions%20are,and%20on%2Dthe%2Dfly.), racket compiles on the fly, as it is run. This only occurs after is is converted into bytecode, which saves on compilation time in subsequent runs.

[Memory allocation](https://docs.racket-lang.org/inside/im_memoryalloc.html) is managed automatically with malloc by a garbage collector, but the user can control it manually with the scheme-malloc set of functions.

</details>