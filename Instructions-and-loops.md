# Instructions

Of course, you may want the program to do something if a specific requirement is met. Of course, the good ol' if is here, and once again, it's more resemblent of Visual Basic .NET, rather than C#:

```fsharp
if (args) then
    //code
elif (args) then
    //elif = short for else if, else if is deprecated
    //code
else
    //code
```

Braces are used for value output when using printfn, rather than being used for storing definitions.

## Loops

Loops also go under the definition of instruction words in programming, so here are a few example loops that you're definitely familiar with:

```fsharp
    while (args) do
        //code
    for n in (0 .. arrayName.Length - 1) do
        //code
```

The **while** loop is used for repeating a specific set of instructions for as long as the given arguements are false, so if we were to do:

> while (true || false) do

the loop would never end, unless we killed the debugger. However, if we have a specific setup, for example:

```fsharp
let mutable n = -30;

while (n < 1000) do
    n <- n + 1;
```

the loop would end once n would be equal to 1000.

The **for** loop is incredibly useful for arrays. Keep in mind, arguements of the **for** loop can only be enumerable data, so arrays and such are perfectly fine, but you cannot do your beloved:

```javascript
for (var n = 0; n < arg; n++)
{
    //code
}
```

because it's not an enumeration. However, for example, if you let the program assume that _n_ is equal to every element of an array, so:

```fsharp
for n:int in arrayID do
    //code
```

_n_ would be identified as every element of the array and the loop would be repeated for as long arrayID.Length lasts. The second scenario is very much like **_n_++**, because you let _n_ into a specific range of values:

```fsharp
for n:int in (0 .. arrayID.Length - 1) do
    //code
```

So, _n_ goes in range of **_n_ = 0; _n_ < arg**, but it is written using a different formula, as the **for** loop creates a virtual array ranging between 0 and the length of array after substracting 1.

The very same code can be written in these two ways:

```fsharp
for (n:int = 0 to (arrayID.Length - 1)) do
    //code

for (n:int = (arrayID.Length - 1) downto 0) do
    //code
```

These methods are definitely more resemblent of other languages, and therefore you may be more comfortable with them. However, I'd recommend using the second **for** method (the **for _n_ in (x .. y) do** one). Just for safety. The first one works, but may be bugged on online compilers such as repl.it, or may not function on Linux.