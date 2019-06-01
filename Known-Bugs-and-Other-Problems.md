**The Developers are currently aware of the following bugs. If you find that you have these issues, please be patient as they try to fix them. If you find a new bug that is not listed here, feel free to contact the developers.**

So far literally the entire parser class. So...yeah! But specifically...

**Problem #1:** A bunch of null pointer exceptions thrown having to do with lines 250-252 (which are null) in the Inventory class. The cause is unknown, but when objects are instantiated they don't genuinely instantiate, therefore resulting in null. This causes red code to appear in the console, which can be very alarming to new players to the game. Veteran players will know that these red lines are what make ZORK: Childhood Recollections a unique gaming experience.


**Problem #2:** Sort of a by-product to Problem #1. Because of null pointer exceptions, only a few commands actually _work_ in this game. These commands are: "go", "help", "quit", "kill", and "teleport". The commands that don't work include the 15 other words. Now, this might be a turn-off for some people, but the real gamers know that true art comes with the joy of walking and exploration. ZORK: Childhood Recollections allows the players to walk through the map with little problems.

**Problem #3:** So, the parser doesn't have the work done for speaking to characters, but you know...who needs to do any talking anyways?! ZORK: Childhood Recollections at heart is just about using your imagination, so close your eyes and imagine you and Arthur getting ice cream, going to the park and being best pals. See? Isn't that even better than typing to him on your keyboard? 