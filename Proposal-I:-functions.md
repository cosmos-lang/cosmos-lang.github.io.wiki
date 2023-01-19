Proposal I
--

We're writing this page to better clarify our idea of the _function_ mode.

A function simplifies modes and the tedious task of writing mode declarations, provides an abstraction that's immediately understandable and helps keep code pure (by abstracting impure operators) all at once, possibly allowing for optimizations.

The basic idea is there but we've to expand on its exact working. We also think there's a leeway on how functions could work. Hypothetically, a Cosmos-inspired language might adopt the idea of function in more or less strict ways.

2-arguments
--

```javascript
fun fact(x,y)
	if(x=0)
		y=1
	else
		y=x*fact(x-1)
```

A factorial is an easy case as your typical 2-arguments function. It can easily be assumed that its mode is `Relation In Out`.

It can perhaps be optimized to a single function that accepts `Relation In Out`, but we'll overlook this option since the language is only a transpiler. As a transpiler, a function compiles conditionals to _committed-choice_. However, one will note that this lets it be used with mode `Relation Out In` or even `Relation In In`. These would require multiple functions, which we'd maybe prefer to avoid if we're making functions for optimization purposes.

We propose to delay evaluation until either x or y is instantiated. Note that a different option would be to statically issue an error.

We've a good argument for this. If factorial was made into a function due to being a bottleneck, the delay check may be done only once-it doesn't have to be done in the recursive call. We keep pure relational programming and the optimization is still possible.

Options include,

* Statically issue an error.
* Delay evaluation.
* Compile to a single function.
* Compile to two/three functions.

3-arguments
--

We looked into nu-Prolog for an example of a typical 3-argument function. Nu-Prolog is old but one of the few sources on improving the pure aspects of Prolog, specifically on making use of its delayal mechanism. If there are any sources more up-to-date than nu-Prolog, let us know.

See https://prnt.sc/hjSLojBAfhXL.

```javascript
fun concat(l1,l2,l3)
	if(l1=[])
		l2=l1
	elseif(l1=[a|b])
		l2=[a|d]
		concat(l1,l2,l3)
```

Here an interesting thing to note is that we needed an extra conditional. This is because a function should not fail. _A comparison done with an instantiated parameter l1 needs to be encased in a conditional in case it fails._ An output parameter, however, like l2, doesn't need this since unification involves no comparison. However, since it uses commited-choice and there are no other options for a list, both of our examples are the same.

Note that l2 is assumed to be In. Ideally, a function will assume the initial parameters are In and the last one is Out. However, the user will have the option to override this to make functions with multiple Out parameters.