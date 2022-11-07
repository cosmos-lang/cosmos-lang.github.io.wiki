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

It's sometimes better to forget about Prolog entirely when using the Cosmos™ programming language.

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

