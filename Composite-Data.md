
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

Getting the Elements of a List
---

A common operation is to get the _first_ element in a list, along with the _rest_- the remaining, which itself is a new list. These are sometimes called the head and tail of a list.

```javascript
l = [1,2,3]
list.first(l, head) //head is 1
list.rest(l, tail) //tail is [2, 3]
```

This is a common pattern in declarative programming, and as such there's even a special syntax for it.

```javascript
l = [1,2,3]
l=[head|tail] //head is 1 and tail is [2, 3]
```

The term `[x|y]` is very different from `[x,y]`- the latter is a list with two elements. The former is any list.

Lists as Functors
---

Lists are implemented in terms of the functor Cons. These lists are identical:

```javascript
l = [1, 2]
l = Cons(1, Cons(2, Cons))
```

Data Structures in Cosmos
---

The default data structures provided by the language have been chosen to address a common pattern. Declarative languages, specially old ones, traditionally focus on functor-like data (lists and functors) over table-like data (tables/dictionaries, arrays, objects). Conversely, imperative languages will ignore lists and functors.

The above is only a general observation. It doesn't mean declarative languages have no dictionaries. However, they often lacked dedicated syntax for them, documentation, etc. There's a clear bias and such a bias can influence how programmers use a language.

The goal was to supply structures for any style of programming. A programmer can use tables much like they would in an imperative language, but they can make use of functors aswell.

Because of their extensive use in declarative/imperative languages, functors and tables have been chosen to be important data structures in cosmos. Needless to say, the programmer can use those to implement their own structures as is the point of user-made libraries.

Why Tables?
----

As a prototypal language, tables are much like _JavaScript Objects_ and _Lua tables_ of the same name.

Tables in prototypal languages can fulfill a number of uses and are highly useful,

* They can simply be used as dictionaries.
* They can be used as modules, arrays or objects.
* They have been the basis of description languages (aka JSON).

Cosmos is a declarative language, however, and differs in that such structures are immutable. 

Tables
----

Tables (also known as maps, dictionaries, etc.) are structures that map keys to values.

```javascript
Table t = {x=1 and y=2}
table.set(t, 'a', 1, t2)

print(t) //{'x': 1, 'y': 2}
print(t2) //{'x': 1, 'y': 2, 'a': 1}
```

Arrays
----

Arrays are tables that use numbers as keys.

```javascript
t = {1,'a'}
print(t) //{0: 1, 1: 'a'}
print(t[1]) //'a'
```

A Practical Example
---

Let's represent a person using tables.

```lua
person = {
	name='bob'
	age=23
}
```

We can now access the fields of our person with the following syntax,

```javascript
//access properties
print(person.age) //23
print(person['age']) //23
```

Table syntax
---

Tables have the same syntax as the rest of the language, so that whitespace rules still applies. 

```javascript
t = {
	rel p(x)
		x=2
	y=1
}
```

This syntax is specially useful when making modules or objects (in which case _p_ is a method and _y_ is a property).

It's possible to, for example, move relations to or out of a table at any point.

This is shorthand for,

```javascript
t = {'p'=rel(x) x=2; and 'y'=1}
```

What we've done is,

1. Assign an anonymous relation to field _'p'_,
2. Assign 1 to field 'y'. 

Note that keys are automatically converted to _strings_.
