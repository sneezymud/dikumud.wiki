DikuMUD is a from-scratch opensource MUD that is the original ancestor of many MUDs living and extinct. The project started in 1990 and made only two official releases in 1991. DikuMUD is opensource software available under the [DikuMUD License](/sneezymud/dikumud/blob/master/doc/license.doc), which among other things forbids making a profit using DikuMUD. It also forbids "publishing" DikuMUD without contacting the authors first, a restriction I utterly failed to comply with. For more information consult [Wikipedia](https://en.wikipedia.org/wiki/DikuMUD).

DikuMUD is preserved specifically here because it is the parent of [SillyMUD](/sneezymud/sillymud) (based on its first release), which in turn gave birth to [SneezyMUD](/sneezymud/sneezymud). Of course, there are MANY more than just these two descendants in DikuMUD's family tree.

What I have done here is checked in the first release, then wiped the source and checked the second release in on top of it. This way you can easily view the changes made between releases.

These two checkins represent the best copies I could find on the Net:

* [gamma commit](/sneezymud/dikumud/commit/ef234818cf8b4313c4454b4c423c4866b41878970)
* [alfa commit](/sneezymud/dikumud/commit/f3a5f410c2b7fe5b10f94a6ecb83d61580f610bf)

## DikuMUD "diku-linux.tar.gz" gamma release

This is the first release, from March 1991. It's actually a Linux port that was done in November 1992, and is the only copy of gamma I could find on the net. It contained some pointless exe flags that I cleaned up, probably from the original release. All other copies of gamma I could find that do not have the above filename are in fact the same archive only dirtier - run once in 1994 and re-archived, including a fresh playerfile and boot log. It appears the port involved mainly socket-related changes. You can see some of those changes being reverted in the diff between alfa

## DikuMUD alfa release

There is only one copy of alfa available on the net, period. It appears to be pristine, except that the file timestamps are all from November 1991, and alfa was released in July. I don't consider it likely that changes were made to this copy after release, but you can never tell.