* **U** - Makes the object controllable by WASD, arrow keys or 2468 (numpad).
* **WALK** - On each turn, the object walks towards the direction theyre facing. If they try to walk into a NOGO object, the object turns around.
* **:smiley:** - If a U object collides with a :) object, you win the level.
* **GO AWAY PLS** - The object is pushable by other objects, including other GO AWAY PLS objects. If the object cannot be moved because of a NOGO object, it acts as another NOGO object.
* **NO GO** - Objects cannot go into NOGO objects.
* **NO SWIM** - If an object walks into a NO SWIM object, then that object and the NO SWIM object both are destroyed.
* **:frowning_face:** - If a U object walks into a :( object, it gets destroyed.
* **COME PLS** - Opposite of GO AWAY PLS. If an object moves away from a COME PLS object, the COME PLS object follows that object.
* **GO** - If an object collides with a GO object, that object moves the same direction the GO object is facing. This only applies once per turn, so a row of GO objects won't cause an objcet that walks on one of them to instantly go to the end of that row.
* **:open_mouth:** - If a U object collides with a :o object, you get a bonus orrb (currently unimplemented)
* **FOR DOR**, **NED KEE** - If a FOR DOR object collides with a NED KEE object, both dissappear. If the NED KEE object is also a NO GO object, the FOR DOR object is able to go through it.
* **FRIDGD, HOTTE** - If a FRIDGD object collides with a HOTTE object, it gets destroyed.
* **OUCH** - An OUCH object gets destroyed if it collides with any other object.

wip