# Functional Programming in Pip

Although Pip is an imperative language, it also borrows some ideas from functional programming. Functions in Pip are first-class objects; they can be assigned to variables, used in expressions, and placed in lists. Pip has a set of operators that apply functions in various ways; often, such a functional approach to a problem is more concise than the equivalent imperative approach.

## Defining and Calling Functions

A function can be defined by enclosing any number of statements in curly braces. For example, `{Fi,5Pi"abc"}` is a function that prints the numbers 0 through 4 and returns the string `"abc"` every time it is called. Functions in Pip are anonymous, although they can be assigned to a variable if need be.

A function that ends with an expression returns that expression. If it does not end with an expression (for instance, if the last statement in the function is a loop or an if statement), the function returns nil.

Inside a function, the local variables `a` through `g` are set as follows:

- `a` through `e` are set to the first through fifth arguments of the function.
- `f` is set to the function itself.
- `g` is set to a list of all the function's arguments. Use ar**G**s as a mnemonic.

All functions in Pip are variadic: they can take any number of arguments, including zero. To find out how many arguments were passed, use `#g` to get the length of the argument list. If fewer than five arguments are provided, the variables in `a` through `e` that don't correspond to an argument are set to nil.

All variables other than `a` through `g` (global variables and special variables) work exactly the same inside functions as outside them.

To call a function, enclose it and its arguments in parentheses, separating them with semicolons as needed:

    ({a+b+1}51;-10)

