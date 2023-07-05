The concept of _pure logic programming_ has been mentioned in miniKanren among others. For a complete overview,

https://www.metalevel.at/prolog/purity

Since the above provides an in-depth view, we only give a simple definition.

What do I need to know?
--

_A program that only makes use of pure relations is pure._

Therefore, one way to make a pure relation is simply by not using any impure ones- such as `I/O`, `throw`, `choose`, `math.random`, etc.

If `and/or`, `if`, `not`, etc. is used, and it is typed as `rel`, it is.

The user simply has to avoid using an impure relation. However, this also means a single impure relation might ruin an attempt to do a pure program.

How pure is Cosmos?
--

Few relations provided by the libraries are impure, so that being pure is the default.

Unless the programmer decides to use an obviously extraneous relation like _throw_, a program will be pure otherwise.

The aim is to increase the standards for purity so that it's drastically better than _oldschool logic programs_. Cosmos is closer to kanren-style than oldschool style.

However, even such a program may not be considered _complete_ when compared to a kanren ideal.

Consider the following program,

`t[1] = 2`

If `t` is not instantiated, the result of such a program might be,

_(1) Complete,_

It lists possible values for _t_ such as {1=2} or {1=2|_}.

_(2) Sound,_

It succeeds but delays any answer.

_(3) An error,_

It throws an error. The third option is pure on the sense that _t_ cannot be uninstantiated. The program warns such a program would be incorrect and the user will make a program where _t_ is instantiated. It's better than a `false` result, for instance. 

kanren only accepts a perfect (1) option.

As, unlike kanren, Cosmos is a general-purpose language, not a library, cost-performance benefits might be weighted but generally we'll prefer 1-2. The language is also in-development.

In the worst-case, the language could switch to an oldschool approach if that were necessary and it would still suffice its goal as an experimental language; that is, to explore LP. Still, it doesn't seem necessary to do so. 

Functional Purity
--

A program that isn't pure in a LP sense is likely to still be pure on a functional sense.

In the functional sense, a pure program is _immutable_.

As long as the user doesn't use I/O, etc. it'll satisfy the definition of a pure functional program. 