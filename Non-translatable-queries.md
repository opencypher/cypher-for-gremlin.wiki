# Non-translatable queries

These are scenarios in Cypher TCK without known translation to Gremlin. You are very welcome to [suggest](https://github.com/opencypher/cypher-for-gremlin/issues) translation or workaround.

## Label modification

TinkerPop3 Documentation documentation [states](https://tinkerpop.apache.org/docs/current/reference/#_the_graph_structure): 

> Vertices are allowed a single **immutable** string label

In Cypher its [possible](https://neo4j.com/docs/developer-manual/current/cypher/clauses/set/#set-set-a-label-on-a-node) to modify label on a node.

Following TCK scenarios rely on that feature:

* LabelsAcceptance,"Adding a single label"
* LabelsAcceptance,"Ignore space before colon"
* LabelsAcceptance,"Ignoring intermediate whitespace 1"
* LabelsAcceptance,"Removing a label"
* LabelsAcceptance,"Removing a non-existent label"
* MergeNodeAcceptance,"Merge node with label add label on create"
* MergeNodeAcceptance,"Merge node with label add label on match when it exists"
* MergeNodeAcceptance,"Should be able to set labels on match and on create"
* MergeNodeAcceptance,"Should be able to set labels on match"
* NullAcceptance,"Ignore null when removing label"
* NullAcceptance,"Ignore null when setting label"
* RemoveAcceptance,"Remove a single label"
* SetAcceptance,"Add a label to a node"
* RemoveAcceptance,"Remove multiple labels"
* SetAcceptance,"Add a label to a node"
* LabelsAcceptance,"Adding multiple labels"

## Creating big ranges

Current implementation of numeric `range` in Cypher for Gremlin timeouts when creating big range (over 10000 elements):

```groovy
// range(1000000, 2000000)

g.inject('start').
        repeat(sideEffect(loops().
                is(gte(1000000)).
                aggregate('range'))).
        until(loops().is(gt(2000000))).
        select('range')
```

Following TCK scenario rely on that feature:

* AggregationAcceptance.No overflow during summation
    - Expects range from `1000000` to `2000000`

