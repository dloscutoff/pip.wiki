Now that we've got the basics down, here's a run-through of the core syntax of Pip.

Pip is an imperative programming language. Like C, Python, and JavaScript, a program consists of **statements** that are executed one by one, performing calculations on **expressions**, assigning them to **variables**, and so forth. Any expression by itself counts as a statement, and if a program ends with an expression, it is automatically printed with a trailing newline.

### Explicit output

To print an expression that's *not* at the end of the program, use the `P` operator (Print with newline) or the `O` operator (Output without newline).

    O1
    P2
    3

This program outputs `12`, a newline, and then `3` (with a trailing newline). ([TIO](http://pip.tryitonline.net/#code=TzEgUDIgMw&input=))

> Caveat: `P` and `O` are not commands; they are operators that return the value of what they output. This behavior can be very useful, but it means that you should *not* use `P` on an expression that ends your program--unless you want to see it twice. `P3` prints `3` but also evaluates to `3`, which is (redundantly) auto-printed.

## Variables

Valid variable names in Pip are any lowercase letter, the underscore, and any one or two uppercase letters that aren't a command or operator. In practice, you'll want to use lowercase letters.

> Caveat: the letters `q` and `r` are reserved for *special variables* that can't be assigned and read like most variables, so don't use them.

Assign values to variables using `:`, the assignment operator.

    x:42
    Px
    x/3

Outputs `42`, followed by `14`. ([TIO](http://pip.tryitonline.net/#code=eDo0MiBQeCB4LzM&input=))

`:` can also be combined with any other operator to form a compute-and-assign operator: `x+:3` adds `3` to the value of `x`, `x*:2` doubles `x`, etc. This works with unary and ternary operators too: `-:x` negates the value of `x`. Pip also has the `++` and `--` operators for increment and decrement, though C programmers should note that these can only be used as prefix operators: `++x`, but **not** `x++`.

Most variables in Pip are preinitialized to useful values: `i` is `0`, `o` is `1`, `s` is space, `x` is the empty string, etc. As long as you don't overwrite the particular variable that you need, you can use `x` in place of `""`, `h` for `100`, and so forth. The docs give a full list of [variables](https://dloscutoff.github.io/pipdoc/vars) and their preinitialized values.

### Local variables

The variables `a` through `g` are not preinitialized to constant values:

- `a` through `e` are initialized to the first through fifth command-line arguments (excluding flags).
- `f` is initialized to the main function.
- `g` is initialized to a list of all command-line arguments (excluding flags). Use ar**G**s as a mnemonic.

Because these variables are automatically initialized, most Pip programs prefer to take input from command-line arguments.

If you insist on taking input from STDIN, use the `-r` flag to assign `g` to the list of lines in the input, and `a` through `e` to their corresponding lines.

The above seven are *local variables*: they take on different values inside a function. All other variables are *global variables*, equally accessible everywhere. If you need to use a letter that is already preinitialized as a global, the `WG` command will be very helpful with resetting them.

### Special variables

The variables `q` and `r` behave differently from other variables.

Each time the variable `q` is referenced, it reads and returns a line of input from stdin. It cannot be assigned to.

Each time the variable `r` is referenced, it returns a random floating-point number between 0 and 1. Assigning to `r` sets the seed for the random number generator.

## Control flow

Pip has a conditional construct and several looping constructs. As in C and related languages, conditional/loop bodies must be wrapped in curly braces `{}` unless they are a single line of code.

### While and Till loops

    W i<5
     P ++i

Since `i` is preinitialized to `0`, this loop counts from `1` to `5`: note that `i` is incremented before being printed. ([TIO](https://tio.run/nexus/pip#@x@ukGljyqUQoKCtnfn/PwA))

`T` is like `W`, except that the condition is negated: rather than looping *while* the condition is true, it loops *till* the condition becomes true (i.e., as long as the condition is false).

### For loop

    F i "Hello"
     P i

For loops take a loop variable and an iterable value. In this case, we are using a range. These are parsed separately: a loop header like `Fi,5` is not `F (i,5)` but rather `F (i (,5))<statements>`. ([TIO](https://tio.run/nexus/pip#@@@mkKmg5JGak5OvxKUQoJD5/z8A))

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

## Data types

### Scalars

The Scalar type comprises numbers and strings. Any number can be treated as a string in Pip, and any string can be treated as a number. Strings that don't start with a numeric value are treated as `0` in numeric contexts: `1 + "abc"` gives `1`. If you wanted to concatenate instead, use `1 . "abc"` to get `"1abc"`. Use `*` for multiplication but `X` for string(and number) repetition. Pip is flexible in those cases.([TIO](https://tio.run/##K8gs@P/fMMLQ4P9/AA))

Any run of decimal digits, optionally containing a decimal point `.` in the middle, is a numeric literal. Any run of non-`"` characters enclosed in `"..."` is a string literal. Double quotes cannot be escaped in a string literal. Instead, you can use a list, or `C34`(Conversion from ASCII) if needed. `PA@2` is another longer alternative, but why would you do that in a golfing language?

Any one character preceded by `'` is a single-character string literal.

> Caveat: Digits are required before and after a decimal point: `.1` would be interpreted not as `0.1` but as the `.` operator followed by `1`.

    "hi".s.123.'!

Outputs `hi 123!`.(s represents the space character, till you assign it.) ([TIO](https://tio.run/nexus/pip#@6@UkamkV6xnaGSsp674/z8A))

The empty string `""` and `0` (or any other representation of `0` such as `0.0`) are treated as false in boolean contexts (such as the condition of a while or if block). All other Scalars are treated as true.

### Lists

Any series of expressions enclosed in square braces `[...]` is a List. Lists can contain items of any type, including other Lists.

Items in Lists are not required to have any separator: `[a4'?]` is a List containing the variable `a`, the number `4`, and the single-character string `?`. However, the expression separator `;` is available for clarity or to prevent parsing ambiguities. For instance, `[-1 -2]` is *not* a list containing `-1` and `-2`. The parser interprets the second `-` as a binary operator; therefore, the expression is a list containing the single value `-1-2`, or `-3`. To construct the intended list, use the separator: `[-1; -2]`.

By default, the output format of Lists is to concatenate all items together: `["abc" [123 '!]]` outputs `abc123!`. This behavior can be changed via several command-line flags:

- `-n`: separate with newlines ([TIO](http://pip.tryitonline.net/#code=WyJhYmMiIFsxMjMgJyFdXQ&input=&args=LW4))
- `-s`: separate with spaces ([TIO](http://pip.tryitonline.net/#code=WyJhYmMiIFsxMjMgJyFdXQ&input=&args=LXM))
- `-p`: repr: wrap List in square brackets, separate items with semicolons, and take the repr of each item ([TIO](http://pip.tryitonline.net/#code=WyJhYmMiIFsxMjMgJyFdXQ&input=&args=LXA))
- `-l`: separate items of outermost List with newlines, but concatenate all nested Lists ([TIO](http://pip.tryitonline.net/#code=WyJhYmMiIFsxMjMgJyFdXQ&input=&args=LWw))
- `-S`: separate items of outermost List with newlines, but space-separate all nested Lists ([TIO](http://pip.tryitonline.net/#code=WyJhYmMiIFsxMjMgJyFdXQ&input=&args=LVM))
- `-P`: separate items of outermost List with newlines, but take the repr of each item ([TIO](http://pip.tryitonline.net/#code=WyJhYmMiIFsxMjMgJyFdXQ&input=&args=LVA))

The `-p` and `-P` flags involve taking the repr of values, a concept that will be familiar to Python programmers. The repr of a value is a string which, when evaluated as Pip code, would evaluate to that value. (The `RP` operator takes the repr of values as well.)

- The repr of a Scalar that happens to be a valid numeric literal (`42`, `3.14`) is itself.
- The repr of any other Scalar is the value wrapped in double quotes: `"abc123"`.
- The repr of a List, as mentioned above, is the reprs of all its items, separated by semicolons and wrapped in square brackets: `["abc";4;"?"]`.
- The (oddly specific) global variable `k` can be used to join list items with a comma and space:
`[1 2 3]Jk → 1, 2, 3`

The empty List `[]` is treated as false in boolean contexts; all other Lists are treated as true.

### Ranges

The easiest (though oversimplified) way to think of a Range is as a lazy list of consecutive integers. Ranges are created using the range operator `,` (which includes the lower bound but not the upper bound) or the inclusive range operator `\,` (which includes both bounds).

    1,4

Outputs (concatenated together by default) `123`. ([TIO](https://tio.run/nexus/pip#@2@oY/L/PwA))

So far, it would appear that there is no difference between `1,4` and `[1;2;3]`. However, infinite ranges can also be created by specifying nil (see below) as the upper bound: `1,()`. Ranges can also be used in string slicing, in which case the "bounds" may be negative numbers representing indices counted from the end of the string.

The unary form of the `,` operator creates a range starting from `0` (`,5` is essentially interchangeable with `0,5`). The unary form of `\,` creates a range starting from `1` (`\,5 == 1\,5 == 1,6`).

The repr of a range is its lower and upper bounds, comma-separated and wrapped in parentheses: `(1,4)`.

All Ranges are treated as true in boolean contexts.

### Patterns

A Pattern represents a regular expression match or replacement. It is delimited with `` ` `` (backticks); any backticks or regex reserved characters in the Pattern can be escaped with `\`. Patterns sometimes behave like Scalars, but can't always be used in the same ways. If you concatenate a Pattern and a Scalar, the result will be a Pattern.

The repr of a Pattern is the value wrapped in backticks (`` `\w+` ``).

More on Patterns later on when we discuss regex operations.

The empty Pattern ``` `` ``` is treated as false in boolean contexts; all other Patterns are treated as true.

### Blocks

A Block is a chunk of code that can be treated as a value. 95% of the time, a Block is treated as a function. Blocks can be defined by wrapping a series of statements in curly braces `{...}`; a subset of functions can be defined via expressions involving `_` (more on that later).

The repr of a Block *ought* to be its statements, semicolon-separated and wrapped in curly braces, but this has not been implemented yet.

All Blocks are treated as true in boolean contexts.

### Nil

Nil is a value that does not belong to any other type. Its main use is as the return value of error conditions. For instance, dividing by zero will result in nil. Applying most operations to nil also results in nil.

> Fun fact: Nil generates no output at all when printed. It even suppresses the trailing newline, which *is* printed when outputting an empty string.

To obtain nil, use an empty pair of parentheses: `()`. This is the repr of nil. The `u` variable is also preinitialized to nil.

Nil is treated as false in boolean contexts.

### Comments

Comments are very valuable in golfing languages because they let you read your code much easier. Then you can carefully modify your program iteratively to get it down to a low byte-count(see the section below).  

In Pip, there are two types.

You can use a semicolon:

`P "Hello World!"  ; <Insert Comment Here>`

Or two spaces:

`P "Hello World!"  <Insert Comment Here>`

Remember that due to the two space comment rule, **you cannot have more than two spaces between any two statements in your code.** This causes unexpected problems and just general confusion. For example,

`Fi,10  Pi` will generate an error because the interpreter sees no block to execute for the For loop. Just change it to 1 space, and you'll be good to go.([TIO](https://tio.run/##K8gs@P/fLVPH0EBBISDz/38A))

## Example challenge

We know enough Pip now to solve a reasonably complex code-golf challenge: [the Collatz sequence](https://codegolf.stackexchange.com/questions/12177/collatz-conjecture-oeis-a006577).

### Challenge description

Consider a function that takes a positive integer *n*:

- If *n* is even, return *n*/2
- If *n* is odd, return 3*n*+1

Now iterate this function, applying it over and over to its own results:

3 -> 10 -> 5 -> 16 -> 8 -> 4 -> 2 -> 1 -> 4 -> 2 -> 1 -> ...

Some inputs bounce around more than others, but all of them eventually seem to converge to this 4/2/1 cycle. I say "seem to" because no proof has yet been found: the [Collatz conjecture](https://en.wikipedia.org/wiki/Collatz_conjecture) is a famous unsolved problem in mathematics.

Solving mathematical conjectures is, sadly, not something Pip is able to do. But we can write a program that takes an initial number *n* and outputs how many iterations it takes for *n* to reach 1.

Input | Output
------|-------
1     | 0
2     | 1
3     | 7
4     | 2
5     | 5
9     | 19
10    | 6
27    | 111

### Solving the challenge

Our approach:

- Get a number from input
- Loop until the number equals 1:
  - Increment a counter
  - Perform one iteration of the 3*n*+1 function on the number
- Output the counter

We have a couple ways of getting a number from input. We could use `q` to read a line of stdin and assign that to a variable. Or, we could take input via command-line argument, in which case it's available in `a` without any further work needed. Let's use that method. Because the input is a Scalar, we can treat it as a number without having to do any conversion.

We'll need to use another variable as a counter. If we choose `i`, we have the added advantage that its initial value is `0`, so we don't need to initialize it.

Using `a` as the input number and `i` as the counter, we can implement our algorithm directly:

    T a=1 {       Loop until a is 1:
      ++i          Increment i
      I a%2=0      If a mod 2 is 0 (a is even):
        a: a/2      Assign a/2 back to a
      E            Else:
        a: 3*a+1    Assign 3*a+1 back to a
    }
    i             Ending the program with the expression i autoprints the value of i

([TIO](https://tio.run/##K8gs@P8/RCHR1lChmktBQVs7E0h6KiSqGtkaAFkKColWCon6RkCmK4xrrJWobchVy5X5//9/SwA))

### Golfing the solution

The first thing we can do is remove all the spaces and newlines:

    Ta=1{++iIa%2=0a:a/2Ea:3*a+1}i

This gets us to **29 bytes**. Pretty good, but we can do better. ([TIO](https://tio.run/##K8gs@P8/JNHWsFpbO9MzUdXI1iDRKlHfyDXRylgrUduwNvP///@WAA))

The condition `a%2=0` is longer than it needs to be. Since `a%2` is 0 (falsey) when `a` is even and 1 (truthy) when `a` is odd, we can use it as the condition directly. We'll have to switch the if and the else branch around, since odd is now the truthy case instead of even.

    Ta=1{++iIa%2a:3*a+1Ea:a/2}i

**27 bytes**. ([TIO](https://tio.run/##K8gs@P8/JNHWsFpbO9MzUdUo0cpYK1Hb0DXRKlHfqDbz////lgA))

Instead of using the if-then-else statement, it's usually shorter to use the ternary conditional operator `?`. It works just like the `? :` operator in C-like languages, except that there is no need for a separator between the second and third arguments. (If the lack of a separator would result in parsing ambiguities, use `;`.) Here, the `?` operator allows us to write `a:` only once.

    Ta=1{++ia:a%2?3*a+1a/2}i

**24 bytes**. ([TIO](https://tio.run/##K8gs@P8/JNHWsFpbOzPRKlHVyN5YK1HbMFHfqDbz////lgA))

Finally, it would be nice if we could get rid of the curly braces around the loop body. If we can combine the two statements there, or if we can move one of them into the loop condition expression, the body would be only one statement and we wouldn't need curly braces. Let's try to move the `++i` increment into the condition expression.

To combine conditionals, we'll use the short-circuiting logic operators `&` (equivalent to `&&` in C-like languages, or `and` in Python) and `|` (`||` in C-like languages, `or` in Python). We want to create an expression that involves both the actual loop test and `++i`, in a way that `++i` doesn't affect the truthiness of the condition. We also want `++i` to be evaluated only if the condition is true; otherwise, it would get incremented an extra time. To do so, we'll have to change our loop to a while loop and our condition to `a>1`. Then we can write `a>1&++i`. This expression always has the same truthiness as `a>1`, because `++i` will always be truthy: the first time it is evaluated, `i` is incremented to 1, and every time thereafter it is a larger positive number.

    Wa>1&++ia:a%2?3*a+1a/2i

**23 bytes**. ([TIO](https://tio.run/##K8gs@P8/PNHOUE1bOzPRKlHVyN5YK1HbMFHfKPP///@WAA))