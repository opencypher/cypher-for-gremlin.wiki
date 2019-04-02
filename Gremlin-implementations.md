Cypher for Gremlin is tested on following Gremlin implementations:

* With extensions (429 tests total)
    - [TinkerGraph](#tinkergraph-with-cypher-extensions) `429/429`
    - [JanusGraph](#janusgraph-with-cypher-plugin) `414/429`
    - [Neo4j-Gremlin](#neo4j-gremlin-with-cypher-plugin) `420/429`
* Without extensions (357 tests total)
    - [TinkerGraph](#tinkergraph) `357/357`
    - [Neptune](#neptune) `339/357`
    - [CosmosDB](#cosmos-db) `263/357`

<img width="400" src="https://docs.google.com/spreadsheets/d/e/2PACX-1vRLI_x6DNtmVbYtn-b94pJJGLbDR976Yuntpf80l1xN98TwZOewOf4tFnmoopGq8EnwN0JFACDldboo/pubchart?oid=1106528740&amp;format=image"/>

Each Gremlin implementation has its own specifics, supported features and limitations. Refer to [excluded categories](https://github.com/opencypher/cypher-for-gremlin/tree/master/testware/integration-tests/src/test/java/org/opencypher/gremlin/groups) in [test suites](https://github.com/opencypher/cypher-for-gremlin/tree/master/testware/integration-test-suites/src/test/java/org/opencypher/gremlin/suites) and [SpecificsTest](https://github.com/opencypher/cypher-for-gremlin/blob/master/testware/integration-tests/src/test/java/org/opencypher/gremlin/queries/SpecificsTest.java#L43) to get overview what is supported for each implementation. Each [category](https://github.com/opencypher/cypher-for-gremlin/tree/master/testware/integration-tests/src/test/java/org/opencypher/gremlin/groups) has subcategories with description and examples.

Instructions for running integration tests are described in [testware package](https://github.com/opencypher/cypher-for-gremlin/tree/master/testware#readme).

⚠ Note that for cloud databases Neptune and CosmosDB test results may differ (and were previously found to differ) depending on the time of the execution. This might be related to internal database changes.

## Cypher extensions

Some functionality is exclusive to Gremlin Servers with [Cypher extensions](https://github.com/opencypher/cypher-for-gremlin/tree/master/tinkerpop/cypher-gremlin-extensions), commonly provided by the [Cypher Gremlin Server plugin](https://github.com/opencypher/cypher-for-gremlin/tree/master/tinkerpop/cypher-gremlin-server-plugin). For example, [functions](https://github.com/opencypher/cypher-for-gremlin/blob/master/tinkerpop/cypher-gremlin-extensions/src/main/java/org/opencypher/gremlin/traversal/CustomFunctions.java#L42) and [predicates](https://github.com/opencypher/cypher-for-gremlin/blob/master/tinkerpop/cypher-gremlin-extensions/src/main/java/org/opencypher/gremlin/traversal/CustomPredicate.java#L24) that are not available in Gremlin.

If extensions are installed on target server and translation happens on client side, extensions should be explicitly enabled
so resulting query can use it. For example:

* Java API:
    ```java
    Translator<String, GroovyPredicate> translator = Translator.builder()
        .gremlinGroovy()
        .enableCypherExtensions()
        .build(TranslatorFlavor.gremlinServer());
    ```
* Console:
    ```
    :remote connect opencypher.gremlin conf/remote-objects.yaml translate gremlin+cfog_server_extensions
    ```

## Flavors

For some implementations, flavor needs to be configured to adapt the query for system specifics and apply workarounds for target system limitations. See flavor configuration for [client](https://github.com/opencypher/cypher-for-gremlin/tree/master/tinkerpop/cypher-gremlin-server-client#readme) and [console](https://github.com/opencypher/cypher-for-gremlin/tree/master/tinkerpop/cypher-gremlin-console-plugin#usage).

# TinkerGraph with Cypher Extensions

Tests are executed on [TinkerGraph](http://tinkerpop.apache.org/docs/current/reference/#tinkergraph-gremlin) with [Gremlin Cypher Extensions](https://github.com/opencypher/cypher-for-gremlin/tree/master/tinkerpop/cypher-gremlin-extensions)

* [Integration tests](https://github.com/opencypher/cypher-for-gremlin/blob/master/testware/integration-test-suites/src/test/java/org/opencypher/gremlin/suites/ExtensionsSuite.java#L62) passing: **428/428**
* In addition to integration tests, [openCypher TCK](https://github.com/opencypher/cypher-for-gremlin/tree/master/testware/tck) is executed for this implementation. See [Language Support](https://github.com/opencypher/cypher-for-gremlin#language-support) for details

# TinkerGraph

Tests are executed on [TinkerGraph](http://tinkerpop.apache.org/docs/current/reference/#tinkergraph-gremlin)

* [Integration tests](https://github.com/opencypher/cypher-for-gremlin/blob/master/testware/integration-test-suites/src/test/java/org/opencypher/gremlin/suites/NativeTranslationSuite.java) passing: **359/359**
* In addition to integration tests, [openCypher TCK](https://github.com/opencypher/cypher-for-gremlin/tree/master/testware/tck) is executed for this implementation. See [Language Support](https://github.com/opencypher/cypher-for-gremlin#language-support) for details

# JanusGraph with Cypher Plugin

Note that until JanusGraph is [updated to TinkerPop 3.4.0](https://github.com/JanusGraph/janusgraph/issues/1364) use [Cypher for Gremlin 0.9.13](https://github.com/opencypher/cypher-for-gremlin/releases/tag/v0.9.13) to avoid TinkerPop version incompatibility.

Tests are executed on [JanusGraph](http://janusgraph.org/) 0.3.1
* [Gremlin Server Cypher Plugin](https://github.com/opencypher/cypher-for-gremlin/tree/master/tinkerpop/cypher-gremlin-server-plugin) installed
* See specifics [description](https://github.com/opencypher/cypher-for-gremlin/blob/master/testware/integration-tests/src/test/java/org/opencypher/gremlin/groups/SkipWithJanusGraph.java)
* [Integration tests](https://github.com/opencypher/cypher-for-gremlin/blob/master/testware/integration-test-suites/src/test/java/org/opencypher/gremlin/suites/JanusGraphSuite.java#L62) passing: **413/428**

# Neo4j-Gremlin with Cypher Plugin

Although using Cypher for Gremlin on Neo4j does not make much sense from user perspective (Neo4j supports Cypher natively), [Neo4j-Gremlin](http://tinkerpop.apache.org/docs/current/reference/#neo4j-gremlin) is TinkerPop reference implementation so it makes sense for executing integration tests.

* [Gremlin Server Cypher Plugin](https://github.com/opencypher/cypher-for-gremlin/tree/master/tinkerpop/cypher-gremlin-server-plugin) installed
* Integration tests passing: **419/428**

# Neptune

Tests are executed on [Amazon Neptune](https://aws.amazon.com/neptune/)

* Extensions are not supported
* See specifics [description](https://github.com/opencypher/cypher-for-gremlin/blob/master/testware/integration-tests/src/test/java/org/opencypher/gremlin/groups/SkipWithNeptune.java)
* Gremlin query is adapted to database specifics with [NeptuneFlavor](https://github.com/opencypher/cypher-for-gremlin/blob/master/translation/src/main/scala/org/opencypher/gremlin/translation/ir/rewrite/NeptuneFlavor.scala#L26)
* [Integration tests](https://github.com/opencypher/cypher-for-gremlin/blob/master/testware/integration-test-suites/src/test/java/org/opencypher/gremlin/suites/NeptuneSuite.java#L62): **343/359**

# Cosmos DB

Tests are executed on [Cosmos DB](https://docs.microsoft.com/en-us/azure/cosmos-db/graph-introduction) using Gremlin API.

* Cypher support [was requested by users](https://feedback.azure.com/forums/263030-azure-cosmos-db/suggestions/19275547-support-cypher-as-a-query-language-for-graph-data), but according to [official statements](https://twitter.com/AzureCosmosDB/status/1069996104979177472) there are no plans to support Cypher
* Extensions are not supported
* Not all Gremlin steps are [supported](https://docs.microsoft.com/en-us/azure/cosmos-db/gremlin-support#gremlin-steps), some of supported steps have behavior [different](https://github.com/opencypher/cypher-for-gremlin/blob/master/testware/integration-tests/src/test/java/org/opencypher/gremlin/groups/SkipWithCosmosDB.java#L26)  from reference implementation
* Gremlin query is adapted to database specifics with [CosmosDbFlavor](https://github.com/opencypher/cypher-for-gremlin/blob/master/translation/src/main/scala/org/opencypher/gremlin/translation/ir/rewrite/CosmosDbFlavor.scala#L26)
* [Integration tests](https://github.com/opencypher/cypher-for-gremlin/blob/master/testware/integration-test-suites/src/test/java/org/opencypher/gremlin/suites/CosmosDBSuite.java#L62) passing **263/359**
