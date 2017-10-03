This class contains a collection of commands that a robot executed/will execute at an specific turn.

## Public Functions

* **int GetTurn()**: Returns the turn when this order was/will get executed.  
* **bool AddCommand(Command cmd, params object[] args)**: Adds a command to the collection. If there was command of the same type, it gets overriden. Returns true if the command was successfully added.  
* **bool RemoveCommand(Command cmd)**: Tries to remove a command from the collection. Returns true if there was a command of that type.  
* **void Reset()**: Removes all commands in the collection.