The function `{a+b+1}` adds its two arguments and adds 1 to the total. With arguments `51` and `-10`, it returns a result of `42`. Because the function call is the final expression in the program, this value is autoprinted. ([TIO](https://tio.run/##K8gs@P9fozpRO0nbsNbU0FrX0EDz/38A))

> Note: Because functions are variadic, you can pass as many arguments as you like to this function. However, since the function only uses `a` and `b`, any arguments after the first two are simply ignored. ([TIO](https://tio.run/##K8gs@P9fozpRO0nbsNbU0FrX0KBMKTEpWSkhplw7QfP/fwA))

The function-call syntax `(func args)` is borrowed from Lisp. While it may be less intuitive at first for programmers of C-like languages, it removes potential ambiguities from parsing. Since separators are not required between consecutive expressions in Pip, an expression like `f(x)` could represent the value `f` followed by the value `x`. `(fx)`, on the other hand, cannot represent anything but a function call.

### Recursion

Because the local variable `f` is set to the current function, calling `f` inside a function results in recursion. For example, here's a function that computes the [factorial](https://en.wikipedia.org/wiki/Factorial) of its argument:

    {a?a*(fa-1)1}

([TIO](https://tio.run/##K8gs@P9fozrRPlFLIy1R11DTsNZU8/9/AA))

Here we also meet the ternary conditional operator `?`. It works just like the `? :` operator in C-like languages, except that there is no need for a separator between the second and third arguments. (If the lack of a separator would result in parsing ambiguities, use `;`.)

In practice, recursion is rarely useful. The current implementation of Pip is not optimized for recursion, to put it lightly: there is no tail-call optimization, and it takes less than 200 recursive calls in Pip to exceed Python's maximum recursion depth. ([TIO](https://tio.run/##K8gs@P9fozrR1sDeUCMtUddQUyux1tDAQPP/fwA)) More importantly, recursion is not very golfy! The somewhat lengthy function-call syntax and the need to distinguish between base and recursive cases usually means another approach will be shorter.

### The main program is a function too

You may have noticed some similarities between functions and the main program (setting the values of local variables, returning the last expression). That's because the main program is also a function. When a Pip program is run, the command-line arguments are treated as the arguments of the main function, and whatever the function returns is printed.

> Fun fact: This is why a program that doesn't end in an expression doesn't produce any output (except whatever may have been explicitly printed earlier). The main function returns nil, which *does* get printed--but as you'll recall, printing nil outputs nothing and suppresses the trailing newline.

Since the main program is a function, we can call it recursively. Here's the factorial function from above, as a full program this time:

    a?a*(fa-1)1

([TIO](https://tio.run/##K8gs@P8/0T5RSyMtUddQ0/D///@mAA))

But to drive home the point about recursion not being the shortest way to do things, here's an iterative solution:

    Fi\,ao*:io

This is one byte shorter, taking advantage of the preinitialized variable `o == 1`. ([TIO](https://tio.run/##K8gs@P/fLTNGJzFfyyoz/////6YA))

So main-program recursion is not a strategy you'll employ often. But it's still a nice [trick](https://codegolf.stackexchange.com/a/63173/16766) to keep in the back of your toolbox.

## Lambda expressions

So far, we've seen how to define a function using curly braces.

**Problem #1:** This syntax is not very golfy. If I want to define a function that adds 42 to its argument, I end up spending 33% of my six bytes on curly braces: `{a+42}`. A shorter syntax would be better.

**Problem #2:** Suppose I want to write a function that adds together its argument and the first argument of the main program. In the main program, I can access the first command-line argument as `a`. But inside a function, `a` is the function argument: the function's local variable "shadows" the outer value of `a`. The only way to access the program's argument from inside a function is to first assign it to a global variable. That costs bytes.

Enter *lambda expressions*:

    _+42

The function `_+42` is exactly equivalent to `{a+42}`, but two bytes shorter. ([TIO](https://tio.run/##K8gs@P9fI17bxEjBVPP/fwA))

    _+a

The function `_+a` adds its argument to the program's first command-line argument. `a` still has its top-level value because it's not inside curly braces. ([TIO](https://tio.run/##K8gs@P9fI147UcFU8////4YGAA))

### Lambdas: the simple explanation

To write a lambda expression, proceed as if you were writing a single-expression function, but use `_` for the first argument (in place of `a`) and `B` for the second argument (in place of `b`). Then simply leave off the curly braces. Local variables evaluate to whatever value they have in the surrounding scope.

Not all operators can be used in a lambda expression, but many can. Here's a function that checks whether the maximum element of a list is greater than the length of the list:

    MX_>#_

([TIO](https://tio.run/##K8gs@P/fTSFHITraRMFYwTRWIdpIwQhIGioYKBjGxipUcyn4KwQF5ICoYi6FAAUN34h4O@V4hRxNrtr//wE))

The [precedence table](https://github.com/dloscutoff/pip/blob/master/Documentation/Precedence%20table.md) has a column that indicates whether each operator can be used in a lambda expression. In general, the only ones that can't are 1) operators that typically take functions as arguments and 2) very low-precedence operators like logic, assignment, and output operators.

### Lambdas: behind the scenes

Lambda expressions are actually just ordinary expressions that happen to involve functions. Remember, functions are first-class objects in Pip. The `_` used in lambda expressions is a global variable like all the others, initialized to the identity function `{a}`. Similarly, `B` is a global variable initialized to `{b}`.

When Pip evaluates an operator that can be used in lambda expressions, it checks whether one or both of the operands is a function. If so, the result of the operation is another function. So when you write `_+42`, you're actually adding 42 to the identity function; the result is a function that adds 42 to its argument. There's nothing special about `_`; you'd get the same result if you wrote `{a}+42`. You could even write `f+42` and get a function that adds 42 to the result of a recursive call.

Applying a unary operator to a function results in a function that applies that operator to the original function's return expression:

    -_ == -{a} == {-a}

Applying a binary operator to a function and a value results in a function that applies that operator to the original function's return expression and that value:

    _+42 == {a}+42 == {a+42}
    'x.B == 'x.{b} == {'x.b}
    {a+1}/2 == {(a+1)/2}

Notice, in the last example, how this construction is not the same as just "moving the operator" inside the curly braces: The function's original expression retains highest precedence. ([TIO](https://tio.run/##K8gs@P8/QKM6UduwVt9IwVSTC8jRAPI09Y1qQVywFIT9/z8A))

Applying an operator to two functions results in a function that applies that operator to the original functions' return expressions:

    _+B == {a}+{b} == {a+b}

It should be clear now why some operators can't be used in lambda expressions. If I write `_:5`, I'm assigning the value 5 to the variable `_`, the same as if I wrote `f:5` or `x:5`. So to use these operators in a function, you'll still need the curly-brace form. Similarly, if you need loops or if statements, you'll have to use curly braces.

## Operators for Functional Programming

I mentioned above that some operators take functions as their arguments. These operators--map, filter, and a few others--are the main reason to use functions in Pip. Using a map operator with a lambda expression and a list-formatting flag is usually shorter than the equivalent for loop. For example, if we want to print each character in an input string followed by its character code:

    FxaPx.s.Ax
    _.s.A_Ma

The second program needs the `-l` or `-n` flag to give the same newline-separated output as the first, but it is two bytes shorter. ([TIO 1](https://tio.run/##K8gs@P/frSIxoEKvWM@x4v///x6pOTn5Ogrh@UU5KYoA); [TIO 2](https://tio.run/##K8gs@P8/Xq9YzzHeN/H///@6Of89UnNy8nUUwvOLclIUAQ))

*More on functional programming in Pip coming up!*