**Adding a function applicable in FILTER expressions**

The functions must implement the interface [lupos.engine.operators.singleinput.ExpressionEvaluation.ExternalFunction][].
Furthermore, they must be registered via the method registerExternalFunction(name, externalFunction) in [lupos.engine.operators.singleinput.ExpressionEvaluation.EvaluationVisitorImplementation][].

Example: [lupos.engine.operators.singleinput.federated.BitVectorFilterFunction][]

**Exchanging the complete FILTER evaluation class**

Just set
[lupos.engine.operators.singleinput.Filter](https://github.com/luposdate/luposdate/blob/master/core/src/main/java/lupos/engine/operators/singleinput/Filter.java).evaluationVisitorClass
to a new class. Default is
[lupos.engine.operators.singleinput.ExpressionEvaluation.EvaluationVisitorImplementation][]

**Exchanging the class for representation of results of a query**

Just set [lupos.datastructures.bindings.Bindings](https://github.com/luposdate/luposdate/blob/master/core/src/main/java/lupos/datastructures/bindings/Bindings.java).instanceClass to a subclass of Bindings. Default is 
[lupos.datastructures.bindings.BindingsArray](https://github.com/luposdate/luposdate/blob/master/core/src/main/java/lupos/datastructures/bindings/BindingsArray.java).class, which is usually the fastest one.
However, BindingsArray uses internally a static map for mapping the variable values to positions in an array and is thus only suitable for local processing of one query (at a certain time).
For parallel processing of several queries or for distributed scenarios,
[lupos.datastructures.bindings.BindingsMap](https://github.com/luposdate/luposdate/blob/master/core/src/main/java/lupos/datastructures/bindings/BindingsMap.java).class is more suitable, which does not have the mentioned disadvantages. Sometimes it may be intersting to use [lupos.datastructures.bindings.BindingsArrayReadTriples](https://github.com/luposdate/luposdate/blob/master/core/src/main/java/lupos/datastructures/bindings/BindingsArrayReadTriples.java).class, which logs all read triples of the current query necessary for its evaluation.

**Exchanging the class for operator graph generation**

Just set [lupos.sparql1_1.operatorgraph.IndexOperatorGraphGenerator][].operatorGraphGeneratorClass to an own class extending [lupos.sparql1_1.operatorgraph.IndexOperatorGraphGenerator][]. Default is [lupos.sparql1_1.operatorgraph.IndexOperatorGraphGenerator][].

**Create own operators to be executed in the operator graph (=query execution plan)**

We deal with this topic on an own site ([[Creating own operators]]).

**Use new physical operators**

Use the static method
[lupos.optimizations.physical.PhysicalOptimizations](https://github.com/luposdate/luposdate/blob/master/core/src/main/java/lupos/optimizations/physical/PhysicalOptimizations.java).addReplacement.

Example: Replacing the logical [lupos.engine.operators.multiinput.join.Join](https://github.com/luposdate/luposdate/blob/master/core/src/main/java/lupos/engine/operators/multiinput/join/Join.java) operator by the physical join operator [lupos.engine.operators.multiinput.join.HashMapIndexJoin](https://github.com/luposdate/luposdate/blob/master/core/src/main/java/lupos/engine/operators/multiinput/join/HashMapIndexJoin.java) during physical optimization:
```java
lupos.optimizations.physical.PhysicalOptimizations.addReplacement("multiinput.join.", "Join", "HashMapIndexJoin");
```


**Create own evaluators using e.g. different type of indices**

Needs own classes for the root of an operatorgraph, new indices classes storing the triples, new index scan operators as well as new evaluator classes. See the evaluator classes [lupos.engine.evaluators.RDF3XQueryEvaluator](https://github.com/luposdate/luposdate/blob/master/core/src/main/java/lupos/engine/evaluators/RDF3XQueryEvaluator.java) and [lupos.engine.evaluators.MemoryIndexQueryEvaluator](https://github.com/luposdate/luposdate/blob/master/core/src/main/java/lupos/engine/evaluators/MemoryIndexQueryEvaluator.java) as starting point.

**Register a class for (de-) serialization with the LuposObjectInput/-OutputStream**

Use the method 
[lupos.io.Registration][].addDeSerializer. The class [lupos.io.Registration][] also contains a lot of examples how to write a DeSerializer.

**Register classes for MIME type (de-) serialization for http communication of intermediate results/triples**

For Serialization:

[lupos.endpoint.server.Endpoint](https://github.com/luposdate/luposdate/blob/master/endpoint/src/main/java/lupos/endpoint/server/Endpoint.java).registerFormatter

For Deserialization:

[lupos.endpoint.client.Client](https://github.com/luposdate/luposdate/blob/master/endpoint/src/main/java/lupos/endpoint/client/Client.java).registerFormatReader

**Write a wrapper for displaying graphs**

Extend the class [lupos.gui.operatorgraph.graphwrapper.GraphWrapper](https://github.com/luposdate/luposdate/blob/master/operatorgraph/src/main/java/lupos/gui/operatorgraph/graphwrapper/GraphWrapper.java). There are several examples in the same package such as [lupos.gui.operatorgraph.graphwrapper.GraphWrapperAST](https://github.com/luposdate/luposdate/blob/master/operatorgraph/src/main/java/lupos/gui/operatorgraph/graphwrapper/GraphWrapperAST.java).

Then a graph can be displayed e.g. by
```java
new lupos.gui.operatorgraph.viewer.Viewer(graphWrapper, "Graph", false, false);
```

[lupos.engine.operators.singleinput.federated.BitVectorFilterFunction]: https://github.com/luposdate/luposdate/blob/master/endpoint/src/main/java/lupos/engine/operators/singleinput/federated/BitVectorFilterFunction.java
[lupos.engine.operators.singleinput.ExpressionEvaluation.ExternalFunction]: https://github.com/luposdate/luposdate/blob/master/core/src/main/java/lupos/engine/operators/singleinput/ExpressionEvaluation/ExternalFunction.java
[lupos.engine.operators.singleinput.ExpressionEvaluation.EvaluationVisitorImplementation]: https://github.com/luposdate/luposdate/blob/master/core/src/main/java/lupos/engine/operators/singleinput/ExpressionEvaluation/EvaluationVisitorImplementation.java
[lupos.sparql1_1.operatorgraph.IndexOperatorGraphGenerator]: https://github.com/luposdate/luposdate/blob/master/core/src/main/java/lupos/sparql1_1/operatorgraph/IndexOperatorGraphGenerator.java
[lupos.io.Registration]: https://github.com/luposdate/luposdate/blob/master/core/src/main/java/lupos/io/Registration.java