# Classes, enums and custom types

While in most languages these are defined in separate forms, in F# they all have the same structure. You use something that you may refer to as **typedef**, but in F# it's just **type**.

## Class

```fsharp
type public MyClass =
    class
        //code
    end
```


## Enum

```fsharp
    type MyEnum =
        | val0 = 0
        | val1 = 1
        | val2 = 2
        | val3 = 3
```

## Custom types

If you've been starting from C/C++, you may be familiar with these things: **typedef _struct_** and **template**. In F#, these two things come to return: we have a mix of a template class and a structure definition. Just to give a basic example:

```fsharp
    type public typeName =
        struct
            //code
        end
```

The **//code** comment in both standard class example and type template example refers to elements defining the given structure. Depending on what you're planning to do, you may define a specific set of values and methods inside of these classes, so you may use the **new** keyword later on. The **public**/**private** access modifiers are unnecessary, by default everything is public and you may want to only set individual elements to private. Of course, there's a more advanced structure than these.

## Extended class

```fsharp
type public MyClass (* insert type parameters here *) (* another access modifier goes here *) (arg0, arg1) (* as ID *) =
    class
        //inherit typeName(ctorArgs);
        //let bindings a.k.a. creating stored data
        //do bindings - creating instructions and methods

        //to create a class member, you do this:
        member a:string = "aaaa";
        member method(args) =
            printfn("%d") args;
    end
```

## Alternative type definition

```fsharp
//attribs
[<StructAttribute>]
type public typeName =
    //code
```