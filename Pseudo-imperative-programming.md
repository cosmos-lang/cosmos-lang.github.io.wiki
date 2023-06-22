
Procedural programming
--

The aim of our following constructs is naturally to allow the user to program in a style that's natural in procedural programming, an imperative style programming, although in a self-contained manner. The procedural interpretation of our _while_ statement thus clearly mimics the _while_ statement of procedural languages. This allows the user to try a variety of programming styles even while keeping the code's logic or functional properties.

_Imperative programming: code is a recipe of instructions. The interpreter will execute these instructions in order. Variables are cells that can be set to different values._

_Procedural programming: in addition to the above, code may contain control structures such as 'if' or 'while' that change the flow of execution._

while
----

Here is an example of a _while_ construct.

```javascript
init i=1
while(i<6)
	print(i)//1,2,3,4,5
	next i=1+i
print(i)//6
```

The code will successively write every integer from 1 to 6.

_Logical interpretation_

The body in a _while_ statement is true while the condition holds. If the condition A is true, then B holds, and remains so while A holds. Conversely, B is true until A stops holding.

_Procedural interpretation_

The condition A is tried; if it holds, execution proceeds to the code in B, if not, leave the _while_ statement. This is repeated until the condition doesn't hold.

Temporal variables
--

For lack of a better term, let's call _i_ a temporal variable. It's fitting, if we think of it as a variable for which the value changes over time. These expressions are relevant for a temporal variable.

_init i_: the initial value of the variable.
_next i_: the value it'll hold in the next loop or iteration.

The term _i_ by itself is then the current value, or, if no loop exists, the final value.

In the context of a while statement, we're saying there's a _next_ point in which a different value will be held. In our example, the variable is increased each time, meaning that the condition eventually stops holding.

for
---

The classic for-statement is simply an extension of the _while_ statement. It's perhaps not necessary, but we thought best to include it.

```javascript
for(init i=1; i<6; next i=1+i;)
	print(i)//1,2,3,4,5
print(i)//6
```

The only difference is that we made the parts of code concerned with iteration clear by placing them separate from the body; our variable iterates from 1 to 5, increasing by 1 each time, and it is written.

Generic for
---

A simple way to do so is also by using a generic mechanism.

```javascript
range=math.range
for(x in range(1,6))
	print(x)//1,2,3,4,5
```

The relation _range_ is used to iterate through 1 to 6.

```javascript
for(x in [1,2,3])
	print(x)//1,2,3
```

We may also incidentally move through any data structure in such a way, as long as an iteration mechanism is provided for them.

Some
---

It's curious that we started by mimicking procedural languages, and arrived at a way of expressing what are essentially logic idioms. Consider,

```
for(x in l)
	human(x)
```

```
some(x in l)
	human(x)
```

This expresses that _all x are human_ or _some x are human_, respectively.


|Operator | Idiom
--- | --- |
|for| _"For all x, x is y"_ (All X are Y.)
|some| _"There is at least one x, such that x is y"_ (Some X are Y.)

Some examples may illustrate the idea.

```javascript
>for(x in [1,2,3]) odd(x)
| false
>some(x in [1,2,3]) odd(x)
| true
>for(x in {1,1,1}) x=1
| true
>some(x in {2,1,1}) x=1
| true
```

Note that our constructs are declarative only as long as we use declarative statements. A lot of our examples are in fact procedural, and we allow some amount of procedural programming in the language such as _print_, which is essentially procedural as it's a command that performs I/O. Some programmers worry too much about forbidding any kind of procedural programming in a declarative language when it's not possible to do so-although more declarative ways of doing I/O exist for those interested.