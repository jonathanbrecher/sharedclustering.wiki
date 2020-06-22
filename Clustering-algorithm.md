At a high level, Shared Clustering -- and all shared match clustering algorithms -- work by looking for similarities among the shared match lists of DNA matches. 

Suppose that you have three matches, Alice, Bobby, and Charlie, and their shared match lists look like this:

* Alice
  * Nancy
  * Oscar
  * Patty

* Bobby
  * Nancy
  * Oscar
  * Patty

* Charlie
  * Quentin
  * Rachel
  * Scott

In this simple example, the shared match lists for Alice and Bobby are similar since both of them contain the same three people: Nancy, Oscar, and Patty. 

The shared match list for Charlie is different. Compared to the lists for Alice and Bobby, Charlie's shared match list lacks Nancy, Oscar, and Patty, but does contain Quentin, Rachel, and Scott.

A clustering algorithm would put Alice and Bobby in one cluster because they are similar, and would put Charlie in a different cluster, possibly with other people whose match lists also included Quentin, Rachel, and Scott.

## The data being clustered

The Shared Clustering application builds clusters based on three types of information:

* The ID of each match
* The shared centimorgans of each match
* For each match, the list of IDs of each of its shared matches.

...and that's it. The clustering process uses absolutely no information that is private -- or even identifiable -- in any way.

Within the clustering process, each match is identified by a zero-based unique integer index that is independent of any identifiers provided by the testing company itself. Each match also contains a list of its shared matches, identified by the corresponding integer indexes of those shared matches.

The centimorgan values are used in two ways. First, the matches are ordered by descending centimorgan values. This ordering provides an easy way to limit the clustering to the highest _n_ matches, by selecting that many matches from the front of the list. It also provides some stability to the algorithm across runs, which simplifies debugging.

In some cases, the centimorgan values provide information about the expected clustering behavior. Matches with higher centimorgan values represent closer relatives. Those matches can be expected to have a greater number of shared matches than others, which can be important in the presence of endogamy where the endogamy can also lead to very large numbers of shared matches. Ancestry also treat matches under 20 cM specially, excluding them from shared match lists. That special behavior by Ancestry can be considered when building clusters.

The output of the Shared Clustering application includes several other fields, including the match name, common ancestors, notes, and much more. None of that information contributes to the clustering process. The extra information is added to the output file at the very end, simply copying it from the original input file to the corresponding row in the final cluster diagram.

## Correlation matrix

The first step in a clustering algorithm is converting the textual shared match lists into something that a computer can deal with more easily.

Shared Clustering creates its correlation matrix by taking each shared match in order, starting with the strongest match, and assigning each match a sequential index in the range 0 . . . _n - 1_, where _n_ is the number of matches.

Each match is then assigned an _n_-dimensional array representing some information about each of the other matches.

One simple approach would be to populate the _x_-th position array with a value of 1 if the _x_-th match is included in the shared match list, and 0 otherwise. Shared Clustering does not use this approach, but this alternate algorithm is [preserved in the code](https://github.com/jonathanbrecher/sharedclustering/blob/master/src/SharedClustering.HierarchicalClustering/MatrixBuilders/CountBasedMatrixBuilder.cs) as reference if anyone wants to review the results.

Shared Clustering works by looking at the _frequency_ of how often each pair of matches appear together in the same match list. The vector is populated with that frequency, on scale from 0 to 1. 

Consider two matches, Amy and Bill. If Amy and Bill never ever appear in the same shared match list, then they are correlated with a frequency of 0. Zero values are shown as blanks in the cluster output.

If every shared match list that includes Amy also includes Bill, then they are correlated with a frequency of 1. If half of the shared match lists that include Amy also include Bill, then they are correlated with a frequency of 0.5, and so on. This approach creates an [[asymmetric matrix|Interpreting clusters#asymmetric-clusters]], which is somewhat counter-intuitive but helps produce a final cluster diagram that is accurate, useful, and aesthetically pleasing.

There are many other ways to build a correlation matrix. Several alternate approaches were tried and rejected because they produced worse results. Others might be better. It is possible to build the correlation matrix in different ways without invalidating the overall approach to clustering.

## Similarity

As there are many ways to build a correlation matrix, so are there many ways to compare _n_-dimensional arrays. These are most often considered as distance measures, where two vectors have the greatest similarity when the distance between them is smallest. Common distance measures include the [Euclidean distance](https://en.wikipedia.org/wiki/Euclidean_distance), the [Manhattan distance](https://en.wikipedia.org/wiki/Taxicab_geometry), and many others.

Shared Clustering uses a modified version of Euclidean distance, considering only those values in the range 1 . . . 2, but downweighted by the total overlap between the vectors including all values. This builds clusters that maximize members that are present in the same shared match lists (values in the range 1 . . . 2) while simultaneously encouraging clusters that are as large as possible. As with the matrix builders, several discarded distance metrics are [preserved in the code](https://github.com/jonathanbrecher/sharedclustering/tree/master/src/SharedClustering.HierarchicalClustering/Distance) for easy comparison if anyone is interested.

## Clustering

Finally, just are there are many ways to build a correlation matrix and many ways to calculate similarity, so are there many ways to perform clustering. Shared Clustering uses a variation of [hierarchical agglomerative clustering](https://en.wikipedia.org/wiki/Hierarchical_clustering) that only considers the two edges of each intermediate cluster when performing agglomeration rather than their centroids. As above, both of those algorithms (and several others) were considered and evaluated, with the centroid approach disfavored because its results were not as aesthetic as when using the edge points.

## Source code

All of these computational methods are exposed in the Open Source source code for Shared Clustering, so that they can be evaluated (and possibly improved upon) by anyone who cares to work on them.