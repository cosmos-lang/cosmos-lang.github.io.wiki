Constraint Logic Programming (CLP)
---

Arithmetic statements are converted to constraints when possible.

```
//this program fails
//as the statement/constraint 'x>5' is contradicted later by 'x=1'
x>5 
x=1
```

In general, a statement or assertion in Cosmos holds true until proven wrong. In a sense, it's the same as what relational programming already does with equality-except it's applied to the rest of arithmetic operators.

* `x>5` holds true until a statement like `x=1` disproves it (_x_ is instantiated to a value below 5).
* `x=1` holds true until `x=2` or `x>1` disproves it (_x_ is either instantiated to 2 or above 1).

_Logic interpretation_

An arithmetic statement or definition holds true until proven otherwise.

_Procedural interpretation_

The constraint system takes care to store relevant statements as _constraints_. If the system sees that a stored constraint was contradicted, evaluation may fail.

How do we implement arithmetics?
---

* Floating-points only.
* CLP for reals.

There are many known constraint systems. However, most would not work well as the default arithmetics. CLP(FD) is limited to integers. Thus, Cosmos uses CLP for Reals[1].

The decision to use floating-points as the default number type has worked fine for quite a few scripting languages. For a high-level logic-based scripting language, it's not particularly an issue. Furthermore, we avoid the more pressing issue of mixing constraint systems.

However, one can use other systems by calling the host language.

[1] As far as we know, CLP for Reals goes back to Prolog III. See http://prolog-heritage.org/en/ph30.html. Many advances in LP that we use were already proposed in Prolog III and NU-Prolog.

How does it differ from common languages?
---

In a regular language, `x>5` would fail if _x_ is not instantiated.

If _x_ is instantiated, it should behave the same as any non-CLP language. This is also important; you're still able to opt-out of CLP by simply instantiating variables. This is partly what motivated us to have CLP as the default arithmetics.

Although there are quite a few CLP libraries around, even constraint languages usually default to classic arithmetics. Classic arithmetic is impure. In a sense this is like begging the user to make programs that are impure in a relational sense, i.e. incorrect. Thus our exploration of CLP arithmetics. A relation in our language should be pure by default.

Adding strings
--

It's possible to concatenate string types using addition. This usually requires the function _str_ (see section below).

```
s='1'+'b'
print(s) //'1b'
```

Coercion and Casting
--

Let's do some addition.

```
x=1+y
s=''+s2
print(x) //1+y
print(s) //''+s2
```

Because the addition is done with an uninstantiated variable, the result is a stray arithmetic expression, `1+y`. 

Such expressions are usually taken care of by the language, but in case they aren't, you can force them with special functions _num_ and _str_. This will turn any stray arithmetic expressions into a simple number or string. If it's not possible to turn them into an atomic expression, a runtime error is given. This is akin to _casting_ in procedural languages.

```
print(num(x)) //this will lead to a runtime error, as y is not known
```

The same will happen to `str(s)`.

The function _int_ also converts any floating-points to integers. This is usually done for interaction with host languages.