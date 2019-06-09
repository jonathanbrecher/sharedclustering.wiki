The Similarity tab provides an alternate way of analyzing data that you downloaded from Ancestry. This tab is intended only when normal clustering isn't an option, and is mainly designed for test takers with heavy endogamy. 

Test takers with heavy endogamy can easily have hundreds of thousands of matches, each with hundreds or even thousands of shared matches. Almost none of those matches are 'real' in the sense of being genealogically useful, and the huge glut of endogamic matches makes it extremely difficult to interpret normal clusters. 

Similarity can be used by people who have already identified some true relatives in their DNA results. Given that hint of some matches who are definitely related to each other, Shared Clustering can look for other matches that are most similar to the known matches. The most similar additional matches are often (but not always!) related to the test taker in similar ways as the known matches.

For example, if you provide a group of third cousins who are known to be related to each other, then the similarity results might highlight other third cousins who are related to them. And possibly some fourth cousins and fifth cousins as well. And some people who might not be related in any identifiable way.

Unfortunately, the results found by similarity are always less certain than the results found by clustering. Clustering has the advantage of showing which matches are match _each other_. That cross-matching reinforces the true matches when building clusters, and tends to exclude the false matches. Similarity does not have the reinforcement of cross-matching, and so similarity tends to include many more false matches than clustering does.

So why use similarity at all, when it includes false matches? There is one simple answer: Similarity also finds real matches -- and often finds many real matches -- that cannot be found in any other way. Similarity looks at _all_ of the matches, all the way down to 6 cM if that many matches were downloaded. Ancestry provides no good way to look at matches under 20 cM, short of one at a time. Again, clustering will be more accurate... but similarity will work even when clustering will not.

For test takers with heavy endogamy, similarity works well in combination with the 'Endogamy special' downloading option.

![Similarity default](similarity/default.png)

## Saved data file

![Saved data file](similarity/saved-data-file.png)

The saved data file is the file that you saved previously using the [Download tab](Download-tab). You can type the path to the file or click the Select button to choose it from disk.

This field will be saved and restored if you relaunch the application.

## Similarity output file

![Similarity output file](similarity/similarity-output-file.png)

This is the name of the file that will contain the similarity analysis. You can type the path to the file or click the Select button to choose a location to save the file on disk.

This field will be saved and restored if you relaunch the application.

## Cluster completeness

![Cluster completeness](cluster/cluster-completeness.png)

There are three options for cluster completeness:

* Very close relatives only (90 cM and greater)
* All visible shared matches (20 cM and greater)
* Complete (6 cM and greater)

###  Very close relatives only (90 cM and greater)

The first option isn't terribly useful. Most people have relative few very close relatives. You probably have spent a lot of time looking at your close relatives already, and you won't learn much from clustering only your close relatives. This option is provided mainly as an easy way to start clustering, where you can see how the clusters match what you already know.

### All visible shared matches (20 cM and greater)

**The second option is the workhorse of cluster analysis.** If you've been working with your DNA matches for a while, you may already have some idea which of your shared cousin matches seem to "go together". This level of cluster analysis should show you a lot that looks familiar to you, while also giving insights that you haven't thought of before.

### Complete (6 cM and greater)

The third option is the researcher's delight, adding the matches under 20 cM that Ancestry doesn't include in the shared matches. This produces a [much more complex clustering diagram](Distant-matches), but nothing beats a complete analysis in terms of useful data

## Advanced options

![Advanced options](cluster/advanced-options.png)

The advanced options are provided to give more control over the clustering behavior.

### Minimum cluster size

![Minimum cluster size](cluster/minimum-cluster-size.png)

The minimum cluster size excludes matches that have very few shared matches. The default value is **3** and generally should not be changed. Increasing the value runs the risk of excluding valid matches. Decreasing the value tends to include a lot of false positives that simply distract from research.

The one case where it does make sense to reduce the cluster size is if you are working on a very specific genealogical question, such as trying to break through a brickwall. In a case like that, it might be worth accepting the false positives in order to find every match that might possibly yield the missing clue that you're looking for.

### Lowest centimorgans to cluster

![Lowest centimorgans to cluster](cluster/lowest-centimorgans-to-cluster.png)

This value is tied to the options for cluster completeness. As discussed above, there are really only two useful values here: 20 cM to include the shared matches visible on the Ancestry website, and 6 cM to include everything (assuming that you have downloaded the low-strength matches in the first place). You _can_ specify other values, but you probably shouldn't. Clusters work best with as much data as possible.

### Lowest centimorgans in shared matches

![Lowest centimorgans in shared matches](cluster/lowest-centimorgans-in-shared-matches.png)

This value controls which shared matches should be considered when generating clusters, and is also tied to the options for cluster completeness. As discussed above, there are really only two useful values here: 20 cM to include the shared matches visible on the Ancestry website, and 6 cM to include everything (assuming that you have downloaded the low-strength matches in the first place). You _can_ specify other values, but you probably shouldn't. Clusters work best with as much data as possible.

### Maximum gray percentage

![Maximum gray percentage](cluster/maximum-gray-percentage.png)

This value controls the maximum gray percentage in the generated cluster diagram. The gray percentage is measured on a scale of 0...100 where 0 is no gray at all and 100 is a solid gray background. Nobody has a solid gray background, but some people have an awful lot of gray, to the point that so much gray makes it difficult to interpret the more interesting clusters. You can reduce the total amount of gray by reducing this value. The default value is 5, limiting the gray to at most 5% of the background.

This value should be used with caution. Most people would be fine have less than 5% gray to start with, so any value between 5 and 100 would be equivalent for them. The default value is set lower than 100 by default for the benefit of those people who otherwise would have had significant gray and otherwise would get a very difficult diagram to work with.

Values below 100 introduce a form of data loss. Data loss is a bad thing... but massive amounts of gray are basically useless, so there's a tradeoff to make.

### Filter Test IDs to

![Filter Test GUIDs to](cluster/filter-test-guids-to.png)

This section accepts a list of test IDs, one per line, and creates a cluster diagram that contains only the matches with those IDs. If you're interested in looking at several clusters that are spread out on your main cluster diagram, you can copy the test IDs from your original clusters and paste them here. Reclustering in this way can be somewhat easier (and quicker!) than editing the spreadsheet by hand. 

Filtering the clusters to a smaller number of matches can also be helpful when investigating the under-20 cM matches, so that you are not overwhelmed by the huge number of low-strength matches in areas that you are not currently researching.

### Progress bar

![Progress bar](cluster/progress-bar.png)

The progress bar shows the clustering. 

Clustering progresses in two or three stages. First, the software compares every pair of matches to find which ones are most similar. This stage takes the longest amount of time. Then the clusters are formed by grouping the most similar matches together. If you are clustering he under-20 cM matches, those will be added as a third stage before the cluster report is saved at the end.