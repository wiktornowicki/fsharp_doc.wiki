# FileStream

If you're a begginer at programming, you might not be familiar with modifying files through the console. However, if you're an amateur or an experienced programmer learning F# for the kicks or because you want to try something new, you're most likely to know a thing or two about that.

## Explanation

The basic functionality of System.IO.File functions is to analyse the text stored in a standard *.txt file. For example, you want to extract specific words from a file and count their occurences, just to test something. For example, you may want to check how many times does Leafy say "literally" in a single video. Just find a copy of the script in a *.txt file somewhere, save it and copy the full path, and then do as follows:

* Program.fs:

```fsharp
open System;

[<EntryPoint>]
let main _ =
    Functions.ReadFromText("pathtofile\file.txt", "literally");
    Console.ReadKey(true) |> ignore;
    0;
```

* Functions.fs:

```fsharp
module Functions
    open System;
    open System.IO;
    open System.Text.RegularExpressions;

    let ReadFromText(path:string, word:string) =
        let s:string = File.ReadAllText(path);
        let counter:int64 = Regex.Matches(s, word).Count;
        printfn("The word "%s" appears %i times in specified file.") word counter;
```

## ReadAllLines

File.ReadAllLines() is where arrays come in handy. For example, if you're a programming student you might come across the task of copying a specific set of words from one file to another. I think that it's important to remember that while the Length method may be applied to arrays, they also work on strings. So, if you only want to copy words of specific length, use the for loop, create an **if (args) then** instruction inside of it using the comparison operator and you're good to go.

* Copying words of specific length:

```fsharp
for n in (0 .. s.Length - 1) do
    //add the "not" keyword before the "if" arguements if you want it to run on terms other than specified
    if (s.[n].Length (* operator *) val (* optionally add the || operator *)) then
        File.AppendAllText("file2.txt", (s.[n] + "\n"));
```

* Copying specific words:

```fsharp
for n in (0 .. s.Length - 1) do
    //add the "not" keyword before the "if" arguements if you want it to run on terms other than specified
    if (s.[n] = word (* optionally add the || operator *)) then
        File.AppendAllText("file2.txt", (s.[n] + "\n"));
```

Generally speaking, basic FileStream isn't really advanced. Although, if we're talking about modifying a file that isn't empty, well, this is a different story. Hopefully I'll have the answer to that as well soon.