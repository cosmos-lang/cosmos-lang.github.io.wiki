As an example, we'll implement a simple tic-tac-toe game with user input.

How to represent the board
--

A few choices are,

1. An array.
2. A list.
3. An array of arrays, etc.

We choose a single array with _get/set_ relations to modify and access.

Since this is a game played on a 3x3 board, the choice won't heavily impact the performance, and you can change later by changing its _get/set_ relations.

```javascript
range=math.range

_board={' ',' ',' ',' ',' ',' ',' ',' ',' '}

rel set(o,o2,x,y,e)
	i=x+(y*3)
	table.set(o,i,e,o2)
	
rel get(o,x,y,e)
	i=x+(y*3)
	e=o[i]
	
rel empty(board,x,y)
	get(board,x,y,' ')
```

As we use a single array, a calculation is made to convert coordinates like x=0, y=1 to the element numbered 3 in the array.

If you _get_ the string `' '`, naturally it means the board is empty.

Drawing the Board
--

```lua
write=io.write
rel draw(board)
	init i=0
	while(i<3)
		init j=0
		write('|')
		while(j<3)
			tile=get(board,j,i)
			write(tile)
			write('|')
			next j=j+1
		write('\n')
		next i=i+1
```

The board is drawn in a typical procedural fashion using while-statements, so that it draws tiles and columns from 0 to 2. Tiles might be either ' ', 'X' or 'O'.

The idiom `write=io.write` gets the relation `write` directly from module `io`.

```javascript
rel full(board)
	for(x in board)
		x!=' '
	
rel win(board,piece)
	case
		some(col in range(0,2))
			get(board,0,col,piece)
			get(board,1,col,piece)
			get(board,2,col,piece)
	case
		some(line in range(0,2))
			get(board,line,0,piece)
			get(board,line,1,piece)
			get(board,line,2,piece)
```

It's easy to see if the board is full (aka. every square has been filled by a piece, the game can't go on and may be a draw) by checking that every tile is not _empty_.

We may also see if a board is won by checking that a full line or column has been filled. We are back to declarative programming and we may read the whole as,

```
It's a win if either,
There's _some_ column such that every tile in it has a piece,
There's _some_ line such that every tile in it has a piece,
```

This leaves checking diagonals and so on.

```
	case //check the 0-2, 1-1, 2-2 diagonal
		for(pos in range(0,2))
			get(board,pos,pos,piece)
	case //check the remaining 
		get(board,2,0,piece)
		get(board,1,1,piece)
		get(board,0,2,piece)
	piece!=' '
```

We may end with the declaration that `piece!=' '`. That is, we'll not declare a win for a player if the piece found is the empty tile.

However, in this example we call _win_ with an argument for piece, so that in any case it won't spot the empty tile.

```
rel move(board, p, board2)
	p.ai(board, x, y)//todo get(p,'ai') not checked
	set(board,board2,x,y,p.piece)
	
function game(board,p1,p2,turn)
	if(win(board,'X'))
		io.writeln('X won!')
	elseif(win(board,'O'))
		io.writeln('O won!')
	elseif(full(board))
		io.writeln('Draw!')
	else
		io.writeln('')
		io.writeln(str('turn '+turn))
		once move(board,p1,board2)
		//wait()
		draw(board2)
		game(board2,p2,p1,turn+1)
```

You may see the full code at the URL: https://pastebin.com/n1ByALVd