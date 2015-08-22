## Architecture

[![](https://raw.githubusercontent.com/ayfrank/UniCraft/master/docs/Architecture1_0.png)](https://raw.githubusercontent.com/ayfrank/UniCraft/master/docs/Architecture1_0.png)

## Framework
The framework can be divided into two main branches: **Strategy** and **Tactic**.

### Strategy
It is the "brain" of the framework. The Strategy decides every game frame _what_ to do.

It is an abstract class, its main methods are `compute()` and `performActionsOfThisStep()`.

`performActionsOfThisStep()` iterates on a collection of Tactic and calls for each Tactic the own `execute()` method.

In order to define a concrete Strategy it is necessary to implement the `compute()` method which should build the collection of Tactic to execute every game frame.

### Tactic
While the Strategy decides _what_ to do a Tactic decides _how_ to do a specific task.

In order to define a concrete Tactic it is necessaty to implement the `execute()` method.

### KnowledgeBase
It stores some game information that [[BWAPI|BWAPI]] doesn't provides.

### Utility
It provides some useful features that a Tactic can choose to use.