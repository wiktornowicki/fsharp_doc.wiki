# Arrays

F#, just like every other language, features arrays. In order to create one, you just add the square brackets after the type, just like this:

> let arrayID:'T[] = [| val; val2; val3; |];

The array size, just like in C#, is not obligatory to be specified. However, you may want to analyse the array elements, so, as usual, you can use the **for** loop. However, there are 2 methods.

* Method 1:
    ```fsharp
    for n in arrayID do
        // code
    ```
* Method 2:
    ```fsharp
    for n in 0 .. arrayID.Length do
        // code
    ```

Both of these work, but depending on what you want to do or how easy do you want to be, you can choose one of these. The second one requires a bit of memory, as instead of doing arrayID[n], we use:
> arrayID.[n]

At first it all seems confusing, but you'll come to realise it's easy. Besides, you might want to remember that, it'll come in handy in case of using **System.IO.File.*** functions.