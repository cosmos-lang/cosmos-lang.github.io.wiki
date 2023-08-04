Our approach to objects highly mirrors that found in prototypal languages where an _object_ is literally a _table_ and can in some ways be used similarly.

In particular,
* Objects are opt-in.
* Existence of objects does not conflict with usage of tables as a dictionary. 

It was our intent that the programmer does not have to use the paradigm and that tables can still be used separately.

```javascript
require('object', Object)
update=Object.update

Ship={
	x=1
	y=1
	rel move(this,x,y,this2)
		update(this,{'x'=x and 'y'=y},this2) //this2=this+{'x'=x and 'y'=y}
}

ship=Object.create(Ship)
print(ship.y) //1
shipAfterMoving=ship.move(1,2)
print(shipAfterMoving.y) //2
```

The method `Object.create` essentially marks a table as an 'object'. Typically, a parameter `this` or `self` refers to the object itself and is hidden in further calls.

The Intuition
--

Much like logic programming, object-oriented programming is often accompanied by an intuition. There's something the code tries to represent and a mechanical approach by which it does so.

`ship=Object.create(Ship)`

A ship is created with the _create_ relation. This ship is modeled after a class or prototype Ship.

In classical OOP, the class represents an ideal ship. This corresponds to our table _Ship_ and it may be said that our variable _ship_ is an instance of _Ship_. Different ships may deviate from this ideal ship-they may have different properties.

In modeling the ship, we decided on its related properties--namely, its _x_ and _y_ coordinates indicating its position, and associated methods--a _move_ relation that may represent the ship sailing.