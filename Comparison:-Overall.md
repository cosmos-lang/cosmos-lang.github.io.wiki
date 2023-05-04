# A language comparison

As a multi-paradigm language, Cosmos is somewhat hard to describe. It may be thought of as a scripting languages, functional and logic-functional programming.

As a point of comparison, 

_(1) A Prolog Tutorial_

This sort of code is typically given in a Prolog tutorial.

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

(2) An immutable data-structure

This [code](https://pastebin.com/UgQmx8kx) uses functors to mimic a more functional style of programming. It's based on Okasaki's functional data structures.

(3) A dictionary

```lua
person = {
	name='allison'
	age=23
}
```

Here we have a simple dictionary-like structure.

Conclusion
--

(1), (2) and (3) attempts to emulate different styles of programming from distinct paradigms, (3) being that of a typical C-style scripting language with a specialized syntax for dictionaries akin to JSON/Objects in Javascript or tables in Lua.

In doing so, it's neither of those. That's perhaps an important disclaimer. This is intentional. Cosmos is not meant to copy wholesome, for example, oldschool Prolog. There are already enough implementations of oldschool Prolog. Cosmos is not Prolog. Cosmos is Cosmos. Although we claim to improve upon it in some ways, it's not meant to be a superset of it. Neither is it an actual imperative language, despite using C-style syntax as a basis. In other words, Cosmos is its own thing.

This leads to a particular combination which in many ways complements each other-sometimes the scripting aspects go well with the logical aspects or vice-versa*.

In particular,
- As a logic programming language, it adds modules, syntax sugar, types and functional features (closures and higher-order relations).
- As a scripting language, it adds declarative constructs from logic and functional programming and focuses on exploring those. It's actually a declarative language and doesn't cheaply claim to do so.
- It opts for _scripting simple_ C-style declarations.

[...]

* Whitespace surprisingly goes well with LP, as it makes moving clauses around and the use of complex operators easier.

As a prototypal scripting language
--

Cosmos may be thought of as a scripting language that delves more into the declarative side of programming and allows the user to try functional or logic programming concepts.

```lua
x=2
print(x)
```

Cosmos' adherence to _scripting simplicity_ is perhaps better seen on its C-style declarations.

Its use of C-style `x=2` or `Number x=2` is a testament to how we favor a simple over long-winded declaration that are common nowadays.

`let/var/val x:Number = 2`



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

Common criticisms
--

This is how our language addresses common criticisms of Prolog found in literature.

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

In fact, we make use of advances in functional and logic languages. There's even support for a [procedural style of programming](https://github.com/cosmos-lang/cosmos-lang.github.io/wiki/Pseudo-imperative-programming).

Cosmos is not Prolog!
--

Typically, logic programming languages tend to either,

* Copy Prolog and its syntax entirely, sometimes for backwards compatibility. In short, they're Prolog implementations.
* Try to address perceived issues with the logical aspects of the language such as, for example, negation-by-failure, with a focus on pure logic programming, etc.

While a lot of it is experimental, our language is the latter. It's our vision of a modern logic language built without backwards compatibility in mind. Any oldschool Prolog programmer around should've realized this by now at the moment I said it's a modern language and, just stop bothering us already. They're different languages. Cosmos is Cosmos. Cosmos is not oldschool Prolog. Our language will not make Prolog disappear. It'll still exist for enthusiasts of old languages. Stop expecting our language to be like it. It's like expecting our language to be Pascal.

With that said,

A further comparison
--

Cosmos' emphasis on pure logic programming by default is seen even in a factorial language.

```javascript
rel fact(x,y)
	if(x=0)
		y=1
	else
		y=x*fact(x-1)
```

The above code automatically makes use of _constraint logic programming_ and the _reified if_ optimization, both of which are rather recent additions to LP.

A beginner programmer would have to know about each beforehand and load both libraries accordingly. Without prior knowledge and simply using the base language, it's very likely the code would be simply wrong. It's easy to commit any number of mistakes in a simple factorial. Thus, while pure logic programming is possible within Prolog, the language is not by default pure.

Pure by default
--

This is a good example of our pure-by-default philosophy. Code written in Cosmos is expected to be pure-by-default. What this means is that code written in the language should be pure (in the sense of _pure logic programming_) unless you go out of the way to make it impure instead of the reverse. In the factorial example, you don't need to load any libraries to make the code pure. 

Reducing the amount of impure relations in the core language is currently a work-in-progress.

Experimental
--

Cosmos is an extremely experimental language. In particular, one is aware there may be costs to some of the features. Like objects, first-class modules have a performance cost. There are many aspects that may warrant further investigation.

However, simply removing every feature that looks off might likewise ruin many potential uses for the language.

Finally, we're looking for contributors. You may for example send fixes to any issues you find through pastebin in the git discussion. 

_Cosmos is not actually backed by any big or small corporations._

If there's no contribution, it may not develop as quickly.