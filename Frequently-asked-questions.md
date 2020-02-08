* [Is a Macintosh version available?](#is-a-macintosh-version-available)
* [How can I set the maximum / minimum centimorgan limits to cluster?](#how-can-i-set-the-maximum--minimum-centimorgan-limits-to-cluster)

## Is a Macintosh version available?

Shared Clustering is Open Source. That means that anyone can take the code I've written, and run with it. I'd love for someone to contribute a Mac version, while I continue to focus on improving the algorithms themselves...

## How can I set the maximum / minimum centimorgan limits to cluster?

It's a bad idea to limit the clustering based on some cM cutoff value. Shared Clustering loves data. You won't hurt your results by including more matches, and you will get better clusters if Shared Clustering has more data to work with.

If you absolutely can't stand seeing the high-cM matches on the final chart, you can delete them by hand. The Excel chart is editable after all. You still benefit from including them in the calculations.

Shared Clustering already does have a control for the lower cM bound. That's in the [[Advanced Options section|Cluster-tab#Advanced-options]]. There are really only two useful minimum values: 20 cM and 6 cM. The 20 cM lower cutoff is useful mainly for people who want their clustering results to match the results shown on the Ancestry web site, since Ancestry doesn't show shared matches below 20 cM. You _can_ set the value to something else, but you don't want to. Limiting your data can only hurt your results.

Something that IS useful is to limit your results to a subset of clusters. Do a full run and decide which clusters you want to focus on. Those clusters might not be next to each other in the full diagram. You can then do a second run that filters to just the matches in those clusters. That will give you a much smaller diagram that can be easier to deal with. See the "Filter Test GUIDs to" option in the [[Advanced Options|Cluster-tab#Advanced-options]].