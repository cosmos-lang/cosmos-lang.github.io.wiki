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

As a matter of fact, programs that use simple atomic facts like `human(socrates)` are rare even in Prolog. While there may be a niche for such DB-like programming, it can be implemented in a number of ways and simply should not be the focus of a general-purpose language!

It's not Prolog!
--

As a logic programming language based on Prolog, Cosmos can be easily compared to Prolog. It's not Prolog, of course!

Many features of ancient, classic Prolog (such as variables needing to be uppercase) did arguably not age well and are not common today.

It's sometimes better to forget about Prolog entirely when using the Cosmos™ programming language. Naturally, even reading this page is optional if one does not care about such comparisons.

Common criticisms
--

Cosmos of course addresses several criticisms of the language Prolog. Some criticisms may seem subjective; however, they're still a result of our survey on common criticisms. Often, the opinion is held by Prolog programmers themselves.

_Upper and lowercase variables_

While this is more of a preference than a fair criticism, many feel that distinguishing upper from lowercase variables is not a feature that has aged well or adopted wide use in programming at large. Cosmos adopts a more modern syntax and thus avoids the issue.

_Too many variables_

Several syntax sugar has the effect of reducing the amount of temporary variables needed.

An example of this is the function syntax.

`x=double(double(2))`

This may shorten the code,

```javascript
double(2,x1)
double(x1,x)
```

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

A _cut_ operator may be compared to _goto_. While a control structure such as __if__ still deep down makes use of _goto_, it's usually considered a better abstraction. A procedural programmer thus favors using if-stms and while-stms. Similarly, we believe functions to be a better abstraction than using raw non-logical operators.

_Infinite loops_

While it's considered a criticism of the logic paradigm that the possibility of an infinite loop exists in otherwise logical code, it's simply not avoidable for any programming language. The same is true for functional programming.

Immutable data structures
--

There's a lot of support for _immutable data structures_ such as dictionaries, even providing special syntax.

The code below uses prototypal-style programming to encapsulate our _human/mortal_ relations in a module.

```lua
module_={
	rel human(x)
		x='socrates'
		
	rel mortal(x)
		human(x)
}
export(module_)
```

The syntax sugar and whitespace avoids a lot of tedious work,

```
table.new(module0)
table.set(module0,rel human(x) x='socrates';, module1)
table.set(module1,rel mortal(x) human(x);, module_)
export(module_)
```

