# Basics

F# is a pretty unique language, as unlike most languages, instead of being objective, it is functional. However, luckilly for everybody, it keeps a few elements from other Microsoft's languages, such as the names of namespaces/modules from the default libraries. Of course, this doesn't mean it's not distinctive in many aspects. It's quite almost the opposite of everything else you've seen before.

## Variables

You're most likely used to either specifying the variable ID (such as in Python and JS):
> a = val

> var a = val;

**or**

you're used to specifying the type, and then defining the value:
> type a = val;

That's just the general idea of storing data. Of course, if you look up F#, you see that in order to allocate data, you do this:
> let a = val;

However, this creates a constant value. And a typeless one, may I add. In order to create a variable, you must do the following:
> let mutable a = val;

And assigning a new value is even stranger. While by default you do this:
> a = b;

F# is a bit... unique in these terms.
> a <- b;

Yep, you're reading it right. Something that looks quite a lot like a bit-shifting operator, is actually a variable value modifying operator. Assigning a type to a variable isn't obligatory, but we'll focus on the types in the next section.

There's another issue: compiling. F# compiles the same way as C# and VB .NET, therefore you won't really know what did go wrong until you start the debugger. I/O errors and index exceptions will be yielded once you start the program, so that might be a bit of a disadvantage. That's why it's so important to verify your code and make sure that everything's in place.