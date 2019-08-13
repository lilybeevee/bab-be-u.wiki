# Prefix Conditions

* **WAIT...** - True if the player waited (e.g. pressed spacebar) this turn.
* **FRENLESS** - True if there are no other objects on that tile.
* **? (MAYBE)** - True or false with an independent random chance for each unit, condition and turn. The number on the top is the chance, in %, of being true (in order: 50%, 25%, 10%, 5%, 2%, 1%, 0.1%, 0.01%). Rules that share the same ? condition share the same RNG, so you can use a n't to get two linked rules, only one of which will be true for each unit affected by them.
* **AN** - True for one arbitrarily chosen unit per turn.
* **LIT** - A BRITE object emits light in all directions. LIT will be true for objects on the same FLYE level if nothing OPAQUE is in the way.
* **COREKT** - True if the unit is being used in a rule. EG: COREKT TXT BE GAY will make all text that is currently active gay. COREKT BAB BE GAY is only true if the bab is WURD and taking part in a rule formation.
* **RONG** - Similar to COREKT, true only if the unit is being blocked in a rule, via stuff like X BE N'T Y or X BE X.
* **TIMLES** - True if time is stopped.
* **CLIKT** - True if the unit has been left clicked on this turn.

# Infix Conditions

* **SANS** - x SANS y is true if there are no y objects in the level.
* **W/ FREN** - x W/ FREN y is true if there is a y on the same tile as that x.
* **AROND** - x AROND y is true if there is a y on any of adjacent tiles (the tile the x is on is not checked!).
* **LOOK AT** - x LOOK AT y is true if there is a y on the adjacent tile that x is looking at. (x LOOK AT y can also be used as a verb - in verb form, it causes x to turn to face the closest y at the end of each turn, or to face the same way as a y already on its tile.)
* **SEEN BY** - x SEEN BY y is true if there is a y on an adjacent tile looking at x.

# Other

* **&** - The and conjunction. Repeats the last used condition or verb again with a new object. For example: x BE y & z is the same as x BE y, x BE z and x LOOK AT y & z BE q means 'if X is looking at a y and looking at a z, it be q'.
* **n't** - Negates the truth value of parts of a rule. Examples: x BE n't y makes x BE y impossible (it will be scribbled out in-game). x BE n't n't PROPERTY, however, crosses out x BE n't y rules! x (noun) n't refers to all nouns EXCEPT for x. (For example, x n't be y causes everything that isn't x to transform into y, and x BE x n't turns x into everything except x!) CONDITION n't is true if the condition is false and false if the condition is true. (For example, x LOOK AT n't y BE z is true if X is NOT currently looking at a y.)