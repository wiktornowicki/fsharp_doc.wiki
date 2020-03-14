# Comments

You may want to comment your code, either to leave a remark about something, or just to leave a note to yourself, for example to fix something in the code. You might also hide unused expressions under comments. Comment styles go as follows:

> // - a single-line comment, doesn't fold, is perfect for letting the compiler ignore individual lines

> (* text *) - a multi-line comment, folds, might be also used before or inside an expression

Here are a few examples:

```fsharp
module Functions
    //note for self: #indent "off" doesnt really work for fs/fsi/fsx files

    //let a = 16; //this expression is useless

    (*
        let function(z:int) =
            //aaaaaa
    *)

    let array1:int[] = [| 1; (* w00p *) 2 |]
```