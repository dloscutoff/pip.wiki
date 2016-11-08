Welcome to Pip! This introduction will guide you through the basic features of the language.

<sup>This page is currently under construction, so please forgive any sawdust or stray nails sticking out. :)<sup>

# Getting Started

## How to Run Pip

The easiest way to run Pip code is at http://pip.tryitonline.net. Use the Code section for the program, Input for stdin, and Arguments for command-line args. Most of the examples here will come with TIO links.

Try It Online does have some limitations; for example, it force-halts programs that take too long. To run Pip from the command line, get a local copy of the repository and follow the instructions in the [Readme](https://github.com/dloscutoff/pip).

The function `pip` in the `pip.py` file can be used to invoke the interpreter. Called without arguments, it starts an interactive session; given a string, it executes it as Pip code. I find this method particularly useful for running Pip from Idle; conceivably, you could also `import pip` and run Pip code from within a Python program.

## First Programs

Let's start with a classic:

    "Hello, World!"

As you've guessed, this program outputs `Hello, World!`. ([TIO](http://pip.tryitonline.net/#code=IkhlbGxvLCBXb3JsZCEi&input=))

Pip is an imperative programming language. Like C, Python, and JavaScript, a program consists of **statements** that are executed one by one, performing calculations on **expressions**, assigning them to **variables**, and so forth. Any expression by itself counts as a statement, and if a program ends with an expression, it is automatically printed with a trailing newline.

To print an expression that's *not* at the end of the program, use the `P` operator (Print with newline) or the `O` operator (Output without newline).

    O1 P2 3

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

    x:42 Px x/3

Outputs `42`, followed by `14`. ([TIO](http://pip.tryitonline.net/#code=eDo0MiBQeCB4LzM&input=))

`:` can also be combined with any other operator to form a compute-and-assign operator: `x+:3` adds `3` to the value of `x`, `x.:"!"` concatenates `!` to `x`, etc. This works with unary and ternary operators too: `-:x` negates the value of `x`. Pip also has the `++` and `--` operators for increment and decrement, though C programmers should note that these can only be used as prefix operators: `++x` but not `x++`.

Most variables in Pip are preinitialized to helpful values: `i` is `0`, `o` is `1`, `s` is space, `x` is the empty string, etc. As long as you don't overwrite the particular variable that you need, you can use `x` in place of `""`, `s` for `' `, and so forth.

## Data Types

### Scalars

The Scalar type comprises numbers and strings. Any number can be treated as a string in Pip, and any string can be treated as a number. Strings that don't start with a numeric value are treated as `0` in numeric contexts: `1 + "abc"` gives `1`. If you wanted to concatenate instead, use `.` to get `"1abc"`. Use `*` for multiplication but `X` for string repetition.

Any run of decimal digits, optionally containing a decimal point `.` in the middle, is a numeric literal. Any run of non-`"` characters enclosed in `"..."` is a string literal. Any single character preceded by `'` is a single-character string literal.

> Caveat: Decimal numbers must be written with a leading `0`. `.1` would be interpreted as the `.` operator followed by `1`.

    "hi ".123.'!

Outputs `hi 123!`. ([TIO](http://pip.tryitonline.net/#code=ImhpICIuMTIzLich&input=))

### Lists

Any series of expressions enclosed in square braces `[...]` is a List. Lists can contain items of any type, including other Lists.

Items in Lists are not required to have any separator: `[a4'?]` is a List containing the variable `a`, the number `4`, and the character `?`. However, the expression separator `;` is available for clarity or to prevent parsing ambiguities. For instance, `[-1 -2]` is *not* a list containing `-1` and `-2`. The parser interprets the second `-` as a binary operator; therefore, the expression is a list containing the single value `-1-2`, or `-3`. To construct the intended list, use the separator: `[-1; -2]`.

By default, the output format of Lists is to concatenate all items together: `["abc" [123 '!]]` outputs `abc123!`. This behavior can be changed via several command-line flags:

- `-n`: separate with newlines ([TIO](http://pip.tryitonline.net/#code=WyJhYmMiIFsxMjMgJyFdXQ&input=&args=LW4))
- `-s`: separate with spaces ([TIO](http://pip.tryitonline.net/#code=WyJhYmMiIFsxMjMgJyFdXQ&input=&args=LXM))
- `-p`: convert to Pip representation: wraps List in square brackets, separates items with semicolons, and applies `RP` to each item ([TIO](http://pip.tryitonline.net/#code=WyJhYmMiIFsxMjMgJyFdXQ&input=&args=LXA))
- `-l`: separate items of outermost List with newlines, but concatenate all nested Lists ([TIO](http://pip.tryitonline.net/#code=WyJhYmMiIFsxMjMgJyFdXQ&input=&args=LWw))
- `-S`: separate items of outermost List with newlines, but space-separate all nested Lists ([TIO](http://pip.tryitonline.net/#code=WyJhYmMiIFsxMjMgJyFdXQ&input=&args=LVM))
- `-P`: separate items of outermost List with newlines, but repr all items ([TIO](http://pip.tryitonline.net/#code=WyJhYmMiIFsxMjMgJyFdXQ&input=&args=LVA))

### Ranges

### Patterns

### Blocks

### Nil

Nil is a value that does not belong to any other type. Its main use is as the return value of error conditions. For instance, dividing by zero will result in nil. Applying most operations to nil also results in nil.

> Fun fact: Nil generates no output at all when printed. It even suppresses the trailing newline, which *is* printed when outputting an empty string.