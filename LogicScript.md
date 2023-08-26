LogicScript is a revised syntax for Prolog-style languages.

```
p(x) <-
  q(y)
  z(c)
q(a)
z(a)
```

What is it?
--

LogicScript is simply Prolog with a syntax that one may find more amenable.

For example,

* It's whitespace-sensitive. This makes it easier to switch clauses around. 
* The `<-` operator is used. This makes the code more readable in some ways.
* Modern arithmetic operators are used, e.g. `!=` instead of `\==`.

Unlike our other language, it doesn't try to drastically change what Prolog is, instead opting to keep it as-is. One might try to change Prolog by adding higher-orderness (akin to functional programming), turning it into a _pure logic language_ and so on. As this is done by other languages, the aim of LogicScript is simply to provide an amenable syntax that may be then converted into Prolog by a _transpiler_ or otherwise. 

This redesign is made taking into account what Prolog is,

* As a tree-processing language.
* As a language for _programming in logic_.
* As a language for both pure and impure logic programming.

It then makes a few changes meant to emphasize its _Good Parts™_.

Why?
--

Starting off, LogicScript uses the `<-` operator. That is, we use an arrow. 

```
mortal(X) <- human(X)
```

It's an obvious choice. The above code sample is meant to be read as,

`If X is a human, X is mortal.`

* If we look at a typical sample from a Prolog tutorial or the likes, it's meant to be read as a conditional.
* The arrow makes it immediately obvious to the reader that it's a reverse conditional. "If X is a human, then..." not "If X is mortal...".
* It emphasizes that we are programming _in_ logic, as it's a logic operator (as opposed to meta-logic).
* The creators of Prolog themselves will use arrows (Prolog III, KELPS). Likely due to the above.
* Other programmers will gravitate to a similar syntax when given the chance (lps.js).

Besides, it looks good!

Prolog: the Good Parts™
--

Prolog has many questionable design decisions likely kept only because of backwards-compatibility.. to a _decades old_ language. Everything about it is simply incongruous and it looks terrible.

* The programmer has to switch to decades old operators to program a predicate.
* The operator _not_ is deprecated for not being a pure logic operator. Therefore, it's deprecated...and changed to a `\+`! Programmers then use the impure `\+` instead. That...has never helped anyone and doesn't solve anything whatsoever.
* On the other hand, the operator _is/2_ is kept. This is despite being an impure operator in a logic language where `=` exists.

Therefore, we propose a few simple changes.

Both pure and impure programming
---


