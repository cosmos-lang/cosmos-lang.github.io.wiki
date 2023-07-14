The concept of _pure logic programming_ has been mentioned in miniKanren among others. For a complete overview,

https://www.metalevel.at/prolog/purity

Since the above provides an in-depth view, we only give a simple definition.

What do I need to know?
--

_A program that only makes use of pure relations is pure._

Therefore, one way to make a pure relation is simply by not using any impure ones.

They're free to use `and/or`, `if`, `not`, etc. making sure to type it as `rel`. However, they should not use `I/O`, `throw`, `choose`, `math.random`, etc.

In summary, the user simply has to avoid using an impure relation. On the other hand, this also means a single impure relation might ruin an attempt to do a pure program.

(An user may want at some point to knowingly abandon the notion of a pure program in order to make a program that has I/O or randomness-they're provided explicitly for that reason. Aside from that, it's unlikely anyone will even stumble upon `choose` if they don't deliberately want to make an impure program. That's also why it's provided.)

Functional Purity
--

A program that isn't pure in a LP sense is likely to still be pure on a functional sense.

`For a given input, a function always returns the same output.`

```javascript
> y = double(3)
| y=6
```

A pure function `double` always returns 6 given the input 3.

As long as the user doesn't use I/O, etc. they can still satisfy the definition of a pure functional program. 

How pure is Cosmos?
--

Few relations provided by the libraries are impure, so that unless the programmer decides to use an obviously extraneous relation like _throw_, a program will be pure otherwise.

Although not perfect, Cosmos is drastically better than _oldschool logic programming_. The user can reasonably try logic programming while only rarely running into an impure construct. It is closer to kanren-style than oldschool style.

However, one or other relation may still fail to be _complete_ when compared to a kanren ideal. 

Consider the following program,

`t[1] = 2`

If `t` is not instantiated, the result of evaluating such a program might be,

_(1) Complete,_

It lists possible values for _t_ such as {1=2} or {1=2|_}.

_(2) Sound,_

It succeeds but delays any answer.

_(3) An error,_

It throws an error. The third option is pure on the sense that _t_ cannot be uninstantiated. The program warns such a program would be incorrect and the user will make a program where _t_ is instantiated. It's better than a `false` result, for instance. 

As, unlike kanren, Cosmos is a general-purpose language, not a library, cost-performance benefits might be weighted in. This means that unlike kanren, we do not guarantee a perfect (1) result every time, although 1-2 is preferable. The language is in-development so that whether we go for either may depend on how it develops, or whatever users deem worth it. 

In the worst-case, if this turns to be prohibitive, the language could switch to an oldschool approach if that were necessary and it would still suffice its goal as an experimental language; that is, to explore LP. Still, it doesn't seem necessary to do so. 
