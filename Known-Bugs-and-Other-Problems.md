**The Developers are currently aware of the following bugs. If you find that you have these issues, please be patient as they try to fix them. If you find a new bug that is not listed here, feel free to contact the developers.**

So far literally the entire parser class. So...yeah! But specifically...

**Problem #1:** A bunch of null pointer exceptions thrown having to do with lines 250-252 (which are null) in the Inventory class. The cause is unknown, but when objects are instantiated they don't genuinely instantiate, therefore resulting in null. This causes red code to appear in the console, which can be very alarming to new players to the game. Veteran players will know that these red lines are what make ZORK: Childhood Recollections a unique gaming experience.