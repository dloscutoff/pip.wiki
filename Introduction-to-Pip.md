Welcome to Pip! This introduction will guide you through the basic features of the language.

<sup>This page is currently under construction, so please forgive any sawdust or stray nails sticking out. :)<sup>

# Getting Started

## How to Run Pip

The easiest way to run Pip code is at Try It Online (https://tio.run/#pip). Use the Code section for the program, Input for stdin, and Arguments for command-line args. Most of the examples here will come with TIO links.

Try It Online does have some limitations; for example, it force-halts programs that take too long. To run Pip from the command line, get a local copy of the repository and follow the instructions in the [Readme](https://github.com/dloscutoff/pip).

The function `pip` in the `pip.py` file can be used to invoke the interpreter. Called without arguments, it starts an interactive session; given a string, it executes it as Pip code. I find this method particularly useful for running Pip from Python's Idle editor; conceivably, you could also `import pip` and run Pip code from within a Python program.

## First Programs

Let's start with a classic:

    "Hello, World!"

As you've guessed, this program outputs `Hello, World!`. ([TIO](http://pip.tryitonline.net/#code=IkhlbGxvLCBXb3JsZCEi&input=))

Pip is an imperative programming language. Like C, Python, and JavaScript, a program consists of **statements** that are executed one by one, performing calculations on **expressions**, assigning them to **variables**, and so forth. Any expression by itself counts as a statement, and if a program ends with an expression, it is automatically printed with a trailing newline.

To print an expression that's *not* at the end of the program, use the `P` operator (Print with newline) or the `O` operator (Output without newline).

    O1
    P2
    3

This program outputs `12`, a newline, and then `3` (with a trailing newline). ([TIO](http://pip.tryitonline.net/#code=TzEgUDIgMw&input=))

> Caveat: `P` and `O` are not commands; they are operators that return the value of what they output. This behavior can be very useful, but it means that you should *not* use `P` on an expression that ends your program--unless you want to see it twice. `P3` prints `3` but also evaluates to `3`, which is (redundantly) auto-printed.

Arithmetic works as expected, with infix operators that abide by standard precedence and associativity rules.

    2+5*8

The above program outputs `42`. ([TIO](http://pip.tryitonline.net/#code=Mis1Kjg&input=))

You can always force precedence by parenthesizing an expression: `(2+5)*8` gives `56`.

## Variables

Valid variable names in Pip are any lowercase letter, the underscore, and any one or two uppercase letters that aren't a command or operator. In practice, you'll want to use lowercase letters.

> Caveat: the letters `q` and `r` are reserved for *special variables* that can't be assigned and read like most variables, so don't use them.

Assign values to variables using `:`, the assignment operator.

    x:42
    Px
    x/3

Outputs `42`, followed by `14`. ([TIO](http://pip.tryitonline.net/#code=eDo0MiBQeCB4LzM&input=))

`:` can also be combined with any other operator to form a compute-and-assign operator: `x+:3` adds `3` to the value of `x`, `x*:2` doubles `x`, etc. This works with unary and ternary operators too: `-:x` negates the value of `x`. Pip also has the `++` and `--` operators for increment and decrement, though C programmers should note that these can only be used as prefix operators: `++x`, but **not** `x++`.

Most variables in Pip are preinitialized to useful values: `i` is `0`, `o` is `1`, `s` is space, `x` is the empty string, etc. As long as you don't overwrite the particular variable that you need, you can use `x` in place of `""`, `h` for `100`, and so forth. A full list of [predefined variables](https://github.com/dloscutoff/pip/blob/master/Documentation/Pre-defined%20variables.md) is in the documentation.

### Local variables

The variables `a` through `g` are not preinitialized to constant values:

- `a` through `e` are initialized to the first through fifth command-line arguments (excluding flags).
- `f` is initialized to the main function.
- `g` is initialized to a list of all command-line arguments (excluding flags). Use ar**G**s as a mnemonic.

Because these variables are automatically initialized, most Pip programs prefer to take input from command-line arguments, although reading from stdin is possible.

The above seven are *local variables*: they take on different values inside a function. All other variables are *global variables*, equally accessible everywhere.

### Special variables

The variables `q` and `r` behave differently from other variables.

Each time the variable `q` is referenced, it reads and returns a line of input from stdin. It cannot be assigned to.

Each time the variable `r` is referenced, it returns a random floating-point number between 0 and 1. Assigning to `r` sets the seed for the random number generator.

## Control Flow

Pip has a conditional construct and several looping constructs. As in C and related languages, conditional/loop bodies must be wrapped in curly braces `{}` unless they are a single line of code.

### While and Till loops

    W i<5
     P ++i

Since `i` is preinitialized to `0`, this loop counts from `1` to `5`: note that `i` is incremented before being printed. ([TIO](https://tio.run/nexus/pip#@x@ukGljyqUQoKCtnfn/PwA))

`T` is like `W`, except that the condition is negated: rather than looping *while* the condition is true, it loops *till* the condition becomes true (i.e., as long as the condition is false).

### For loop

    F i "Hello"
     P i

For loops take a loop variable and an iterable value. These are parsed separately: a loop header like `Fi,5` is not `F (i,5)` but rather `F i (,5)`. ([TIO](https://tio.run/nexus/pip#@@@mkKmg5JGak5OvxKUQoJD5/z8A))

### Fixed iterations loop

    L 5 {
     o *: 2
     P o
    }

`L 5` simply loops 5 times. This code prints the first five powers of 2. ([TIO](https://tio.run/nexus/pip#@@@jYKpQzaWQr6BlpWDEpRCgkM9V@/8/AA))

### If-elseif-else

    F i ,10 {
     O i
     I i%6=0
      P " is divisible by six"
     EI i%3=0
      P " is divisible by three but odd"
     EI i%2=0
      P " is even but not divisible by three"
     E
      P " is not divisible by two or three"
    }

([TIO](https://tio.run/nexus/pip#@@@mkKmgY2igUM2l4K@QyaXgqZCpamZrwKWgEKCgpJBZrJCSWZZZnJmUk6qQVKlQnFmhxKXgClJkjFNRSUZRKpBRWqKQn5ICU26ErDy1LDUPrCAvvwSLXpAehGJMNeX5CvlFMKW1//8DAA))

## Data Types

### Scalars

The Scalar type comprises numbers and strings. Any number can be treated as a string in Pip, and any string can be treated as a number. Strings that don't start with a numeric value are treated as `0` in numeric contexts: `1 + "abc"` gives `1`. If you wanted to concatenate instead, use `1 . "abc"` to get `"1abc"`. Use `*` for multiplication but `X` for string repetition.

Any run of decimal digits, optionally containing a decimal point `.` in the middle, is a numeric literal. Any run of non-`"` characters enclosed in `"..."` is a string literal. Any one character preceded by `'` is a single-character string literal.

> Caveat: Digits are required before and after a decimal point: `.1` would be interpreted not as `0.1` but as the `.` operator followed by `1`.

    "hi".s.123.'!

Outputs `hi 123!`. ([TIO](https://tio.run/nexus/pip#@6@UkamkV6xnaGSsp674/z8A))

### Lists

Any series of expressions enclosed in square braces `[...]` is a List. Lists can contain items of any type, including other Lists.

Items in Lists are not required to have any separator: `[a4'?]` is a List containing the variable `a`, the number `4`, and the single-character string `?`. However, the expression separator `;` is available for clarity or to prevent parsing ambiguities. For instance, `[-1 -2]` is *not* a list containing `-1` and `-2`. The parser interprets the second `-` as a binary operator; therefore, the expression is a list containing the single value `-1-2`, or `-3`. To construct the intended list, use the separator: `[-1; -2]`.

By default, the output format of Lists is to concatenate all items together: `["abc" [123 '!]]` outputs `abc123!`. This behavior can be changed via several command-line flags:

- `-n`: separate with newlines ([TIO](http://pip.tryitonline.net/#code=WyJhYmMiIFsxMjMgJyFdXQ&input=&args=LW4))
- `-s`: separate with spaces ([TIO](http://pip.tryitonline.net/#code=WyJhYmMiIFsxMjMgJyFdXQ&input=&args=LXM))
- `-p`: repr: wraps List in square brackets, separates items with semicolons, and takes the repr of each item ([TIO](http://pip.tryitonline.net/#code=WyJhYmMiIFsxMjMgJyFdXQ&input=&args=LXA))
- `-l`: separate items of outermost List with newlines, but concatenate all nested Lists ([TIO](http://pip.tryitonline.net/#code=WyJhYmMiIFsxMjMgJyFdXQ&input=&args=LWw))
- `-S`: separate items of outermost List with newlines, but space-separate all nested Lists ([TIO](http://pip.tryitonline.net/#code=WyJhYmMiIFsxMjMgJyFdXQ&input=&args=LVM))
- `-P`: separate items of outermost List with newlines, but take the repr of each item ([TIO](http://pip.tryitonline.net/#code=WyJhYmMiIFsxMjMgJyFdXQ&input=&args=LVA))

The `-p` and `-P` flags involve taking the repr of values, a concept that will be familiar to Python programmers. The repr of a value is a string which, when evaluated as Pip code, would evaluate to that value. (The `RP` operator takes the repr of values as well.)

- The repr of a Scalar that happens to be a valid numeric literal (`42`, `3.14`) is itself.
- The repr of any other Scalar is the value wrapped in double quotes: `"abc123"`.
- The repr of a List, as mentioned above, is the reprs of all its items, separated by semicolons and wrapped in square brackets: `["abc";4;"?"]`.

### Ranges

The easiest (though oversimplified) way to think of a Range is as a lazy list of consecutive integers. Ranges are created using the range operator `,` (which includes the lower bound but not the upper bound) or the inclusive range operator `\,` (which includes both bounds).

    1,4

Outputs (concatenated together by default) `123`. ([TIO](https://tio.run/nexus/pip#@2@oY/L/PwA))

So far, it would appear that there is no difference between `1,4` and `[1;2;3]`. However, infinite ranges can also be created by specifying nil (see below) as the upper bound: `1,()`. Ranges can also be used in string slicing, in which case the "bounds" may be negative numbers representing indices counted from the end of the string.

The unary form of the `,` operator creates a range starting from `0` (`,5` is essentially interchangeable with `0,5`). The unary form of `\,` creates a range starting from `1` (`\,5 == 1\,5 == 1,6`).

The repr of a range is its lower and upper bounds, comma-separated and wrapped in parentheses: `(1,4)`.

### Patterns

A Pattern represents a regular expression match or replacement. It is delimited with `` ` `` (backticks); any backticks in the Pattern can be escaped with `\`. Patterns sometimes behave like Scalars, but can't always be used in the same ways. If you concatenate a Pattern and a Scalar, the result will be a Pattern.

The repr of a Pattern is the value wrapped in backticks (`` `\w+` ``).

More on Patterns later on when we discuss regex operations.

### Blocks

A Block is a chunk of code that can be treated as a value. 95% of the time, a Block is treated as a function. Blocks can be defined by wrapping a series of statements in curly braces `{...}`; a subset of functions can be defined via expressions involving `_` (more on that later).

The repr of a Block *ought* to be its statements, semicolon-separated and wrapped in curly braces, but this has not been implemented yet.

### Nil

Nil is a value that does not belong to any other type. Its main use is as the return value of error conditions. For instance, dividing by zero will result in nil. Applying most operations to nil also results in nil.

> Fun fact: Nil generates no output at all when printed. It even suppresses the trailing newline, which *is* printed when outputting an empty string.

To obtain nil, use an empty pair of parentheses: `()`. This is the repr of nil. The `u` variable is also preinitialized to nil.