The Cluster tab lets you create cluster diagrams using the data that you downloaded from Ancestry.

![Cluster default](cluster/default.png)

## Saved data file

![Saved data file](cluster/saved-data-file.png)

The saved data file is the file that you saved previously using the [Download tab](Download-tab). You can type the path to the file or click the Select button to choose it from disk.

This field will be saved and restored if you relaunch the application.

## Cluster output file

![Cluster output file](cluster/cluster-output-file.png)

This is the name of the file that will contain the cluster analysis. You can type the path to the file or click the Select button to choose a location to save the file on disk.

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

The third option is the researcher's delight. Ancestry doesn't show shared matches below 20 cM on their website, and most people have tens of thousands of them. The weak matches only show up in a few places, for example in DNA Circles. They will also sometimes appear as search results if you search your matches by last name and the match has an accurate tree linked to their test results. Hardly anyone has looked at even a small fraction of their matches below 20 cM.

But the low strength matches can have incredibly useful information! There's nothing magical about the 20 cM cutoff used by Ancestry. You can have third cousins far below 20 cM. You can also have eighth cousins far above 20 cM. A clustering diagram groups matches based on similarity without regard to the happenstance of the strength of the match.

A complete clustering analysis produces output that is similar to the over-20 cM cluster, but then goes a step further by adding the matches under 20 cM into the clusters where they belong. Because Ancestry does not show the under-20 cM shared matches, those matches do not contribute to the nice square clusters lined up along the diagonal. Instead, the clusters are more spread out, with the associated under-20 cM matches added above and below each one.

Most people have a few hundred to a few thousand matches over 20 cM. Even though only some of the under-20 cM matches can be associated with the over-20 cM clusters, the complete clustering analysis typically includes _triple_ the number of matches as in the over-20 cM clusters by themselves. This is a HUGE resource to the genetic genealogist researcher who has probably never looked at most of those matches before.

The are only a few drawbacks to the complete analysis that prevent it from being the preferred clustering option. The first is obvious, but bears stating: You can't cluster data until you have downloaded that data, and downloading all matches can take a very long time. Also, the sheer amount of data can make the complete clustering report a little overwhelming. And the non-square clusters make it a little more difficult to interpret the clusters if you're not already familiar with what you're looking at. 

But in terms of useful data, nothing beats the complete analysis.

## Advanced options

![Advanced options](cluster/advanced-options.png)

The advanced options are provided to give more control over the two default options for download completeness. If you change the values in the advanced options, then both of the two options for download completeness will be unselected.

Adjusting the advanced options is rarely necessary. It's mainly useful for people with endogamy, who have hundreds of thousands of total matches and thousands of shared matches per match. It can take literally weeks to download that much data, so even tough it's not a good idea to limit the amount of data to be downloaded, sometimes it's necessary just to get something to work with at all.

### Minimum cluster size

![Minimum cluster size](cluster/minimum-cluster-size.png)

This value controls how many tests to retrieve, starting from the strongest match. For convenience, the number of third cousin matches, fourth cousin matches, and total matches is shown above, to the right of the test name.

### Lowest centimorgans to cluster

![Lowest centimorgans to cluster](cluster/lowest-centimorgans-to-cluster.png)

This value controls how many shared matches should be retrieved for each match. 

Since Ancestry never returns shared matches below 20 cM, the highest meaningful value here is the number of fourth cousin matches, as shown to the right of the test name.

For tests with endogamy, each match may have thousands of shared matches, making clustering both impractical and unhelpful. Downloading only the highest shared matches -- for example, only the top 200 shared matches -- can reduce download time significantly.

**Recommendation**: Don't adjust this value unless you know for sure that the majority of the test matches have hundreds or thousands of shared matches.

### Lowest centimorgans in shared matches

![Lowest centimorgans in shared matches](cluster/lowest-centimorgans-in-shared-matches.png)

This value controls how many shared matches should be retrieved for each match. 

Since Ancestry never returns shared matches below 20 cM, the highest meaningful value here is the number of fourth cousin matches, as shown to the right of the test name.

For tests with endogamy, each match may have thousands of shared matches, making clustering both impractical and unhelpful. Downloading only the highest shared matches -- for example, only the top 200 shared matches -- can reduce download time significantly.

**Recommendation**: Don't adjust this value unless you know for sure that the majority of the test matches have hundreds or thousands of shared matches.

### Lowest centimorgans in shared matches

![Lowest centimorgans in shared matches](cluster/lowest-centimorgans-in-shared-matches.png)

This value controls how many shared matches should be retrieved for each match. 

Since Ancestry never returns shared matches below 20 cM, the highest meaningful value here is the number of fourth cousin matches, as shown to the right of the test name.

For tests with endogamy, each match may have thousands of shared matches, making clustering both impractical and unhelpful. Downloading only the highest shared matches -- for example, only the top 200 shared matches -- can reduce download time significantly.

**Recommendation**: Don't adjust this value unless you know for sure that the majority of the test matches have hundreds or thousands of shared matches.

### Filter Test GUIDs to

![Filter Test GUIDs to](cluster/filter-test-guids-to.png)

The progress bar shows how much data has been downloaded. 

Downloading progresses in two stages. First, all of the match names are downloaded. This is equivalent to paging through the matches on the Ancestry web site, 50 matches per page. After all of the match names have been downloaded, a second patch downloads the shared matches for each match. Unsurprisingly, the first stage is fairly quick, while most of the download time is spent downloading the shared matches.

### Progress bar

![Progress bar](cluster/progress-bar.png)

The progress bar shows how much data has been downloaded. 

Downloading progresses in two stages. First, all of the match names are downloaded. This is equivalent to paging through the matches on the Ancestry web site, 50 matches per page. After all of the match names have been downloaded, a second patch downloads the shared matches for each match. Unsurprisingly, the first stage is fairly quick, while most of the download time is spent downloading the shared matches.