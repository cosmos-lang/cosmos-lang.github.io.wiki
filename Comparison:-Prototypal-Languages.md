As a prototypal scripting language
--

Cosmos provides some support for usage as a prototypal scripting language, akin to _Lua_ or _JavaScript_.

What this means in practice is simply that it has specialized syntax for dictionaries.

```lua
person = {
	name='allison'
	age=23
}
```

Or...

```lua
person = {name='allison' and age=23}
```

Immutable data structures
--

...

Tables as modules
--

The code below uses prototypal-style programming to encapsulate the relations _human/mortal_ in a module.

```lua
module_={
	rel human(x)
		x='socrates'
		
	rel mortal(x)
		human(x)
}
export(module_)
```

The syntax sugar and whitespace avoids a lot of tedious work,

```
table.new(module0)
table.set(module0,rel human(x) x='socrates';, module1)
table.set(module1,rel mortal(x) human(x);, module_)
export(module_)
```

