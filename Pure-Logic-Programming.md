What is it?
--

The concept of _pure logic programming_ has been mentioned in miniKanren among others. For a complete overview,

https://www.metalevel.at/prolog/purity

Since the above provides an in-depth view, we only describe a simple definition- what you _need to know_.

What do I need to know?
--

A program that only makes use of pure relations is pure.

Therefore, a simple way to make a pure relation is to not use any impure ones- I/O, throw, choose, math.random, etc.

On the other hand, this means a single impure relation ruins any attempt to do so.

The aim then is to provide pure relations so that unless the programmer decides to use an obviously extraneous relation like _throw_, a program will be pure otherwise. The programmer doesn't need to know much more since a relation they make using _and/or_, _if_, _not_, etc. when typed as `rel` is so automatically.

Few relations provided by the libraries are impure, so that being pure is the default.

How pure is Cosmos?
--

The aim is to increase the standards for purity so that it's drastically better than _oldschool logic programs_. Cosmos is closer to kanren-style than oldschool style.

However, even such a program may not be considered _complete_ when compared to a kanren ideal.

`t[1] = 2`

If `t` is not instantiated, the result of such an operation might be,

_(1) Complete,_

It lists any possible values for _t_ such as {1=2} or {1=2|_}.

_(2) Sound,_

It succeeds but delays any answer.

_(3) An error,_

It throws an error. The third option is pure on the sense that _t_ cannot be uninstantiated. The program warns such a program would be incorrect and the user will make a program where _t_ is instantiated. It's better than a `false` result, for instance. 

kanren only accepts a perfect (1) option.

As, unlike kanren, Cosmos is a general-purpose language, not a library, cost-performance benefits might be weighted but generally we'll prefer 1-2. The language is also in-development.

In the worst-case, the language could switch to an oldschool approach if that were necessary and it would still suffice its goal as an experimental language; that is, to explore LP. Still, it doesn't seem necessary to do so. 
