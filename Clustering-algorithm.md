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
