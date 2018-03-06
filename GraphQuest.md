[GraphQuest](https://graph-quest.herokuapp.com) is a graph based version of KDE's Konquest. You can find the code [here](https://github.com/thwee-alchemist/graph-quest).

The game is played on a map of star systems and wormholes, similar to a 3D board game. Each star system has 
* an efficiency, the multiplier with which ships leave this star system, and
* a production rate, the rate at which new ships are produced (per round).

Ships travel in fleets, one edge per round, their home base determines their efficiency multiplier. 
Each turn, the server prompts the players for their orders, fleets created from owned owned star systems that attack a neighboring star system (or even a distant star system, I don't know yet). The players indicate when they are done giving orders by clicking a button. When all players have clicked that button, the game continues with the server calculating the results of the orders given, and updates the players' clients with updates. 

The game is done, you can find it at [https://graph-quest.herokuapp.com](https://graph-quest.herokuapp.com).

