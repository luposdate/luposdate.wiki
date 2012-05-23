Classes with which one can start testing luposdate:

- Applet with nice GUI, but completely running in main memory:
lupos.gui.Demo_Applet

- GUI with access to most configuration parameters:
lupos.gui.GUI (use command line paramater eclipse)

- Class to generate an RDF3X index on disk:
lupos.engine.indexconstruction.RDF3XIndexConstruction

- Classes showing the usage of the api for evaluating SPARQL queries: 
lupos.test.TestRDF3XEngine,
lupos.test.TestTestMemoryEngine,
lupos.test.TestStream

- Class showing the usage of the api for evaluating RIF rulesets:
lupos.test.TestRIFEngine

- Class for starting a sparql endpoint:
lupos.endpoint.server.Endpoint

It is recommended to set the space the vm reserves higher by e.g. -xmX768M.