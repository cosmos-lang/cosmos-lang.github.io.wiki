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

Before making this language, we did a survey on common criticisms of the language Prolog and we of course address them to our capability. Some criticisms may seem subjective; however, they're still a result of our survey on common criticisms. Often, the opinion is held by Prolog programmers themselves.

_Upper and lowercase variables_

_Too many variables_

_Need to use extra-logical operators when falling back from the paradigm_

_Infinite loops hinder the logical aspect of the language_

The first is an interesting albeit subjective criticism. Prolog is an old language and as such many syntactic choices like variables being uppercase did not get adopted by programming at large. While subjective, this hints to the endemic problem _low usability_ of Prolog-like languages. In particular, our criteria for usability includes both _familiarity_ and _simplicity_.

Our exploration of logic programming more-or-less relies on the assumption that a lot of the problem users have with LP languages is simply low-usability. The relation for concatenating lists is _append_ and not as expected _concat_ or _list_concat_. An implementation that tries to catch up to this will at most have both-keeping the first for backward-compatibility. The result then is that the core library is bigger than it needs to be. Even though it's huge, a relation any scripting language with a minimal library has might easily not be there. If it's-you'll find it has been added only recently. This at least shows they're aware of the issue, but doesn't change that it's an issue-otherwise they wouldn't be fixing it.

A paper-I unfortunately forgot which- mentions an implementation that didn't have a predicate for subtraction. The reason being the predicate of addition did subtraction too! This kind of mentality is still had by users of the language. Why have a commonly-used predicate when another does the job?

Logic programs often need a lot of variables, making them a tad verbose. This sums up the second criticism.

A lot of our introduced syntax sugar has the effect of decreasing the amount of variables.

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

Another criticism is the perhaps excessive use of extra-logical operators. Such operators are generally considered to stray away from pure logic programming.

Cosmos provides a better facility for when one wants to leave the logic paradigm in the form of functions. Any non-logic programmer is already familiar the idea of a function. Thus, it's a very readable abstraction. In addition to that, functions exist in logic, so we're not straying from logic programming as much as one would think.

```javascript
fun fact(x,y)
	if(x=0)
		y=1
	else
		y=x*fact(x-1)
```

A _cut_ operator may be compared to _goto_. While a control structure such as __if__ still deep down makes use of _goto_, it's usually considered a better abstraction. A procedural programmer thus favors using if-stms and while-stms. Similarly, functions could be used a better abstraction than raw non-logical operators. Of course, it's also our aim to provide ways to use pure relations effective, which by itself reduces the need for non-logical operators.

Finally, it's considered a criticism of the logic paradigm that the possibility of an infinite loop exists in otherwise logical code. However, this is simply not avoidable for any programming language. The same is true for functional programming.

is/2
--

The Prolog _is_ predicate is another symptom of low usability in the language.

- From a didactic perspective, an user is told that _=_ is the predicate for equality. You then have an _is_ predicate along with the _=_ predicate.
- It increases the amount of global operators, which we want to avoid as a minimalist language.
- At the same time, it obfuscates what we're really doing-using functors as arithmetics. If you really wanted to do that, the code below is enough. The intent is clearer and we avoid having an extra operator with special syntax. 

```javascript
functor(Add, Functor)

calc(Add(1,2),z) //calc is a custom-made predicate 
print(z) //3
```

- It has the side effect of making _1+1=2_ a valid result.

Suffice to say, there are many reasons to deprecate the above operator.

It's not Prolog!
--

Any Prolog users should be aware this is not intended nor meant to be a carbon copy of Prolog as should be obvious by now. If any comparison is being made, it refers to the _non-deterministic depth-first search_ that the language is known for. Prolog is also a _tree-processing language_.

For example, in Prolog the addition operator is a functor while in Cosmos it's treated as a predicate. This is what led to _is/2_ above and may have made some sense in the context of a tree-processing language-though not as a logic language.

Therefore, it should be emphasized that they're _different languages_. Cosmos focuses on using _pure logic programming_ (as in, for example, miniKanren) in the context of _high-level general-purpose scripting_.

Simply copying ISO-Prolog would actually bring a number issues and misses the whole point of the language. This is shown in our practical example above. As a new language that's not bound by backward-compatibility, we can give any meaning we want to our _if_ and _not_ operators so as to explore _pure logic programming_. We'd also rather name our relation _concat_ which is in line with a wider range of languages than stick with _append_, etc. As a multi-paradigm language, expecting us to favor ISO-Prolog actually makes no sense. It's akin to expecting our language to conform to ISO-Pascal. It makes no sense at all.

Being usable as a Prolog alternative to an extent is definitely part of it, but that's not _all_ there is to the language. It has its own philosophy, syntax, multiple paradigms and there are influences from _other languages_ aswell. It's also not going to replace Prolog in historical value, etc.

Clearly, it's our hope that a core library with increased focus on purity would provide a better basis for a logic language. Together with a changed syntax and multi-paradigm features, this might bring some life to logic programming.

Experimental
--

Cosmos is an extremely experimental language. In particular, one is aware there may be costs to some of the features. Like objects, first-class modules have a performance cost. There are many aspects that may warrant further investigation.

However, simply removing every feature that looks off might likewise ruin many potential uses for the language.

Finally, we're looking for contributors. You may for example send fixes to any issues you find through pastebin in the git discussion. 

_Cosmos is not actually backed by any big or small corporations._

If there's no contribution, it may not develop as quickly.