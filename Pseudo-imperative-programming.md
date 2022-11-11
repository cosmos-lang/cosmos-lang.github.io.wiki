
while [experimental]
----

This is an example of a _while_ statement.

```javascript
init x=1
while(x<6)
	print(x)//1,2,3,4,5
	next x=1+x
print(x)//6
```

The code will successively write every integer from 1 to 6.

Procedural programming
--

The above code mimics a common procedural pattern.

Using a procedural lens, we'd read our initial example with _while_ as,

```
set x to 1
while x<6
	print x
	set x to 1+x
print x
```

In the procedural paradigm, code is like a recipe with instructions to be read by the machine. Typically control mechanisms such as _if/while/for_ may be used to loop through instructions. Variables are not mathematical variables but more like _slots_ or _cells_ that we change with a _set_ instruction.

Time in while-expressions
--

A _while_ statement commonly relies on the truth value of its condition. It's executed repeatedly if the condition is _true_, and stops when the condition is _false_. However, it's typically unthinkable for a statement in a LP language to change truth values. A condition that never changes would simply render the while-statement redundant. Thus, we introduce a notion of time.

It's common sense that the truth of a statement in natural language may change over time.

```
Allison resides in London.
```

Such a statement is true until the person moves out.

Thus, we make use of a few operators from temporal logic[1]. Temporal logic is a logic made to talk about time. This makes it easier to understand such expressions declaratively.

* _init:_ a statement is true at the first moment in time.
* _next:_ a statement will be true at the next moment in time.

For example, a statement `next x=2` states that _x_ will become _2_ in the next moment (which naturally is interpreted to mean the next loop). `init x=1` then says the initial value is 1.

Going back to our example, we state that (1) the initial value of _x_ is 1, (2) while x<6, the value of _x_ will be written and increased by 1. 

_Logic/declarative interpretation_

while(A) P: P is true while A holds.

_Procedural interpretation_

The condition is evaluated. If true, the body is then evaluated; after that, any temporal variables are updated and the process repeats. If not, the loop ends and the expression is deemed true.

As it has a condition, _while_ has similarities to _if_. The same optimizations are applied and the behavior is similarly changed depending on whether we're in relation or function mode (see Static Checks).

[1] Note that the temporal logic operator _first_ has been renamed to _init_ and _while_ in itself is a temporal expression akin to _until_.

Pseudo-imperative programming
--

Cosmos is a multi-paradigm language of sorts and aims to provide some support for a procedural style of programming.

Such code is invariably self-contained, or may be taken to be syntax sugar for declarative code, so that we do not truly believe it to be imperative. Hence, pseudo-imperative programming.

For example,

```javascript
rel p(x)
  !x=2 //change 'x' to refer to 2
  print(x)//2
x=1
p(x)
print(x)//1
```

Although we changed the value of _x_ internally using the pseudo-imperative operator `!`, this doesn't affect _x_ outside. Thus, for all intents and purposes _p_ may still be considered a pure relation. Pseudo-imperative programming using _init_ and _next_ goes further as we try to give it a declarative meaning, as explained above. Even the code `!x=2` may simply be considered as changing the alias _x_ (see below).

The temporal operators do have an advantage in that they're monotonic. `next x=2 and p(x)` and `p(x) and next x=2` have the same meaning, even if we change the order of statements.

_What about foreach?_

We explicitly wanted to avoid a worst-case of having a _foreach_ with no _while/for_, as it doesn't fully convey the procedural style. A _foreach_ is less general; it works for the simplest of cases but requires a custom iterator for everything else. Merely providing _foreach_ is akin to implementing a _map_ and then not providing recursion; it doesn't convey the functional paradigm very well.

Changing alias with ! [todo]
--

```javascript
!x=x+2
```

This may be considered syntax sugar for the common pattern,

```javascript
x2=x1+2
```

[Note: ! is not implemented as of 0.33, although _init_/_next_ is to some extent but we still consider it to be in experimental stage.]
