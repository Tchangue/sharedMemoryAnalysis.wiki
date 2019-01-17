## path: sharedMemoryAnalysis/web/graphData.js

### Prototype
#### entrypoints: [Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)
#### data: [JSON](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON) 
#### interrupts: [Object](https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/Object) 
#### tasks: [Object](https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/Object)
#### tasksActivations: [Object](https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/Object)
#### f_call_s: [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)
#### f_write_s: [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON) 
#### f_read_s:  [Object](https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/Object) 
#### backWardEdges: [Object](https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/Object)
#### symbolsReadBy: [Object](https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/Object)
#### symbolsWrittenBy: [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)
#### reachibilityInformation: [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON) 
#### possibleDataRacesOnSymbols: [Object](https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/Object)
#### unreachableFunctions: [Object](https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/Object)



***
#### removeReadSymbolsThatAreAlsoCalled: [function()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Functions)
removes all symbols that are also called.

#### isEntryPoint: [function(item)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Functions)
checks if the function with the name `item` is an entrypoint.

#### isFunction: [function(name)]
checks if the string with the name `name` is an entrypoint.

#### isSymbol: [function(symbol)]
checks if the string with the name `symbol` is an entrypoint.

#### computeReverseMapping: [function(callEdges)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Functions)
searchs for callers of a specified function

#### computeReachibility: [function(entrypoints, callEdges)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Functions)
computes the reachibility of a function to entrypoints.

#### computeReachibilityForSingleEntryPoint: [function(entrypoint, callEdges)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Functions)
computes the reachibility of a function to a single entrypoint.

#### computePossibleDataRacesOnSymbols: [function()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Functions)
computes data races on symbols that are written and/or read by functions.

#### isDataRacePossible: [function()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Functions)
checks if a data race occurs on a symbol.

#### computeReachibilityOfSymbol: [function(symbol)]
computes the reachibility of the symbol with the identifier `symbol`.

#### computeUnreachableFunctions[function()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Functions)
computes the unreachibility of functions.

#### findInterruptFunction: [function(currentInterrupt)]
returns the name of the interrupt whose function equals to `currentInterrupt`.

#### findTasksFromInterrupt: [function(currentInterrupt)]
returns tasks from a function whose entrypoint is the interrupt with the name `currentInterrupt`.

#### findTasksForApplicationFunction: [function(applicationFunction)]
returns the task whose application function equals to `applicationFunction`.

#### findApplicationFunctionForCurrentTask: [function(task)]
returns application functions of task with the name `task`.

#### findTaskFromFunction_above: [function(func)]
returns tasks from a function which is above from the hierarchy.

#### findInterruptFromFunction: [function(currentFunction)]
returns the interrupt (entrypoint) from the function `currentFunction`.

#### findInterruptFromTask: [function(task)]
returns the interrupt (entrypoint) reachables from the task `task`.

#### findTaskActivationsForTask: [function(task)]
returns functions that activates the task `task`.

#### findSymbolsWhereDataRaceIsPossibleFromFunction: [function(functionIdentifer)]
returns symbols whe data races occurs with the taking the function with the identifier `functionIdentifer` as the starting point.

#### findTasksFromTask: [function(task)]
returns possible parent tasks from task `task`.


