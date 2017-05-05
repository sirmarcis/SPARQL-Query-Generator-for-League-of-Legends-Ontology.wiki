# How Does the Ontology Work?

This page provides an in-depth explanation of how the ontology is designed in such a way as to allow a system of SPARQL queries and Java code to produce inferences made on stored Champion, team, and item information. 

The rest of this article assumes the reader has a familiarity with all computer science concepts referred to on [this](https://github.com/sirmarcis/SPARQL-Query-Generator-for-League-of-Legends-Ontology/wiki/Computer-Science-Algorithms-Relating-to-This-Project) page.  

### Making Inferences

There are two groupings of inferences that are made, one group for determining champion role, and one group for pulling buyable items in a build.  To actually make an inference, a Java program is used to generate a series of queries whose results when run on the individuals ontology are aggregated by the program to get the final inference.  This resulting inference is what answers their respective competency questions.  So when a user requests a list of items they can buy at some point during a game, this is what happens.  

### How the Query Generator Makes Inferences

Three queries are generated from the inputted list of items and amount of gold the user currently has.  The first query gets the gold value of all items in the user’s inventory, and each item is mapped to its respective gold cost.  The second query returns the next items in the build path, and excludes all items the user currently owns.  The third query returns all items each currently owned item can be built into.  In order to use all gold currently available, we test if the sum of all unique items returned by the last two queries is less than gold available.  If this is true, we generate and run the two queries again for each item returned in the first iteration, with the addition of that item to the owned items list.  The function continues recursing until a list that uses all current gold is generated.  What we are doing is taking the list of items currently owned, assume we buy one of the discovered next items, and run the entire search again to see if we can find new items that are farther along in the build tree.  What is being inferred is each item in this aggregated result list.  All queries generated are uniquely saved to individual files, and may be run in order to produce the same result list (but items may appear in results more than once). 



### Inference Examples
For examples of the ontology actually producing the inferences described above, refer to the main project website's [Demonstration and Queries](https://tw.rpi.edu/web/Courses/Ontologies/2017/LeagueofLegends/demonstration_and_queries) page.

