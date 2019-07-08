Cypher for Gremlin is tested on following Gremlin implementations:

* With [Gremlin Extensions for Cypher Support](https://github.com/opencypher/cypher-for-gremlin/tree/master/tinkerpop/cypher-gremlin-extensions)
    - [TinkerGraph](#tinkergraph-with-gremlin-extensions-for-cypher-support)
    - [JanusGraph](#janusgraph-with-cypher-plugin)
    - [Neo4j-Gremlin](#neo4j-gremlin-with-cypher-plugin)
* Without extensions
    - [TinkerGraph](#tinkergraph)
    - [Neptune](#neptune)
    - [CosmosDB](#cosmos-db)

# Results

[Click](https://docs.google.com/spreadsheets/d/e/2PACX-1vRn3d4ross5VEuEX6m7IZpttIEzzJrtt00UbkDH0UD3A0VAWU7i-ClZU4PSaI3YbDGCQn5vKEX1Hkyr/pubchart?oid=1450592752) to view data

<img src="https://docs.google.com/spreadsheets/d/e/2PACX-1vRn3d4ross5VEuEX6m7IZpttIEzzJrtt00UbkDH0UD3A0VAWU7i-ClZU4PSaI3YbDGCQn5vKEX1Hkyr/pubchart?oid=1450592752&amp;format=image"/>

<img width="600" src="https://docs.google.com/spreadsheets/d/e/2PACX-1vRn3d4ross5VEuEX6m7IZpttIEzzJrtt00UbkDH0UD3A0VAWU7i-ClZU4PSaI3YbDGCQn5vKEX1Hkyr/pubchart?oid=1484632847&amp;format=image"/>

<img width="600" src="https://docs.google.com/spreadsheets/d/e/2PACX-1vRn3d4ross5VEuEX6m7IZpttIEzzJrtt00UbkDH0UD3A0VAWU7i-ClZU4PSaI3YbDGCQn5vKEX1Hkyr/pubchart?oid=1517076405&amp;format=image"/>

Each Gremlin implementation has its own specifics, supported features and limitations. Refer to [excluded categories](https://github.com/opencypher/cypher-for-gremlin/tree/master/testware/integration-tests/src/test/java/org/opencypher/gremlin/groups) in [test suites](https://github.com/opencypher/cypher-for-gremlin/tree/master/testware/integration-test-suites/src/test/java/org/opencypher/gremlin/suites) and [SpecificsTest](https://github.com/opencypher/cypher-for-gremlin/blob/master/testware/integration-tests/src/test/java/org/opencypher/gremlin/queries/SpecificsTest.java#L43) to get overview what is supported for each implementation. Each [category](https://github.com/opencypher/cypher-for-gremlin/tree/master/testware/integration-tests/src/test/java/org/opencypher/gremlin/groups) has subcategories with description and examples.

Instructions for running integration tests are described in [testware package](https://github.com/opencypher/cypher-for-gremlin/tree/master/testware#readme).

⚠ Note that for cloud databases Neptune and CosmosDB test results may differ (and were previously found to differ) depending on the time of the execution. This might be related to internal database changes.

## Flavors

For some implementations, flavor needs to be configured to adapt the query for system specifics and apply workarounds for target system limitations. See flavor configuration for [client](https://github.com/opencypher/cypher-for-gremlin/tree/master/tinkerpop/cypher-gremlin-server-client#readme) and [console](https://github.com/opencypher/cypher-for-gremlin/tree/master/tinkerpop/cypher-gremlin-console-plugin#usage).

Most frequently used flavors are:

* `TranslatorFlavor.gremlinServer` (default)
* `TranslatorFlavor.gremlinServer33x`for TinkerPop <3.4.0 without steps introduced in [TinkerPop 3.4.0](http://tinkerpop.apache.org/docs/3.4.0/upgrade/)
* `TranslatorFlavor.cosmosDb`
* `TranslatorFlavor.neptune`
* [see all](https://github.com/opencypher/cypher-for-gremlin/blob/master/translation/src/main/scala/org/opencypher/gremlin/translation/translator/TranslatorFlavor.scala)

# TinkerGraph with Gremlin Extensions for Cypher Support

Tests are executed on [TinkerGraph](http://tinkerpop.apache.org/docs/current/reference/#tinkergraph-gremlin) with [Extensions to Gremlin to enable full support for Cypher functionality](https://github.com/opencypher/cypher-for-gremlin/tree/master/tinkerpop/cypher-gremlin-extensions)

* [Integration tests](https://github.com/opencypher/cypher-for-gremlin/blob/master/testware/integration-test-suites/src/test/java/org/opencypher/gremlin/suites/ExtensionsSuite.java#L62)
* In addition to integration tests, [openCypher TCK](https://github.com/opencypher/cypher-for-gremlin/tree/master/testware/tck) is executed for this implementation. See [Language Support](https://github.com/opencypher/cypher-for-gremlin#language-support) for details

# TinkerGraph

Tests are executed on [TinkerGraph](http://tinkerpop.apache.org/docs/current/reference/#tinkergraph-gremlin)

* [Integration tests](https://github.com/opencypher/cypher-for-gremlin/blob/master/testware/integration-test-suites/src/test/java/org/opencypher/gremlin/suites/NativeTranslationSuite.java)
* In addition to integration tests, [openCypher TCK](https://github.com/opencypher/cypher-for-gremlin/tree/master/testware/tck) is executed for this implementation. See [Language Support](https://github.com/opencypher/cypher-for-gremlin#language-support) for details

# JanusGraph with Cypher Plugin

**⚠** Note that [compatible](https://github.com/opencypher/cypher-for-gremlin/tree/master/tinkerpop/cypher-gremlin-server-plugin#installation) version of Cypher for Gremlin required for different JanusGraph releases.

JanusGraph 0.4.0 uses Scala 2.11, however since 1.0.1 Cypher for Gremlin uses Scala 2.12. To address this:

* Use Cypher for Gremlin `1.0.0`
* Use Cypher for Gremlin latest version, and remove Scala 2.11 from JanusGraph `rm /path/to/janusgraph/lib/*scala*`. This will break [JanusGraph Spark](https://docs.janusgraph.org/latest/hadoop-tp3.html) capabilities, use this approach only if you don't use Spark.

Tests are executed on JanusGraph 0.4.0, with BerkeleyJE Storage.

* [Gremlin Server Cypher Plugin](https://github.com/opencypher/cypher-for-gremlin/tree/master/tinkerpop/cypher-gremlin-server-plugin) installed
* TCK modified to avoid issues with schema restricting data type variations between properties of the same name
* TCK modified to avoid usage of reserved words like `Label` and `key`
* [ArrayListSerializer](https://github.com/pluradj/janusgraph-attribute-serializer) enabled to support collections if properties.
* [TCK Predefined Procedures Plugin](https://github.com/opencypher/cypher-for-gremlin/blob/master/testware/tck/README.md#predefined-procedures) installed to test support of [User-defined procedures](https://neo4j.com/docs/java-reference/current/extending-neo4j/procedures-and-functions/procedures/#extending-neo4j-procedures)
* See specifics [description](https://github.com/opencypher/cypher-for-gremlin/blob/master/testware/integration-tests/src/test/java/org/opencypher/gremlin/groups/SkipWithJanusGraph.java)
* [Integration tests](https://github.com/opencypher/cypher-for-gremlin/blob/master/testware/integration-test-suites/src/test/java/org/opencypher/gremlin/suites/JanusGraphSuite.java#L62)

# Neo4j-Gremlin with Cypher Plugin

Although using Cypher for Gremlin on Neo4j does not make much sense from user perspective (Neo4j supports Cypher natively), [Neo4j-Gremlin](http://tinkerpop.apache.org/docs/current/reference/#neo4j-gremlin) is TinkerPop reference implementation so it makes sense for executing integration tests.

* [Gremlin Server Cypher Plugin](https://github.com/opencypher/cypher-for-gremlin/tree/master/tinkerpop/cypher-gremlin-server-plugin) installed
* [TCK Predefined Procedures Plugin](https://github.com/opencypher/cypher-for-gremlin/blob/master/testware/tck/README.md#predefined-procedures) installed to test support of [User-defined procedures](https://neo4j.com/docs/java-reference/current/extending-neo4j/procedures-and-functions/procedures/#extending-neo4j-procedures)

# Neptune

Tests are executed on [Amazon Neptune](https://aws.amazon.com/neptune/)

* Gremlin Extensions for Cypher are not supported
* See specifics [description](https://github.com/opencypher/cypher-for-gremlin/blob/master/testware/integration-tests/src/test/java/org/opencypher/gremlin/groups/SkipWithNeptune.java)
* Gremlin query is adapted to database specifics with [NeptuneFlavor](https://github.com/opencypher/cypher-for-gremlin/blob/master/translation/src/main/scala/org/opencypher/gremlin/translation/ir/rewrite/NeptuneFlavor.scala#L26)
* [Integration tests](https://github.com/opencypher/cypher-for-gremlin/blob/master/testware/integration-test-suites/src/test/java/org/opencypher/gremlin/suites/NeptuneSuite.java#L62)

# Cosmos DB

Tests are executed on [Cosmos DB](https://docs.microsoft.com/en-us/azure/cosmos-db/graph-introduction) using Gremlin API.

* Cypher support [was requested by users](https://feedback.azure.com/forums/263030-azure-cosmos-db/suggestions/19275547-support-cypher-as-a-query-language-for-graph-data), but according to [official statements](https://twitter.com/AzureCosmosDB/status/1069996104979177472) there are no plans to support Cypher
* Gremlin Extensions for Cypher are not supported
* Not all Gremlin steps are [supported](https://docs.microsoft.com/en-us/azure/cosmos-db/gremlin-support#gremlin-steps), some of supported steps have behavior [different](https://github.com/opencypher/cypher-for-gremlin/blob/master/testware/integration-tests/src/test/java/org/opencypher/gremlin/groups/SkipWithCosmosDB.java#L26)  from reference implementation
* Gremlin query is adapted to database specifics with [CosmosDbFlavor](https://github.com/opencypher/cypher-for-gremlin/blob/master/translation/src/main/scala/org/opencypher/gremlin/translation/ir/rewrite/CosmosDbFlavor.scala#L26)
* [Integration tests](https://github.com/opencypher/cypher-for-gremlin/blob/master/testware/integration-test-suites/src/test/java/org/opencypher/gremlin/suites/CosmosDBSuite.java#L62)
