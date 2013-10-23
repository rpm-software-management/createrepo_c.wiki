* Move package count from <metadata> element in primary.xml to repomd.xml
 * [https://bugzilla.redhat.com/show_bug.cgi?id=1022004](https://bugzilla.redhat.com/show_bug.cgi?id=1022004)
 * Pros:
 * Deliver accurate number of packages will be pretty simple - the number could be generated after the primary.xml is done.
 * Cons: 
 * Serious change of repodata format