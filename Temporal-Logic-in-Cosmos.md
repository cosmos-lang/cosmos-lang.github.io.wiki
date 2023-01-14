
while
----

Let's present a rather novel feature of our language-_temporal whiles_.[1]

We've been thinking about trying the relatively unknown field of _temporal logic programming_ for a while. We weren't sure how or why to do it though.

That's when we noticed it makes for a pretty readable _while_ statement.

```javascript
init x=1
while(x<6)
	next x=1+x
	print(x)//1,2,3,4,5
print(x)//6
```

Cosmos is now a _temporal logic language_.

How?
---

As a logic language, the statement,

```javascript
x=x+1
```

is usually a contradiction. If x is 2, we get,

```javascript
2=2+1
```

This is clearly wrong. Hence, there's to be a catch if we're making a _while_ statement-where the above is common.

Enter Modal Logic
--

Temporal logic is a logic made to talk about time. Of course, this can be done in regular logic aswell. A statement typically happens within a given time. We could say "Aristotle is always a human" with an _always_human_ relation. Temporal logic instead makes a modality- _always_ would become its own operator.

We currently only make use of two operators from temporal logic-_next_ and _first_ (which we renamed to _init_).

* first: a statement is true in the first moment in time.
* next: a statement will be true in the next moment in time

This actually makes for a good declarative alternative to the procedural _while_-we were initially going to make something similar to the special operator `!` from mercury. It's convenient that the word _while_ in itself implies time.

The statement `next x=x+1` states that _x_ will become _x+1_ in the next moment (which naturally is interpreted to mean the next loop), i.e. its value will be increased by 1. It's implied the result is the final value of _x_.[2]

[1] The closest analogue is perhaps the language Chronolog, which implements fibonacci
[as follows](https://prnt.sc/L0AgOpEPVUk9). Or perhaps Tempura.

[2] The _while_ statement is implemented with the semantics of our default conditional. As such, the behavior will change depending on whether you're in function or relational mode.
