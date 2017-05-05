# Overview

The League of Legends New Player Plugin ontology has at its core several concepts and algorithms that are critical for how inferences are made upon it.  In order to fully understand how inferences are made, requisite background knowledge on all of these concepts is necessary.  Please refer to the following article for casual explanations of everything you need to know in order to understand the [description of the ontology](https://github.com/sirmarcis/SPARQL-Query-Generator-for-League-of-Legends-Ontology/wiki/How-the-Ontology-Works).

## What is an Ontology?

Basically, an ontology is a database with rules.  These rules apply some structure to all data stored within the ontology in a way that allows inferences on that data to be made.  

### So... What is an Inference?

An inference is a piece of information that has been extracted from, but not explicitly stored in, an ontology. 
 In order to properly describe what inferences are, we must also first clarify their limitations.  Humans can make an inference about something by observing similarities between it and some more known classification, and "reasonably" relating the two, as long as it seems logical to do so.  Refer to the following example for further clarification.  

### An Example Ontology

We can take Professor McGuinness' well known [wine agent](https://tw.rpi.edu/web/project/Wineagent) ontology and make a simplified example of an ontology.  Say that you have three different bottles of wine, all from the same region, and you try two of them and decide they are excellent.  You then can infer that the third one is just as good, knowing that the first two rocked your world and that all three came from the same region.  The key point to note is how this inference has been made _reasonably_, that is to say, the conclusion that the third wine must be good came from the knowledge that two different bottles of wine from the same region were good.  

Now lets rephrase this human inference into more ontological terms.  Two different wines from the same region being good can be stored as being fact within some ontology, and having seen the relation between different wines from the same region, we can make a rule that all wines from this region are also good.  This "rule" is an inference, since any new wine from this "good" region that is stored within the ontology does not also store the fact that it is good.  Instead, the knowledge base applies our inference to the new information, which then tags it as being "good".  

The important point to note from this example is how inferences _extend_ the knowledge stored in an ontology, they do not create new knowledge out of thin air.  How far inferences can confidently be made is naturally capped by the limitations of formal logic, which is to say, an inference must make sense.

You can learn more about Ontologies on the [Wikipedia page](https://en.wikipedia.org/wiki/Ontology_(information_science)), or by taking the course on the subject taught by Deborah L. McGuinness and Elisa Kendall (recommended).

## Directed Acyclic Graph (DAG)

A graph is a set of nodes with edges connecting any two of them, where a directed graph makes those edges relate nodes only in one direction, not both.  If it is not possible to leave one node, follow a series of nodes and edges, and end up at the same node, the graph in which that nodes lies is said to be acyclic.

You can find more information on the DAG's Wikipedia page, found [here](https://en.wikipedia.org/wiki/Directed_acyclic_graph).

## Breadth First Search (BFS)

Breadth First Search is a way of visiting all reachable nodes within a graph from some original node.  Every neighbor of this first node is visited, and then the neighbors of all of those are visited, and so forth until there are no more neighbors to visit.  

You can find more information on the BFS Wikipedia page, found [here](https://en.wikipedia.org/wiki/Breadth-first_search).  

## Topological Sort

Topological Sort takes a DAG and performs BFS on it, where as each node is visited, it is added to the list that is returned once all reachable nodes have been visited.  

You can find more information on the Topological Sort Wikipedia page, found [here](https://en.wikipedia.org/wiki/Topological_sorting).

## Knapsack Problem 

The knapsack problem is the problem of maximizing the sum value of an explicitly limited size set of objects from a larger set, where the value of each object is uniquely defined by a weight function.

Please refer to the Knapsack Problem Wikipedia page, found [here](https://en.wikipedia.org/wiki/Knapsack_problem) for more information on it.
