
Functors
----

We start with a declaration.

```
functor(F, Functor)
```

By using the special relation _functor_, we declare that _F_ is a functor, or rather, it's what will be used to make functors. We can now make functors with the name/label _F_.

```
F(1, 2) = F(1, a)
print(a) //2
```

Functors are a kind of composite data. They are what some languages call a _tuple_.

If `1` or `'hello'` is a single value, `F(1,'hello')` is a value made from combining both. 

We made two functors. Since they are equal to each other, we can also conclude that its values are. Hence, `a=2`.

A Practical Example
---

Let's say we want to represent a person in our program. We could just make a functor `Person`.

```
functor(Person, Functor)
```

We can now make our first person.

```lua
bob = Person('bob', 23)
```

We have made the convention that the first two fields of `Person` stand for name and age, though if needed we could have included more fields. This allows us to make programs about one or more persons!

This is not the only way we could represent a person, of course. Cosmos™ has _objects_ aswell, which are very similar in that sense! We'll cover them later.

Tuple
---

If we simply to group things together, any functor is enough. We may use a _F_ or _Tuple_ functor for this.

```lua
> Tuple(x,1) = Tuple('x', y)
| x='x' and y=1
```

Lists
---

A list is another kind of composite data. Let's say we want a list of things. This can easily be done with the syntax,

```javascript
l = [1, 2, 3]
```

We've made a list with the values 1, 2 and 3.

There are operations we can make on lists. We can add, subtract or search for elements within it. These can be found in module list.

```javascript
l2 = list.push(l, 55)
io.writeln(l)  //[1, 2, 3]
io.writeln(l2) //[1, 2, 3, 55]
```

If we _push_ value 55 into l, we'll get a new list l2 with elements.

```javascript
l = [1,2,3]
list.first(l, head) //head is 1
list.rest(l, tail) //tail is [2, 3]
l=[head|tail]
```

A common operation is to get the _first_ element in a list, or the _rest_- the remaining, which itself is a new list. These are sometimes called the head and tail of a list.

This is a common pattern in declarative programming, and as such there's even a special syntax for it.

`l=[head|tail]`

The term `[x|y]` is very different from `[x,y]`- the latter is a list with two elements. The former is any list.

Lists as Functors
---

Lists are implemented in terms of the functor Cons. These lists are identical:

```javascript
l = [1, 2]
l = Cons(1, Cons(2, Cons))
```

