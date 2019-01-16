Do you have ideas for how to improve Shared Clustering? I'd love to hear from you! If you're able to download the code and implement your own ideas, that's even better! Here are some areas where I know that Shared Clustering could be improved...

## Downloading match lists from Ancestry

I know how to download matches from Ancestry. Downloading is intentionally disabled in Shared Clustering (and the source code is not available here) because I greatly appreciate the service that Ancestry is providing and I don't want to do anything to overload their website or do anything else to hurt what they're doing.

I'm sure it's possible to download data from Ancestry in a way that would not be disruptive. Do you have a contact at Ancestry who I could talk to about this? Could you put them in contact with me, please?

## Downloading match lists from other sites

Ancestry has far more match data than anyone other site, so I've focused on them. But other sites do have data also. It would be great to be able to download from other sites. 

See [AncestryTestsRetriever.cs](https://github.com/jonathanbrecher/sharedclustering/blob/master/Models/AncestryTestsRetriever.cs) and [AncestryMatchesRetriever.cs](https://github.com/jonathanbrecher/sharedclustering/blob/master/Models/AncestryMatchesRetriever.cs) for simple stubs that could be extended to other sources

## Other matrix builders

Building an adjacency matrix is the first step in generating clusters. There are lots of ways to populate an adjacency matrix. The default in Shared Clustering is pretty good. Can you do better?

See the [MatrixBuilders](https://github.com/jonathanbrecher/sharedclustering/tree/master/Models/HierarchicalClustering/MatrixBuilders) directory for a couple of examples and an interface that could be extended to different implementations.

## Other distance metrics

Just there are many ways to populate an adjacency matrix, so are there lots of ways to measure the similarity (or distance) between two rows in that matrix.

See the [Distance](https://github.com/jonathanbrecher/sharedclustering/tree/master/Models/HierarchicalClustering/Distance) directory for several experiments at measuring the distance between matches. Many of those produce subtly different results that aren't clearly better. Can you find one that produces better output?

## Identifying clusters

Humans are good at identifying clusters by sight. Computers, not so much -- especially when clusters have fuzzy edges and when several clusters overlap. The algorithm used by Shared Clustering to identify primary clusters is 'adequate' but honestly not much better than that. There is a lot of room for improvement here.

See the [PrimaryClusterFinders](https://github.com/jonathanbrecher/sharedclustering/tree/master/Models/HierarchicalClustering/PrimaryClusterFinders) directory for the current algorithm and an interface that could be extended to better implementations.