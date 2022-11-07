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

Negation-by-delayal
--

Historically, LP languages of the kind have implemented negation through negation-by-failure.

This was widely considered a mistake. This has highly limited experimentation with logic programming, as two operators were rendered mostly unusable. Any interested reader may look up its working and inherent problems.

Therefore, Cosmos currently uses the next best implementation; negation-by-delayal. The evaluation of a statement _not p(x)_ is delayed until the parameters of _p_ are instantiated. If the statement is a simple arithmetic equation, it's reversed, e.g. _not x<=1_ becomes _x>1_.

Conditionals sometimes make use of negation and thus may delay evaluation.

Despite limitations, we consider this is an improvement over negation-by-failure. Constraints also work within these limitation and even our simple implementation may be considered _sound_. Simply delaying is preferable over giving a wrong result. Programmers who want to keep the style functional/imperative will still get the expected; as parameters in a boolean expression are always instantiated in functional/imperative programming, _p_ will immediately be evaluated.

Logic programmers also have the option of implementing negative statements manually or implementing their own negation in an appropriate module, perhaps as a _non_ operator.

Still, the workings of _not/if_ are up-to-change.

We'll listen to proposals for an improved _not/if_ and might consider it after considering tradeoffs.

_Example_

```
> not p(x) //delayed
| true
> not p(2)
| false
```

The statement _not p(x)_ was only deemed true as a matter of course. We're in fact delaying the evaluation of _p(x)_ as _x_ is not instantiated. Meanwhile _p(2)_ is without a doubt true, making _not p(2)_ false.
