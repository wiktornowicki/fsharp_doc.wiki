# Operators

Of course, as a purely mathematical-functional language, and generally computer code, F# features operators. Although, they're more resemblent of functionality in C/C#, rather than Java or VB .NET.

## Basic operators

The most common operators are as follows: + (addition), - (substraction), * (multiplication), / (division), % (modulus), ** (powering).

Of course, these are used for standard arithmetical calculations. We have some more complex operators.

## Comparison operators

These operators are used in **if** (x) **then**/**else** and **while** (x) instructions. The **for** loop runs on different rules in F#.

For comparison, we use the following: = (equals), < (lesser than), > (greater than), <> (not equals), >= (greater than or equal to), <= (lesser than or equal to).

## Boolean operators

These operators are used for conditions of quite a few instructions, and are pretty much the same as in C/C++/C#, with one exception: && (and), || (or), not (!).

F# does not use the ! operator as a denial of specified condition, but much more like Visual Basic .NET, it features quite a bit of text operators.

## Binary operators

F# features bit-shift operators as well. Although I haven't yet been in a situation which would require these, it's good to know the usage of these just in case (all of them will be clarified below): &&& (binary AND), ||| (binary OR), ^^^ (binary XOR), ~~~ (binary complement), <<< (binary left shift), >>> (binary right shift).

### Explanation

Let's assume the following:

> let x = 200;

> let y = 250;

With these two values, it would make sense to convert the values to binary, so you can see what is going on.

> x = 1100 1000

> y = 1111 1010

The following picture shows the code (left panel) and the returned values (right) in given order:

![the example code](https://raw.githubusercontent.com/wiktornowicki/fsharp_doc/master/code.png)

The **<<<** operator adds _n_ blank bits to the stored data, depending by the entered value after the operator, while the **>>>** operator substracts _n_ last bits from the data. The **~~~** operator uses the formula below:

> n = 0 - n - 1

The **^^^** operator, aka XOR (exclusive or) takes 2 pairs of corresponding bits and switches them. So, if we have a 0101
and 0011, the result is 0110.