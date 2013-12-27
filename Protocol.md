# Introduction

**Bitcloud** is a new protocol based on the ideas of *Bittorrent*, *Bitcoin*, *Mastercoin* and *Datacoin* that is meant to change human way of interchange information forever.

Users adhering to this protocol will be able to:

* Upload any file to the Bitcloud net and make it available to anyone.
* Download and stream the content.
* Select moderation.
* Earn money from advertising, or disable advertising.


Nodes adhering to this protocol will be able to:

* Generate and earn money in relation to the bandwidth they share.
* Select what content they cache and serve by selecting moderators.

Moderators adhering to this protocol will be able to:

* Approve user content.
* Categorize content.
* Approve nodes.
* Earn money throughout advertising.

Any person can become a User, a Node and a Moderator at any time. In addition to  this, there will be Client Applications, which serve as an interface to the general protocol named Bitcloud.
We are presenting Wetube as the primary interface for our first version, but programmers can make any kind of interface, providing that they follow the rules described in this protocol.

# General structure

Nodes are the primordial base for the Bitcloud network, and most of the work is done there.
Nodes run the program *bitcloud*. This program maintains a cache of files served and provides the necessary bandwidth for the *Client Applications* to work.
Nodes also do the important work of providing [Proof of Work](https://github.com/wetube/bitcloud/wiki/Proof-of-Bandwidth) so the  cloud runs consistently and everyone generates the money they only deserve.
