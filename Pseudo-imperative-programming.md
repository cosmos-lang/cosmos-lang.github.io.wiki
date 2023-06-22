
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

Procedural programming
--

The aim of our construct is naturally to allow the user to program in a style that's natural in procedural programming, an imperative style programming, although in a self-contained. The procedural interpretation of the code thus clearly mimics that of the _while_ statement of procedural languages. This allows the user to try a variety of programming styles even while keeping the code's logic or functional properties.

_Imperative programming: code is a recipe of instructions. The interpreter will execute these instructions in order. Variables are cells that can be set to different values._

_Procedural programming: in addition to the above, code may contain control structures such as 'if' or 'while' that change the flow of execution._