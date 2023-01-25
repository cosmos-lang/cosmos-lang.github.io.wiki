As a logic language
--

Cosmos could be seen as a modern logic programming (LP) language. 

In doing so, it aims to make logic programming easy by providing a variety of syntax sugar and utilities including,

- Modules.
- Types and better error-checking.
- Functional programming (closures, higher-order relations).
- Immutable data structures.

In fact, we make use of advances in functional and logic languages. There's even support for a [procedural style of programming](https://github.com/cosmos-lang/cosmos-lang.github.io/wiki/Pseudo-imperative-programming).

_Do I need to know Prolog to use the Cosmos™ programming language?_

No.

As Prolog is an early logic language, a comparison is (perhaps?) hard to avoid. In practice they're quite different languages with different conventions and syntax. However, if you're not interested, you're free to skip this section. We'll try to restrict language comparisons to the respective pages. 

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

As a matter of fact, even in Prolog most programs will not boil down to atomic facts. A lot of them will even use operators like `->;` or `;`. This is an area where we excel. It's much easier to nest operators or even switch the order of statements in this syntax.

There might be a niche for this DB-like programming and yet at the same time we have relations like `append`.

Such DB-like programming can still be implemented in a number of ways, although we don't believe it should be the sole focus of such a general-purpose language.

It should also be noted that the use of _modern strings_ is more natural and expected in a Cosmos program.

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

Common criticisms
--

Before making this language, we did a survey on common criticisms of the language Prolog and we of course address them to our capability. Some criticisms may seem subjective; however, they're still a result of our survey on common criticisms. Often, the opinion is held by Prolog programmers themselves.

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

Another criticism is the perhaps excessive use of extra-logical operators. Such operators are generally considered to stray away from pure logic programming.

Cosmos provides a better facility for when one wants to leave the logic paradigm in the form of functions. This is naturally more readable, and a non-logic programmer is already familiar the idea of a function. In addition to that, functions exist in logic.

```javascript
fun fact(x,y)
	if(x=0)
		y=1
	else
		y=x*fact(x-1)
```

A _cut_ operator may be compared to _goto_. While a control structure such as __if__ still deep down makes use of _goto_, it's usually considered a better abstraction. A procedural programmer thus favors using if-stms and while-stms. Similarly, functions could be used a better abstraction than raw non-logical operators. Of course, it's also our aim to provide ways to use pure relations effective, which by itself reduces the need for non-logical operators.

_Infinite loops_

While it's considered a criticism of the logic paradigm that the possibility of an infinite loop exists in otherwise logical code, it's simply not avoidable for any programming language. The same is true for functional programming.

It's not Prolog!
--

Any Prolog users should be aware this is not intended nor meant to be a carbon copy of Prolog as should be obvious by now. If any comparison is being made, it refers to the _non-deterministic depth-first search_ that the language is known for. Prolog is also a _tree-processing language_.

For example, in Prolog the addition operator is a functor while in Cosmos it's treated as a predicate. Treating addition as a functor makes sense in the context of a tree-processing language. In Cosmos, you'd do the following.

```javascript
functor(Add, Functor Number Number)

calc(Add(1,2),z) //calc is a custom-made predicate 
print(z) //3
```

Therefore, it should be emphasized that they're _different languages_. Cosmos focuses on using _pure logic programming_ (as in, for example, miniKanren) in the context of _high-level general-purpose scripting_.

Simply copying ISO-Prolog would bring a number of other issues. For example, we'd rather name our relation _concat_ which is in line with a wider range of languages than _append_. This is also our idea of what a modern logic language should be. Finally, it cannot be ISO-Prolog in the first place because of its syntax and multi-paradigm support. It makes no more sense than expecting our language to be ISO-Pascal, yet... there are many who legitimately make this mistake. They're different languages.

Finally, this is a work-in-progress but as a language that tries _pure logic programming_ we'd rather reduce the amount of impure relations in the core language whereas ISO still uses negation-as-failure. 

Clearly, it's our hope that a core library with increased focus on purity would provide a better basis for a logic language, while aspects that are not the focus on either languages such as database-style programming remain the same. Together with a changed syntax and multi-paradigm features, this might bring some life to logic programming.

Experimental
--

Cosmos is an extremely experimental language. In particular, one is aware there may be costs to some of the features. Like objects, first-class modules have a performance cost. This is something that may warrant further comparison.

However, simply removing every feature that looks off might likewise ruin many potential uses for the language.

Finally, we're looking for contributors. You may for example send fixes to any issues you find through pastebin in the git discussion. 

_Cosmos is not actually backed by any big or small corporations._

If there's no contribution, it may not develop as quickly.