## February 9th 2018 
Jonathan writing...

Had lunch with Pippin... we have agreed to approach this as a "rational" hybridization experiment in which the two models to merge are Chess and Rogue (the original... or as original as possible. We should probably do some work to find an actual "original" version). The process will be to map out all the relevant design aspects of both games and for each decide from which model to draw, or whether we need to come up with an actual hybrid feature. These two sets of features should constitute a "hybridization matrix" that will in fact correspond to the design space of this hybrid. _Chogue_ will be one possible trajectory within that space, a series of decision within a finite set of possibilities.

My current purpose is mostly to complete the framework with working chess **pieces** (as we've pretty much established to choose chess pieces over rogue pieces -- this decision should be documented somewhere). We still need the kings (easy) and pawns (a bit more complicated because of the special rules: move twice on first move, eat in diagonal, and queen when reaching the end).

We were also keen on keeping a single screen for the whole **game world** (as in Rogue and Chess). I checked the text mode standards for Rogue era computers and judging from screenshots it seems quite clear that it follows the 80x25 characters standard. In our current framework, this seems too much to fit in one screen and has a very unbalanced ratio for square cells (chess cells). Characters are not squares, they are higher than large. For now, I've settled to the other standard of 40x25 which also feels quite big. Perhaps this will change when the game world is made of smaller room interconnected with corridors (rogue-like).

## February 11th 2018 
Jonathan writing...

I've implemented a Level1 scene with a basic chessboard and the usual chess layout. The point was to decide on a **turn-taking** mechanic. The options were:

1) All black pieces play once, then all white pieces play once (rogue style arguably, considering Rogue is 1 against all)
2) Black plays one piece of their choice, white plays one piece of their choice (chess style)

I've implemented the chess option. This required some more AI for the computer to decide which piece to play. It looks through all pieces, sees if any can take the king, if not if any can take a piece, if not move one as close to the king as possible (could be the one closest to the king, currently, it's the first one I guess)

We can also test this scheme in the LevelGen scene which plays very differently now that black only plays one piece, and it usually looks really dumb because it doesn't play a piece close to the human king necessarily (probably to fix)

I've also enforced that same color pieces are not good to take.

I'm starting to regret the collider-based logic. It was simple to implement but bugs pop up wherein the collections of possible destinations and pieces to take are not correctly updated...

## February 12th 2018 
Jonathan writing...

Fixed many bugs. Seems much more robust now. Can play both the LevelGen scene and the Level1 scene (the latter being just chess). The main addition is AI refinement. Now when the AI cannot eat anything, it will select the piece that can move closest to the king. It's particularly interesting in the LevelGen scene since the pieces seem much more aware of the king now,
