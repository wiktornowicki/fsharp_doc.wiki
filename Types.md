# Types

Giving stored data types is elementary in languages, with a few exceptions. Although, this doesn't mean your data is **completely** typeless. It just doesn't have an explicit type. In F#, to give your data a type, you should follow the given template:
> let _mutable_ a:**'T** = val;

So, the type is a follow-up to memory allocation. Once the interpretter is informed that the data exists, it is also optionally informed about the type, rather than having it analysed once the program is executed. F# features both well-known types and the stranger types, sometimes being result of a so-called "typedef" (yes, F# has this feature).

Some of the types feature:
* int **or** int32
* float32
* bool
* char
* string
* void

There are also some different types, most of them being standard types, just they're either renamed or defined differently:
* int64
* byte
* unit (the definition of a "typeless" object)
* int16
* bigint
* float (a.k.a. double)
* decimal
* BigRational
* exception
* sbyte
* uint16
* uint32
* uint64

Strangely enough, **float** and **float32** aren't the same. As specified above, **float** is actually **double**, while **float32** is a regular floating point value. **BigRational** and **decimal** are the longest float-based values.

Types prefixed with an _u_ are appropiately integer values modified with the **unsigned** modifier. And, for clarification:
* int = int32
* long (deprecated) = int64
* short (deprecated) = int16;

A new type might be the **byte** type, being the smallest integer data type, ranging between -128 and 127. So, to mathematically explain the type:
> -128 =< n =< 127

Unluckilly, integer types other than int/int32 are more likely to be incompatible with regular operations, used in basic functions such as isEven.

Another interesting thing is that the powering operation can ONLY be performed on floating point values, which is pretty much the opposite of what is possible in other languages. Regarding these things, you may refer to the **Operators** section later on.