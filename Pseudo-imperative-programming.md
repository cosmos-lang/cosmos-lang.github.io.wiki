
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

In the procedural paradigm, code is like a recipe with instructions to be read by the machine. Typically statements such as _if/while/for_ may be used to control the flow of instructions. Variables are not mathematical variables but more like _slots_ or _cells_ that we change with a _set_ instruction.

Pseudo-imperative programming
--

Cosmos is a multi-paradigm language of sorts and aims to provide some support for a procedural style of programming.

It may seem brazen to introduce what seems like procedural programming when the language seemed to be wholly declarative as of a chapter ago. However, what we said in our section for Data Structures still holds true. Cosmos is a multi-paradigm language of sorts and we want to support a variety of programming styles.

Such code is invariably self-contained, so that we do not truly believe it to be imperative. Use of such expressions will not make it an impure relation. Hence, pseudo-imperative programming.

One may think of it as temporarily falling back to procedural programming to get a result that you may then use in declarative code.[1]

Alternatively, the user may think of it as a limited form of temporal logic which is where the idea of using _next_ as an operator comes from (in contrast to _let/set_) which we believe gives it a better declarative reading.[2] In that case, a loop is interpreted to mean a moment in time.

[1] We also explicitly wanted to avoid the worst-case of having a _foreach_ with no _while_, as it is less general. Merely providing _foreach_ is akin to implementing a _map_ and then not providing recursion; it doesn't convey the functional paradigm very well.

[2] Note that the temporal logic operator _first_ has been renamed to _init_ and _while_ in itself is a temporal expression akin to _until_.

init/next in while-expressions
--

`next x` refers to the value of x in the next loop and `init x` is read as the initial value of x. Afterwards, any mention of `x` refers to its final value. As the value of x changes, we may see it as a temporal variable.

```javascript
init x=1
while(x=1)
  p(x)
  next x=2
```

_Logic/declarative interpretation_

while(A) P: P is true while A holds.

Or,

P is true until not-A is true.

_Procedural interpretation_

The condition is evaluated. If true, the body is then evaluated; after that, any temporal variables are updated and the process repeats. If not, the loop ends and the expression is deemed true.

As it has a condition, _while_ has similarities to _if_. The same optimizations are applied and the behavior is similarly changed depending on whether we're in relation or function mode (see Static Checks).

Boilerplate code
--

The temporal operators do have an advantage in that they're monotonic. `next x=2 and p(x)` and `p(x) and next x=2` have the same meaning, even if we change the order of statements.

This syntax also has the effect of removing excessive creation of temporary variables and boilerplate code.

```javascript
case
 x2=2
case
 x2=x //boilerplate code
```

In the second branch, we needed code simply to say the value of _x2_ remains the same as _x_. 

```javascript
case
 next x=2
case
 true
```

When using _next_, it's implicit that the value keeps being the same if there are no _next_ statements. Neither do we need to make a variable _x2_.
