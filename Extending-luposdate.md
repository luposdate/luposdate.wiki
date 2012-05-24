**Adding a function applicable in FILTER expressions**

The functions must implement the interface [lupos.engine.operators.singleinput.ExpressionEvaluation.ExternalFunction][].
Furthermore, they must be registered via the method registerExternalFunction(name, externalFunction) in [lupos.engine.operators.singleinput.ExpressionEvaluation.EvaluationVisitorImplementation][].


Example: [lupos.engine.operators.singleinput.federated.BitVectorFilterFunction][]




[lupos.engine.operators.singleinput.federated.BitVectorFilterFunction]: https://github.com/luposdate/luposdate/blob/master/endpoint/src/main/java/lupos/engine/operators/singleinput/federated/BitVectorFilterFunction.java
[lupos.engine.operators.singleinput.ExpressionEvaluation.ExternalFunction]: https://github.com/luposdate/luposdate/blob/master/core/src/main/java/lupos/engine/operators/singleinput/ExpressionEvaluation/ExternalFunction.java
[lupos.engine.operators.singleinput.ExpressionEvaluation.EvaluationVisitorImplementation]: https://github.com/luposdate/luposdate/blob/master/core/src/main/java/lupos/engine/operators/singleinput/ExpressionEvaluation/EvaluationVisitorImplementation.java