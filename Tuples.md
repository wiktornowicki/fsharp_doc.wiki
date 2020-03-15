# Tuples

This is one of the situations when explicit typing isn't handy. If anything, it makes things harder. Tuples are allocated data storing multiple values, but aren't arrays. Tuples may store data of different types, so this differs them heavily from arrays. Printing tuples out requires the printfn() function, and is callled out as follows:

```fsharp
let writeTuple(arg0) =
    match arg0 with | (arg1, arg2, arg3 (* pretty much goes up to infinity *)) -> printfn("%a %a %a") arg1 arg2 arg3;
```

Unfortunately, for some reason Console.WriteLine() isn't recognised as a function by Roslyn, so for safety, use printfn().

## Definition

Tuples are, generally speaking, basic collections of values of various data. Unlike arrays, they can store multiple data types, so this could work to your advantage. Technically, function parameters make up a tuple as well.

## Practical use

You may use tuples to return arithmetical average, for that instance.

```fsharp
let avg(a, b, c, d, e, f) =
    let v = a + b + c + d + e + f;
    v / 6; //depending on the amount of arguements

let average:float = avg(7.0, 5.2, 4.3, 6.7, 8.1, 27.3);
```