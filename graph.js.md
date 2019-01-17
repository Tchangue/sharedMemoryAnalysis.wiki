## Graph.js

### Prototype
#### svg: [SVG](https://developer.mozilla.org/en-US/docs/Web/SVG)
#### graph: [Graph](https://github.com/dagrejs/graphlib/wiki/API-Reference/_edit#graph-concepts) 
#### nodeCallbacks: [Object](https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/Object) 
#### nodesWithoutInEdges: [Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)
#### nodesWithoutOutEdges: [Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)


***
#### setWidth: [function()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Functions)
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

####render: [function()]
renders the graph

#### addCallbackForAddedButtons [function()]
registers callbacks for buttons to hide nodes or expand hidden nodes

####addNode: [function()]
adds a node in to the graph

#### hasNode: [function( identifier, nodeType )]
checks if the graph has the node of type `nodeType` with the identifer `identifier` 

#### setEdge: [function(sourceIdentifier, sourceNodeType, targetIdentifer, targetNodeType, options)]
sets an edge between source node of type `sourceNodeType` and identifier `sourceIdentifier` and target of type `targetNodeType` and identifier `targetIdentifer` with eventually options `options`

#### onNodeClick: [function()]


