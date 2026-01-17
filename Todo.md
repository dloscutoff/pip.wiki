Stuff I've written that belongs in a future chapter.

-----

### Lambdas: behind the scenes

Lambda expressions are actually just ordinary expressions that happen to involve functions. Remember, functions are first-class objects in Pip. The `_` used in lambda expressions is a global variable like all the others, initialized to the identity function `{a}`. Similarly, `B` is a global variable initialized to `{b}`.

When Pip evaluates an operator that can be used in lambda expressions, it checks whether one or both of the operands is a function. If so, the result of the operation is another function. So when you write `_+42`, you're actually adding 42 to the identity function; the result is a function that adds 42 to its argument. There's nothing special about `_`; you'd get the same result if you wrote `{a}+42`. ([ATO](https://ato.pxeger.com/run?1=m724ILNgwYKlpSVpuhZL4rVNjCBMqAhMBgA))

Applying a unary operator to a function results in a function that applies that operator to the original function's return expression:

    -_ == -{a} == {-a}

([ATO](https://ato.pxeger.com/run?1=m724ILNgwYKlpSVpuhaLdOMhDCgfJg4A))

Applying a binary operator to a function and a value results in a function that applies that operator to the original function's return expression and that value:

    _+42 == {a}+42 == {a+42}
    'x.B == 'x.{b} == {'x.b}
    {a+1}/2 == {(a+1)/2}

([ATO](https://ato.pxeger.com/run?1=m724ILNgwYKlpSVpuhbLqxO1DWv1jSA8qCBMEgA))

Notice, in the last example, how this construction is not the same as just "moving the operator" inside the curly braces: The function's original expression retains highest precedence. ([ATO](https://ato.pxeger.com/run?1=m724ILNgwYKlpSVpuhY31QM0qhO1DWv1jRRMNbmAHA0gT1PfqBbEBUtB2BDlUF0w3QA))

Applying an operator to two functions results in a function that applies that operator to the original functions' return expressions:

    _+B == {a}+{b} == {a+b}

([ATO](https://ato.pxeger.com/run?1=m724ILNgwYKlpSVpuhaL47WdICyoAEwCAA))

It should be clear now why some operators can't be used in lambda expressions. If I write `_:5`, I'm assigning the value 5 to the variable `_`, the same as if I wrote `f:5` or `x:5`. If I write `P_`, I'm printing the function `{a}`. If you want to use non-lambda-compatible operators in a function, you'll still need the curly-brace form. Similarly, if you need multiple expressions, loops, or if statements, you'll have to use curly braces.

-----

The **map-unpack** operator `MU` applies a function to the items of an iterable, but it unpacks each item (which must be an iterable itself) into separate arguments before passing it to the function. Suppose we have a list of Cartesian coordinate pairs (*x*, *y*), and we want to calculate each point's distance from the origin √(*x*<sup>2</sup> + *y*<sup>2</sup>). If we use `M`, our function will receive each pair as a single argument, `a`, and we'll have to do some indexing to get the values out:

    {RT(a@0**2+a@1**2)}M[[1 0][-4 3][5 12]]

([TIO](https://tio.run/##K8gs@P@/OihEwyFRS8tIO9HBEEhp1vpGRxsqGMRG65ooGMdGmyoYGsXG/v//X7cAAA))

Using `MU`, each pair is unpacked as two separate arguments, `a` and `b`, which we can use directly:

    {RT(a**2+b**2)}MU[[1 0][-4 3][5 12]]

([TIO](https://tio.run/##K8gs@P@/OihEI1FLy0g7CUho1vqGRkcbKhjERuuaKBjHRpsqGBrFxv7//1@3AAA))

I've written this example as a curly-brace function to make it easier to see what the arguments are. We can also write it as a lambda expression; remember that `_` stands for the first argument and `B` for the second:

    RT(_**2+B**2)MU[[1 0][-4 3][5 12]]

([TIO](https://tio.run/##K8gs@P8/KEQjXkvLSNsJSGj6hkZHGyoYxEbrmigYx0abKhgaxcb@//9ftwAA))