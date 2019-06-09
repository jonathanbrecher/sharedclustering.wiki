```diff
- Downloading is currently disabled pending some sort of acknowledgement
- from Ancestry that this tool will not overload or otherwise harm their website.

- Clustering can still be performed on m_*.csv and icw_*.csv files from DNAGedcom
- and on *.csv files from provided by MyHeritage for their AutoCluster feature.
```
The Download tab lets you download data from Ancestry. You need to download your data before you can cluster it on your local computer.

![Cluster default](download/default.png)

## Username and password

![Username and password](download/username-password.png)

You must enter your Ancestry DNA username and password and then click Sign In before using the rest of this tab.

The username will be saved, and restored if you quit and relaunch the application. For security, your password will not be saved and must be entered when you need it.

## Test name

![Test name](download/test-name.png)

The test name lets you specify which test to download data from.

Some people have access to multiple tests, either because they manage tests for several people or because other tests have been shared with them. If you only have access to one test, that will be the only option. 

For convenience, the number of matches in the test is shown to the right of the test name, after the test name is selected.

## Download completeness

![Download completeness](download/download-completeness.png)

There are three options for download completeness:

* Fast but incomplete (fourth cousin matches or higher &#x2014; usually 10 minutes or less)
* Slow and complete (all matches &#x2014; usually at least several hours)
* Endogamy special, for use with heavy endogamy (all matches, but only shared matches over 50 cM &#x2014; can take 24 hours or longer)

In general, you want to download as much data as possible. But downloading tens of thousands of matches can take a long time. Downloading just the fourth cousin matches is faster than downloading everything.

**Recommendation**: First, download just the fourth cousin matches quickly. Then start a new download to download all matches to a separate file. You can get a lot of information from clustering the fourth cousin matches while waiting for the rest of the data to download, then repeat the clustering when you have all of the data.

**To repeat**: You want as much data as you can get. Really. The clustering cannot be harmed by having more data. The clustering _can_ be harmed by having less data or incomplete data.

## Special notes for test takers with endogamy

The third downloading option, 'Endogamy special', is designed for test takers with heavy endogamy. This option should not be used in cases where it is possible to download all matches using the second option.

Endogamy is a term that means different things to different people. In Ancestry test results, endogamy results in lots of matches and LOTS of shared matches. A test taker with heavy endogamy could easily have 20,000 fourth cousin matches and 200,000 total matches. And every one of those 200,000 total matches could have hundreds or even thousands of shared matches. Since the downloading time is related to the number of shared matches to download, it could easily take weeks (or months!) to download all matches for a test taker with heavy endogamy.

The 'Endogamy special' downloading option downloads all matches, just as the second option does, but it only downloads the shared matches over 50 cM for each match. That much data can still take more than a day to download, but a few days is a lot more reasonable than a few months.

Again, this option should not be used in cases where it is possible to download all matches using the second option. But it's a functional backup for tests that simply cannot be downloaded completely in a reasonable amount of time.





## Advanced options

![Advanced options](download/advanced-options.png)

The advanced options are provided to give more control over the two default options for download completeness. If you change the values in the advanced options, then both of the two options for download completeness will be unselected.

Adjusting the advanced options is rarely necessary. It's mainly useful for people with endogamy, who have hundreds of thousands of total matches and thousands of shared matches per match. It can take literally weeks to download that much data, so even tough it's not a good idea to limit the amount of data to be downloaded, sometimes it's necessary just to get something to work with at all.

### Number of tests to retrieve

![Number of tests to retrieve](download/number-of-tests.png)

This value controls how many tests to retrieve, starting from the strongest match. For convenience, the number of third cousin matches, fourth cousin matches, and total matches is shown above, to the right of the test name.

### Highest shared match to retrieve

![Highest shared match to retrieve](download/highest-shared-match.png)

This value controls how many shared matches should be retrieved for each match. 

Since Ancestry never returns shared matches below 20 cM, the highest meaningful value here is the number of fourth cousin matches, as shown to the right of the test name.

For tests with endogamy, each match may have thousands of shared matches, making clustering both impractical and unhelpful. Downloading only the highest shared matches -- for example, only the top 200 shared matches -- can reduce download time significantly.

**Recommendation**: Don't adjust this value unless you know for sure that the majority of the test matches have hundreds or thousands of shared matches.

### Progress bar

![Progress bar](download/progress-bar.png)

The progress bar shows how much data has been downloaded. 

Downloading progresses in two stages. First, all of the match names are downloaded. This is equivalent to paging through the matches on the Ancestry web site, 50 matches per page. After all of the match names have been downloaded, a second patch downloads the shared matches for each match. Unsurprisingly, the first stage is fairly quick, while most of the download time is spent downloading the shared matches.