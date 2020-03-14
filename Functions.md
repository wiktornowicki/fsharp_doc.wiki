# Functions

A function is a set of instructions used in your code. Generally speaking, it's difficult to create a program without any functions. In F#, functions have an interesting structure. You pretty much define them like variables, except for you don't use types. Keep in mind: the last expression in a function is what is returned. The **return** keyword is not obligatory, as it's only used for computing specific expressions. Instead, for a return code, we just enter a value in the last line of a function. For example, a function should look like this (using pseudo-code):

```
let function(arg:'T) =
    //code
    0;
```

And, technically speaking, a function would actually look like this:

```fsharp
let function(arg) =
    printfn("{0}", arg);
```

Keep in mind, this is just a general structure formula.