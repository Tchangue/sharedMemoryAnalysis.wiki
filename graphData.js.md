## Graph.js

### Prototype
#### entrypoints:[Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)
#### data:[JSON](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON) 
#### interrupts: [Object](https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/Object) 
#### tasks:[Object](https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/Object)
#### tasksActivations:[Object](https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/Object)
#### f_call_s:[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)
#### f_write_s:[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON) 
#### f_read_s: [Object](https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/Object) 
#### backWardEdges:[Object](https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/Object)
#### symbolsReadBy:[Object](https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/Object)
#### symbolsWrittenBy:[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)
#### reachibilityInformation:[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON) 
#### possibleDataRacesOnSymbols:[Object](https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/Object)
#### unreachableFunctions:[Object](https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/Object)



***
#### setWidth: [function()]
set the width of the graph on the page.

#### resize: [function(width, height)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Functions)
reset the width and the heigth of the graph on the page.

#### scaleToContent: [function()]
resets the scale of the graph on the page after a zoom in or a zoom out.

#### clear: [function()]
build a new graph without any nodes and edges.

#### internalIdentifier: [function(identifier, nodeType)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Functions)
set an internal idnetifier for a node befor adding it to the graph.

#### externalIdentifier: [function(internalIdentifer)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Functions)
get the external identifier of an node through its internal identifier.

#### getNodeType: [function(internalIdentifer)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Functions)
get the external identifier of an node through its internal identifier.

#### render: [function()]
renders the graph

#### addCallbackForAddedButtons [function()]
registers callbacks for buttons to hide nodes or expand hidden nodes

#### addNode: [function()]
adds a node in to the graph

#### hasNode: [function( identifier, nodeType )]
checks if the graph has the node of type `nodeType` with the identifer `identifier` 

#### setEdge: [function(sourceIdentifier, sourceNodeType, targetIdentifer, targetNodeType, options)]
sets an edge between source node of type `sourceNodeType` and identifier `sourceIdentifier` and target of type `targetNodeType` and identifier `targetIdentifer` with eventually options `options`

#### onNodeClick: [function()]
callback for all nodes

#### onExpandClick: [function()]
callback for all expands buttons between nodes

#### onHideClick: [function()]
callback for all all buttons to hide node of type function or task in the graph

#### zoomed: [function()]
callback for zoom events in the graph

#### getPredecessors: [function(nodeName, nodeType)]
gets all predecessors of a specified node in the graph

#### getSuccessors: [function(nodeName, nodeType)]
gets all successors of a specified node in the graph

#### getNodes: [function()]
gets all nodes that are in the current graph

#### getNodesWithoutInEdges: [function()]
gets all nodes that have no in-edges

#### getNodesWithoutOutEdges: [function()]
gets all nodes that have no out-edges

#### removeNode: [function(nodeName, nodeType)]
removes the node with the identifier `nodeName` and the type `nodeType` from the graph

#### removeNode: [function()]
removes all pruned nodes from the graph

#### hasEdge: [function(source, sourceType, target, targetType)]
checks if the graph has an edge between node with the identifier `source` and the type `sourceType` and the node with the identifier `target` and the type `targetType`

#### removeEdge: [function(source, sourceType, target, targetType)]
remove edge between node with the identifier `source` and the type `sourceType` and the node with the identifier `target` and the type `targetType` from the graph




[function()]:(https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Functions)

***
#### Graph: [construnctor()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes/constructor)
constructor of the file graph.js

#### addHideButtonOnFunctionsAndTasks [function(nodeTypes, nodeWithoutInEdges, nodeWithoutOutEdges)]
adds button to hide nodes of type function and task and that have in-edges and out-edges. These nodes have not to be also nodes where in graph is focussed to.

#### addExpandButtonOnPaths: [function()]
adds button to expand hidden nodes between two other nodes

#### customEdgePath: [function()]
customs edges for nodes which some other nodes are hidden between

[function()]:(https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Functions)
