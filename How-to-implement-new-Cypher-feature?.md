1. Pick a representative Cypher query ([tck](https://github.com/opencypher/cypher-for-gremlin/tree/master/testware/tck) might be the source for additional cases)
1. Find the [translation to Gremlin](http://tinkerpop.apache.org/docs/3.4.4/reference/)
1. Write [integration test](https://github.com/opencypher/cypher-for-gremlin/tree/master/testware/integration-tests/src/test/java/org/opencypher/gremlin/queries)
    * See where execution fails. Usually, stacktrace is a good indication of the starting point where the translation is not implemented.
1. Implement (if necessary):
    * Missing Gremlin steps in [GremlinSteps](https://github.com/opencypher/cypher-for-gremlin/blob/master/translation/src/main/java/org/opencypher/gremlin/translation/GremlinSteps.java) implementations
    * Translation in [walkers](https://github.com/opencypher/cypher-for-gremlin/tree/master/translation/src/main/scala/org/opencypher/gremlin/translation/walker),
    * In case translation is impossible to achieve using native gremlin steps, implement [CustomFunctions](https://github.com/opencypher/cypher-for-gremlin/blob/master/translation/src/main/java/org/opencypher/gremlin/traversal/CustomFunction.java) and [CustomPredicates](https://github.com/opencypher/cypher-for-gremlin/blob/master/tinkerpop/cypher-gremlin-extensions/src/main/java/org/opencypher/gremlin/traversal/CustomPredicate.java)
    * Optimization in [rewriters](https://github.com/opencypher/cypher-for-gremlin/blob/master/translation/src/main/scala/org/opencypher/gremlin/translation/ir/rewrite/)
1. Ensure that changes don't break existing functionality by running `gradle clean build` and [tck](https://github.com/opencypher/cypher-for-gremlin/tree/master/testware/tck)