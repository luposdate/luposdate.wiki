Classes with which one can start testing luposdate:

- Applet with nice GUI, but completely running in main memory:[lupos.gui.Demo_Applet][] (use command line paramater eclipse)

- GUI with access to most configuration parameters:
[lupos.gui.GUI][]

- Class to generate an RDF3X index on disk:
[lupos.engine.indexconstruction.FastRDF3XIndexConstruction][]

- Classes showing the usage of the api for evaluating SPARQL queries: 
[lupos.test.TestRDF3XEngine][],
[lupos.test.TestMemoryEngine][],
[lupos.test.TestStream][]

- Class showing the usage of the api for evaluating RIF rulesets:
[lupos.test.TestRIFEngine][]

- Class for starting a sparql endpoint:
[lupos.endpoint.server.Endpoint][]

It is recommended to set the space the vm reserves higher by e.g. -Xmx768M.


[lupos.gui.Demo_Applet]: https://github.com/luposdate/luposdate/blob/master/gui/src/main/java/lupos/gui/Demo_Applet.java
[lupos.gui.GUI]:https://github.com/luposdate/luposdate/blob/master/gui/src/main/java/lupos/gui/GUI.java
[lupos.test.TestRDF3XEngine]:https://github.com/luposdate/luposdate/tree/master/core/src/test/java/lupos/test/TestRDF3XEngine.java
[lupos.test.TestMemoryEngine]:https://github.com/luposdate/luposdate/tree/master/core/src/test/java/lupos/test/TestMemoryEngine.java
[lupos.test.TestStream]:https://github.com/luposdate/luposdate/tree/master/core/src/test/java/lupos/test/TestStream.java
[lupos.test.TestRIFEngine]:https://github.com/luposdate/luposdate/blob/master/rif/src/test/java/lupos/test/TestRIFEngine.java
[lupos.endpoint.server.Endpoint]:https://github.com/luposdate/luposdate/blob/master/endpoint/src/main/java/lupos/endpoint/server/Endpoint.java
[lupos.engine.indexconstruction.FastRDF3XIndexConstruction]:https://github.com/luposdate/luposdate/blob/master/core/src/main/java/lupos/engine/indexconstruction/FastRDF3XIndexConstruction.java