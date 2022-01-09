Explenation about classes

![UML](https://github.com/giladliv/OOP-Task-4/blob/main/Ex4/pics/uml4.png)

### Explenation about the Classes

there are some interesting classes in here:
#### interfaces
- DirectedWeightedGraph - the weighted graph
- DirectedWeightedGraphAlgorithm - the algorithms that ca be applied on a directed weughted graph
- NodeData - node class
- EdgeData - edge class
- GeoLocation - point in 3d

#### The communication
- Client - a given code that connects to the server of the game
- StudentCode - the code that runs our program - the most important part runs 2 threads and one main thread.
Every 100 miliseconds the program runs and make a move while the project is running calculating and show us the graph

#### Implementations
- Agent - a class of agent contain all of its data from the server
- Agents - a class that has all the agents
- Edge, Node - implementations of the parts of the graph
- Pkemon, pokemons - the pokemons as individual and ias list
- GraphAlgorithm - all the algorithms on a certian graph

#### Simulator
- FrameAlgo - the main window of the GUI
- GraphZone - the Class that buils the graph presentation
- Canvas - a component that deals with all the Graph Presentations