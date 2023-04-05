<details>

  <summary>Syntax & Semantics</summary>

  ## Syntax & Semantics
  
  ### Code Structure
Racket is wildly different from the other languages covered so far in this course, in many ways. Syntactically, aside from the special characters  `( ) [ ] { } " , ' ` ; # | \` as well as number constants, almost every sequence of characters is treated as an identifier. An identifier is used in conjunction with the word define and an expression (and optionally some other identifiers as parameters) to bind that identifier to the expression. Ex: `(define (name arg1 arg2 ... argN) expression)`. From there on, the identifier, along with it's args if defined with some, will act like an alias for the expression it was defined with. Depending on the expression used, this can act as a constant or a function call.  
Racket code is very simple, consisting almost entirely of parentheses and identifiers. For this reason, there's not nearly as much to describe as in other languages so this section will be quite a bit shorter than for the other languages.

  ### Data Structures  
[Lists](https://docs.racket-lang.org/reference/pairs.html) are defined with `'(list contents)`, or one of the several list-building functions provided by racket.

  ### Loops/Conditionals
Racket handles loops and conditionals much differently from other languages.

**CONDITIONALS:**  
The if conditional in racket follows this format: `(if (cond. expression) (true expression) (false expression))`, where if cond. expression returns true, then true expression will be executed. otherwise, false expression gets executed.

**LOOPS:**  
Because of the de-emphasization of iteration in racket, loops are also de-emphasized. While loops remain unimplemented without importing a library, and for loops exist as a executable identifier, rather than a keyword.  
[For loops](https://docs.racket-lang.org/guide/for.html) follow the format: `(for ([sequence expr]) (body expr))`, where `body expr` will be executed once per item in the sequence returned by `sequence expr`.  

  ### Comments
Racket uses `;` to signify comments, and has no built-in support for multi-line comments. 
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

Matlab has little boilerplate, so it can be used very easily to script mathematical and statistical problems, with the added benefit of easy graph and chart creation to display the results.

Matlab is interpreted when run from the editor, with code being executed on the fly. This works very well with it's use as a scripting language. There exists a compiler provided by mathworks that lets users compile their programs though. Info on matlab interpreter/compiler [here](https://www.cdslab.org/matlab/notes/preliminary-foundations/matlab-for-beginners/index.html#:~:text=MATLAB%20is%20an%20interpreted%20language%2C%20meaning%20that%2C%20as%20soon%20as,be%20executed%20later%20when%20desired.).

[Memory allocation](https://docs.racket-lang.org/inside/im_memoryalloc.html) is managed automatically with malloc by a garbage collector, but the user can control it manually with the scheme-malloc set of functions.

</details>