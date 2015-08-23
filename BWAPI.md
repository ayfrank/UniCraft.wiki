The [Brood War Application Programming Interface](http://bwapi.github.io) (BWAPI) is a framework written in C++ that allows to interact with [[Starcraft: Broodwar|Starcraft]].

## Getting Started
First of all download and install the [lastest BWAPI release](https://github.com/bwapi/bwapi/releases) (at the time of writing this article the lastest versione of BWAPI is the 4.1.2).

In order to implement the AI module it is necessary to inherit from the abstract class AIModule.
[Here](http://bwapi.github.io/class_b_w_a_p_i_1_1_a_i_module.html) is the list of functions to override with a brief description.

The main concept in BWAPI is the [Unit](http://bwapi.github.io/class_b_w_a_p_i_1_1_unit_interface.html). The framework provides the functionality to iterate on own units and enemy units (if they are visible) through the [PlayerInterface](http://bwapi.github.io/class_b_w_a_p_i_1_1_player_interface.html).

[Here](https://github.com/ayfrank/UniCraft/tree/master/ExampleAIModule) is a first example in which the agent gathers minerals and builds supply depots when needed (when the troops reached the cap given by the supply depots currently owned). [[VIDEO](https://vid.me/5H2v)]

[Here](https://github.com/ayfrank/UniCraft/tree/master/ExampleAIModule2) is an example in which the agent builds some other building using the game AI to find a place to build. [[VIDEO](https://vid.me/FIYF)]