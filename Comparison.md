As a logic language
--

Cosmos could be seen as a modern logic programming (LP) language. 

In doing so, it aims to make logic programming easy by providing a variety of syntax sugar and utilities including,

- Modules.
- Types and better error-checking.
- Functional programming (closures, higher-order relations).
- Immutable data structures.

In fact, we make use of advances in functional and logic languages. There's even support for a [procedural style of programming](https://github.com/cosmos-lang/cosmos-lang.github.io/wiki/Pseudo-imperative-programming).

A transpiler
--

Cosmos is currently compiled to Prolog itself. Thus, it's a "transpiler" language.

Prolog is a language that heavily benefits from a transpiler.

```javascript
rel fact(x,y)
	if(x=0)
		y=1
	else
		y=x*fact(x-1)
```

Let's take a simple factorial relation.

The above code automatically makes use of _constraint logic programming_ and the _reified if_ optimization, both of which are rather recent additions to LP.[1]

A beginner programmer would have to know about each beforehand and load both libraries accordingly. Without prior knowledge and simply using the base language, it's very likely the code would be simply wrong. It's easy to commit any number of mistakes in a simple factorial.

[1] Even if constraint logic programming is old, to our knowledge its addition as a language pack is relatively recent.

It's not Prolog!
--

As a logic programming language based on Prolog, Cosmos can be easily compared to Prolog. It's not Prolog, of course!

In practice, it's quite a leap to go from Prolog to a language with modern syntax and conventions. It's sometimes better to forget about Prolog entirely when using the Cosmos™ programming language. Nonetheless, one might want to compare the two languages.

Syntax
--

As a point of comparison,

```
human(socrates).
human(aristotle).

mortal(x) <-
    human(x).
```

See Cosmos code below.

```javascript
rel human(x)
    x='socrates' or x='aristotle'
	
rel mortal(x)
    human(x)
```

Note that while we lose the ability to define simple facts like `human(socrates)` in the same way, complex relations remain largely the same.

As a matter of fact, even in Prolog most programs will not boil down to such facts. A lot of them will even use operators like `->;` or `;`. This is an area where we excel. It's much easier to nest operators or even switch the order of statements in this syntax.

There might be a niche for this DB-like programming and yet at the same time we have relations like `append`.

Such DB-like programming can still be implemented in a number of ways, although we don't believe it should be the sole focus of such a general-purpose language.

Common criticisms
--

Cosmos of course addresses several criticisms of the language Prolog. Some criticisms may seem subjective; however, they're still a result of our survey on common criticisms. Often, the opinion is held by Prolog programmers themselves.

_Upper and lowercase variables_

While this is more of a preference than a fair criticism, many feel that distinguishing upper from lowercase variables is not a feature that has aged well or adopted wide use in programming at large. Cosmos adopts a more modern syntax and thus avoids the issue.

_Too many variables_

A lot of syntax sugar has the effect of reducing the amount of temporary variables needed.

An example of this is the function syntax.

`x=double(double(2))`

This may shorten the code,

```javascript
double(2,x1)
double(x1,x)
```

This is also one use of our procedural-style features.

```javascript
rel p(init x,x)
 if(x=2)
  next x=1
 else
  q(x)
```

Initializing a variable at the header is uncommon in procedural languages, though it fits into the style of most logic-based languages.

Compare to,

```javascript
rel p(x,x2)
 if(x=2)
  x2=1
 else
  q(x)
  x2=x
```

Some may prefer using our pseudo-imperative syntax to avoid creating a _x2_ variable.

_Falling back from the paradigm_

Another criticism is the common use of the _cut_ operators. This is already addressed to some extent by Prolog itself with soft-cut. Still, both are extra-logical and at times makes code unreadable or unreliable. Such operators are generally considered straying away from pure logic programming.

Cosmos™ provides a better facility for when one wants to leave the logic paradigm in the form of functions. This is naturally more readable, and a non-logic programmer is already familiar the idea of a function. In addition to that, functions exist in logic.

```javascript
fun fact(x,y)
	if(x=0)
		y=1
	else
		y=x*fact(x-1)
```

A _cut_ operator may be compared to _goto_. While a control structure such as __if__ still deep down makes use of _goto_, it's usually considered a better abstraction. A procedural programmer thus favors using if-stms and while-stms. Similarly, functions could be used a better abstraction than raw non-logical operators.

_Infinite loops_

While it's considered a criticism of the logic paradigm that the possibility of an infinite loop exists in otherwise logical code, it's simply not avoidable for any programming language. The same is true for functional programming.
