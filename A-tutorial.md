# A tutorial

## Starting

```js
require('space',sp)

sp.init(600,450)
function main()
	while(true)
		//drawing
		sp.rect(0,0,50,50)
		//refresh screen
		sp.refresh()
		//other
		sp.get(_)
main()
```

First, _init_ initializes the library with a 600x450 window.

It's good practice to make a _main_ function in which to encase the loop for our game (or simulation, UI, etc).

In _main_, we use `sp.rect(0,0,50,50)` to draw a rectangle and then refresh the screen. We'll get to `sp.get` later.

See: [what is a relation?](../quickstart.html)

## Moving a Rectangle

```js
function main()
	init x=0
	while(true)
		//drawing
		clear()
		sp.setRGB(0,0,0)
		sp.rect(x,0,50,50)
		sp.refresh()
		//get events
		sp.get(_)
		sp.delay(50)
		//update
		next x=x+1
```

Now, we set the rectangle to move by 1 pixel each time. It's important to `clear` the area to be drawn and then `refresh` to get the result in the screen. We also set the RGB value of the rectangle.

For good measure, we use `delay` to give some time between each loop.

## Declarative programming

Our framework is unique in that it uses _logic programming_ and _temporal logic_.

As a logic programming framework, actions have to be described. 

```js
function main()
	init x=0
	while(true)
		...
		next x=x+1
```

Hence, we state that our rectangle's _x_ coordinate starts at 0 and that the number increases by 1 each time. This is easily done with the `init` and `next` keywords.

## About

Cosmos and Space is open-source. Anyone can contribute to the project. It's given without any warranty.
