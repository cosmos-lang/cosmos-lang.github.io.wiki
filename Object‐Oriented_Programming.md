Our approach to objects highly mirrors that found in prototypal languages where an _object_ is literally a _table_ and can in some ways be used similarly.

In particular,
* Objects are opt-in.
* Existence of objects does not conflict with usage of tables as a dictionary. 

It was our intent that the programmer does not have to use the paradigm and that tables can still be used separately.

```javascript
require('object', Object)
require('table', update)

Dog={
	x=1
	y=1
	rel bark(this)
		print('bark')
	rel move(this,x,y,this2)
		this2=this+{'x'=x and 'y'=y}
}

dog=Object.create(Dog)
dog.bark()
print(dog.y) //1
dogAfterMoving=dog.move(1,2)
print(dogAfterMoving.y) //2
```

The method `Object.create` essentially marks a table as an 'object'. Typically, a parameter `this` or `self` refers to the object itself and is hidden in further calls.