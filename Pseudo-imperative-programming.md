
Pseudo-imperative programming
--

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

Time in while-expressions
--

A _while_ statement commonly relies on the truth value of its condition. It's executed repeatedly if the condition is _true_, and stops when the condition is false. However, it's typically unthinkable for a statement in a LP language to change truth values. A condition like 1=1 would simply render the while-statement redundant. Thus, we introduce a notion of time.

It's common sense that the truth of a statement in natural language may change over time.

```
Allison resides in London.
```

Such a statement is true until the person moves out.

Thus, we make use of a few operators from temporal logic[1]. Temporal logic is a logic made to talk about time. This makes it easier to understand such expressions declaratively.

* _init:_ a statement is true at the first moment in time.
* _next:_ a statement will be true at the next moment in time.

For example, a statement `next x=2` states that _x_ will become _2_ in the next moment (which naturally is interpreted to mean the next loop). `init x=1` then says the initial value is 1.

_Logic/declarative interpretation_

while(A) P: P is true while A holds.

_Procedural interpretation_

The condition is evaluated. If true, the body is then evaluated; after that, any temporal variables are updated and the process repeats. If not, the loop ends and the expression is deemed true.

As it has a condition, _while_ has similarities to _if_. The same optimizations are applied and the behavior is similarly changed depending on whether we're in relation or function mode (see Static Checks).

[1] Note that the temporal logic operator _first_ has been renamed to _init_ and _while_ in itself is a temporal expression akin to _until_.
