# A language comparison

As a multi-paradigm language, Cosmos is somewhat hard to describe. It may be thought of as a scripting languages, functional and logic-functional programming.

As a prototypal scripting language
--

Cosmos may be thought of as a scripting language that delves more into the declarative side of programming and allows the user to try functional or logic programming concepts.

As a scripting language, it provides a whitespace-sensitive syntax, specialized syntax for dictionaries akin to prototypal languages and floating-point arithmetics.

```lua
person = {
	name='allison'
	age=23
}
```

Or...

```lua
person = {name='allison' and age=23}
```

It adopts the style of a modern scripting language but drops it only when necessary-for example, to explore multiparadigm programming.

The code below uses prototypal-style programming to encapsulate the relations _human/mortal_ in a module.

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

Pure-by-default
--

It's not however a procedural language and uses immutable data structures. A new table or record is created rather than modifying one.

Cosmos code is _pure-by-default_. Code written in Cosmos is pure in a functional and logic sense unless the user goes out of the way to use impure constructs.

As a logic language
--

Cosmos could be seen as a modern logic programming (LP) language. 

In doing so, it aims to make logic programming easy by providing a variety of syntax sugar and utilities including,

- Modules.
- Types and better error-checking.
- Functional programming (closures, higher-order relations).

In fact, we make use of advances in functional and logic languages. There's even support for a [procedural style of programming](https://github.com/cosmos-lang/cosmos-lang.github.io/wiki/Pseudo-imperative-programming).

Comparison with Prolog
--

It's hard to avoid comparisons with Prolog as a logic programming. However, you do not need Prolog knowledge at all to use the Cosmos™ programming language. In particular, it's still its own language and uses a modern style of programming in contrast with _oldschool Prolog_. We'll try to restrict language comparisons to the respective pages. 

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

* It's more natural for us to use _strings_ in this particular example, while Prolog uses _atoms_.
* Some fact-based syntax in Prolog is not transferred. However, it's still easy to construct logical relations/predicates.
* Whitespace surprisingly goes well with LP, as it makes moving clauses around and the use of complex operators easier.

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

The above code automatically makes use of _constraint logic programming_ and the _reified if_ optimization, both of which are rather recent additions to LP.

A beginner programmer would have to know about each beforehand and load both libraries accordingly. Without prior knowledge and simply using the base language, it's very likely the code would be simply wrong. It's easy to commit any number of mistakes in a simple factorial.

It's not impossible to use the language simply as a transpiler to Prolog. It compiles to a pure part of the language--it's so to speak a "Prolog, the good parts". This is because, although this is technically up to change, Prolog is currently used as a host language.

Pure by default
--

This is also a good example of our pure-by-default philosophy. Code written in Cosmos is expected to be pure-by-default. What this means is that code written in the language should be pure (in the sense of _pure logic programming_) unless you go out of the way to make it impure instead of the reverse. In the factorial example, you don't need to load any libraries to make the code pure. 

Reducing the amount of impure relations in the core language is currently a work-in-progress.

Common criticisms
--

Typically, such languages tend to either,

* Copy Prolog and its syntax entirely, sometimes for backwards compatibility, e.g. Ciao. In short, they're Prolog implementations.
* Try to address perceived issues with the logical aspects of the language such as, for example, negation-by-failure, with a focus on pure logic programming, e.g, mini-kanren.

While a lot of it is experimental, our language is the latter.

_How it addresses impure operators_

The main criticism is perhaps the existence of extra-logical operators. Such operators are generally considered to stray away from pure logic programming.

This is also part of our pure-by-default philosophy.

Operators like _not_ or _if_ are guaranteed to be pure, i.e. we don't use negation-by-failure. Whatever the mechanism we choose to use for their implementation is, you are guaranteed that using logical operators will _not_ be making your code impure in subtle ways.

_Too many variables_

Logic programs often need a lot of variables, making them a tad verbose. This tends to be a relatively common criticism.

A lot of our introduced syntax sugar has the effect of decreasing the amount of variables needed by the program.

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

_Need to use extra-logical operators when falling back from the paradigm_

Cosmos provides a better facility for when one wants to leave the logic paradigm in the form of functions. Any non-logic programmer is already familiar the idea of a function. Thus, it's a very readable abstraction. In addition to that, functions exist in logic, so we're not straying from logic programming as much as one would think.

```javascript
fun fact(x,y)
	if(x=0)
		y=1
	else
		y=x*fact(x-1)
```

A _cut_ operator may be compared to _goto_. While a control structure such as __if__ still deep down makes use of _goto_, it's usually considered a better abstraction. A procedural programmer thus favors using if-stms and while-stms. Similarly, functions could be used a better abstraction than raw non-logical operators. Of course, it's also our aim to provide ways to use pure relations effective, which by itself reduces the need for non-logical operators.

_Infinite loops hinder the logical aspect of the language_

Finally, it's considered a criticism of the logic paradigm that the possibility of an infinite loop exists in otherwise logical code. However, this is simply not avoidable for any programming language. The same is true for functional programming.

Experimental
--

Cosmos is an extremely experimental language. In particular, one is aware there may be costs to some of the features. Like objects, first-class modules have a performance cost. There are many aspects that may warrant further investigation.

However, simply removing every feature that looks off might likewise ruin many potential uses for the language.

Finally, we're looking for contributors. You may for example send fixes to any issues you find through pastebin in the git discussion. 

_Cosmos is not actually backed by any big or small corporations._

If there's no contribution, it may not develop as quickly.