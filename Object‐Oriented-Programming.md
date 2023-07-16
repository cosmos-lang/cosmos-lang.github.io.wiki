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