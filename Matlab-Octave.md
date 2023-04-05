<details>

  <summary>Syntax & Semantics</summary>

  ## Syntax & Semantics
  
  ### Code Structure
Matlab has relatively simple syntax. Line ends are denoted by `;`, array indexing and function calls both
Racket is wildly different from the other languages covered so far in this course, in many ways. Syntactically, aside from the special characters  `( ) [ ] { } " , ' ` ; # | \` as well as number constants, almost every sequence of characters is treated as an identifier. An identifier is used in conjunction with the word define and an expression (and optionally some other identifiers as parameters) to bind that identifier to the expression. Ex: `(define (name arg1 arg2 ... argN) expression)`. From there on, the identifier, along with it's args if defined with some, will act like an alias for the expression it was defined with. Depending on the expression used, this can act as a constant or a function call.  
Racket code is very simple, consisting almost entirely of parentheses and identifiers. For this reason, there's not nearly as much to describe as in other languages so this section will be quite a bit shorter than for the other languages.

  ### Data Structures  
Arrays are initialized either by using a built in function (eg. zeros, cell) or with comma separated values and semicolon separated rows between square brackets (eg. `[1, 2, 3; 4, 5, 6]`)  
They are indexed with parentheses. The first parameter represents the row(s) to access and the second the column(s). Multiple rows or columns can be accessed with `:`, as shown in the example.  
Ex:  
Accessing the 3rd element in a 2d array: `arr(3)`  
Accessing the all elements of the 3rd to 5th rows of a matrix: `mx(3:5, :)`

  ### Loops/Conditionals
Racket handles loops and conditionals much differently from other languages.

**CONDITIONALS:**  
The if conditional in matlab follows this format: The block is started with `if <condition>`, and ended with the `end` keyword. Between those, if the `elseif <condition>` or `else` keywords are present, then the lines of code below them will follow their respective conditions.

**LOOPS:**  
Loops are formatted very similarly to if statements in matlab. While loops use the format: `while <condition>` and for loops follow: `for <iterated variable> = <startvalue>:<endvalue>`. Both of these loops are terminated with the `end` keyword as well.  

  ### Comments
Matlab uses `%` to signify single line comments, and multi-line comments begin with `%{` and end with `%}`
</details>

<details>
  <summary>Supported Paradigms</summary>

  ## Supported Paradigms
Matlab supports [several paradigms](https://www.cdslab.org/matlab/notes/preliminary-foundations/matlab-for-beginners/index.html#:~:text=MATLAB%20is%20a%20multi,object%2Doriented%20programming%20(OOP)), depending on how the user wishes to use it. Programming the assignments, I primarily used the built in mathematical and graphing functions in an imperative manner. Due to it's statistical and mathematical focus, programming in matlab is very array and matrix focused, with many functions taking them in as parameters or returning them. Typing is dynamic, and numerical values make up the majority of those used while programming. Matlab makes heavy use of polymorphism, with many to most built in functions allowing a variety of different parameter combinations, and the dynamic typing allows for even more polymorphic capabilities.
[Classes](https://www.mathworks.com/help/matlab/object-oriented-programming.html) do exist in matlab, but I didn't personally make use of them in any of the assignment questions.


</details>

<details>
  <summary>Data Structures and Libraries</summary>

  ## Data Structures and Libraries
  ### Data Structures
By far the most often used data structure in matlab is the matrix/vector/array. Several other data structures are listed in the link below, several of which I used in the assignment. Those are categorical arrays, tables, and cell arrays.

### Types  
A list of matlab's supported types can be found [here](https://www.mathworks.com/help/matlab/data-types.html). The language is dynamically typed, so the exact type of a variable often does not matter to a user (unless they explicitly need a certain type).

### Libraries
I did not import any external libraries for this assignment. The standard library was extensive enough to cover all of my needs.

</details>

<details>
  <summary>Under-the-hood</summary>

  ## Under-the-hood

Matlab has little boilerplate, so it can be used very easily to script mathematical and statistical problems, with the added benefit of easy graph and chart creation to display the results.

Matlab is interpreted when run from the editor, with code being executed on the fly. This works very well with it's use as a scripting language. There exists a compiler provided by mathworks that lets users compile their programs though. Info on matlab interpreter/compiler [here](https://www.cdslab.org/matlab/notes/preliminary-foundations/matlab-for-beginners/index.html#:~:text=MATLAB%20is%20an%20interpreted%20language%2C%20meaning%20that%2C%20as%20soon%20as,be%20executed%20later%20when%20desired.).

I cannot find much info about memory in matlab, but as far as I can tell, memory is managed entirely by the interpreter and inaccessible to the user.

</details>