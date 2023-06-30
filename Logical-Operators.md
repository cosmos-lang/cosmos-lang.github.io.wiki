# 1. Statements

# 2. Operators

and/or
---

In a logic language, these operators are more important than they may first seem. They are not only logical operators, they describe the flow of a logic language.

```js
> x=1 and 2=y
| x = 1 and y = 2
> x=1 or 2=x
| x = 1
| x = 2
```

But more than that, OR introduces non-determinism to the language. The interpreter may give more than one "answer" for statements joined by OR.

As long as a valid interpretation for the statements holds, the interpreter will reply with an "answer".

(It may be said that these operators are short-circuiting, since the second statement of OR/AND may not be evaluated if the first is sufficient to determine the truth value.)

Case statements
---

Because _and_ and _or_ are so important, they can also be written using _case_ or its alias _cond_ with the same meaning.
```js
//this is equivalent to ...
//(x=1 and y=1) or 2=y
case
	x = 1
	y = 1
case
	y = 2
```

Truth constants
--

It's possible there's no answer to be found, in which case the interpreter will give _false_ as the answer.

```
> x=1 and x=2
| false
```

The two truth constants are _false_ and _true_.

```
> true
| true
> false
| false
```

Any answer besides _false_ is implicitly a true answer, even if the interpreter doesn't reply with _true_, i.e. `x=1` is seen as true by the interpreter.

Such statements can be used as placeholders.

```
rel p(x)
	true
```

We've not made the code for our relation _p_ yet; therefore we use the statement otherwise redundant _true_ as a placeholder.

Logical and procedural interpretation
--

Statements may be said to have a logical and a procedural interpretation. The latter describes how our program is _run_ as it's evaluated by an interpreter, aka the machine-based explanation. 

The programmer may determine a statement such as `x=1 and x=2` to be _false_ simply because it's mathematically inconsistent; this is the logical/declarative interpretation.

_Logic/declarative interpretation_

A and B: Both A and B are true.

A or B: Either A, B or both are true.

_Procedural interpretation_

A and B: A and B are both evaluated, in sequence.

A or B: A is evaluated. If that fails, B is evaluated.

A more complicated example
--

Let's evaluate `(x=1 or x=2) and x!=1`.

1. x=1 is evaluated.
2. x!=1 is then evaluated.
3. (From 2) x=1 doesn't hold.
4. Therefore, we go back and evaluate x=2. (Backtracking occurs.)
5. Both x=2 and x!=1 now hold.

```javascript
rel p(x)
    x=1 or x=2
    
rel main()
	p(x)
	x!=1
	io.writeln(x) //2
main()
```

The above code operates on a similar principle. `(x=1 or x=2)` is encoded by `p(x)`. Since `x!=1` holds, the program will print 2.

When examining the program procedurally, we see that a program may go back to an early or-stm to ensure correctness. This is called backtracking and it's said that an or-stm creates a _choice-point_.

# 3. Extra Operators

Operators
----

Adding to our repertoire, we have _if_ and _not_.

These operators are meant to represent statements in the form,

`If X, then Y.`

`If X, then Y, else Z.`

`not X.`

Which are common in logic and show up in practical programming.

It's possible for an if-stm to be accompanied by an else-clause. An else-clause is evaluated when the condition doesn't hold.

These are examples of their uses,

not
--

```lua
> not 2=2
| false
> not 1=2
| true
> not x=2
| x!=2
> not true
| false
```

_Logical interpretation_

The negation of A is false when A holds, and true when A doesn't. 

if-stm
--

```
> if(x=1) a=2;
| x=2 and a=2
| true
> if(x=1) a=2 else a=1;
| x=2 and a=2
| a=1
> if(false) x=2 else x=1;
| x=1
```

```
if(true)
	print('condition is true')
else
	print('condition is not true')
```

_Logical interpretation_

`if(A) B else C; <==> (A and B) or (not A and C)` 

`if(A) B; <==> (not A) or B`

_Procedural interpretation_

An if-stm will apply the _reif_ optimization if possible. See Optimizations.

Otherwise, the following is true.

`if(A) B else C;` is expanded to `(A and B) or (not A and C)`.

`if(A) B;` is expanded to `(A and B) or (true)`.

An if-stm that's _not_ if-else will also avoid any use of _not_.

Negation-by-delayal
--

Although the working of _or/and_ is simple, there's still some debate on the ideal way to implement negation (and consequently conditionals, which make use of them). There's to our knowledge no perfect way to deal with the mechanism of logical negation when its argument is not ground, i.e. fully instantiated. The statement _not p(2)_ is easy to evaluate but _not p(x)_ has to delay evaluation until _x_ is ground and give an empty _true_ (or _unknown_) result.[1] This might change in the future if alternatives show up, otherwise it'll become our implementation.[2]

In summary,
1. If the statement is simple inequality, it's reversed, e.g. _not x<=1_ becomes _x>1_.
2. If the statement is akin to _p(x)_, evaluation of _p_ is delayed until _x_ is ground.
3. In a if-stm, if the condition is simple equality, e.g. _x=1_, the _reified if_ optimization is used. This incidentally avoids any use of _not_.

Delaying a statement may at times cause problems, which is why a few alternatives are offered.

_functions_

Typically, in a procedural language, the problem is avoided entirely by not allowing non-grounded variables.

```
function q(x)
	...
	if(not p(x))
		...
q(2)
```

In summary, the programmer might encase use of _not_ inside a function (see [[Static-Checks]]). A function will use procedural mechanisms for both _not_ and _if_. The compiler will ideally check if parameters are ground.

_manual implementation_

It goes without saying but logic programmers have the option of implementing negative statements manually.

```
rel is_two(x)
	x=2
rel non_two(x)
	x!=2
```

A relation _non_two_ is implemented manually as a negation of _is_two_.

The `when` operator provides a simple expansion. `when(A) B else C;` is expanded to `(A and B) or C`.

```
when(x=2)
  y=2
else
  non_two(x)
```

`when` will not attempt any optimizations, so it can be used whenever (1) you want to manually provide the negation, or (2) you want a simple alternative to the `case` as both simply expand to `and/or`.

[1] This is the MU-Prolog approach. _"If a MU-PROLOG program returns some answer, you can be confident that it is correct."_ - An Introduction to MU-PROLOG.

[2] On the todo list is allowing the user some form of constructive negation and error-checking functions.

Optimizations
--

The _reif_ or _reified if_ is applied when the condition is a simple equality involving atomic operands[3]. This is done so as to avoid unnecessary use of non-determinism.[4]

Note that conditions like `x<0`, `x=p()` or `x=t.y` will not work with the optimization.[5]

See `fact` below.

```
rel fact(x,y)
	if(x=0)
		y=1
	else
		y=x*fact(x-1)
```

[3] This is done so as to work with the native implementation of _reif_.

[4] See indexing dif/2.

[5] The latter needs to _access_ an element 'y', the former is syntax for `p(x)`.