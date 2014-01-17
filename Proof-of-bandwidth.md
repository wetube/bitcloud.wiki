# Proposed methods
## Max-bandwidth verification
**A node specifies a max-upload speed.  The higher this value, the more cloudcoins the node gets.**

If a node specifies a higher max-upload speed than it can deliver, then it gets less cloudcoins than it would have gotten if it had specified the amount that it actually can deliver.  For example, a node claims it can upload 100mbps.  If it can actually deliver 100mbps, then it gets 100 cloudcoins.  If it can only deliver 50mbps, the network only gives it 40 cloudcoins.  If the node had claimed that it could deliver 50mbps and was able to deliver 50mbps, it would have received 50 cloudcoins.  (The relationship need not be linear as in this example.)

This provides incentive to accurately estimate your upload speed.  When purchasing a network connection (in real life), it is natural that a connection is more valuable for two things: speed and reliability.  The reward scheme described above matches that.

### How to verify
Nodes can randomly check other nodes to see if they are capable of providing the claimed bandwidth.  This will "waste" a significant amount of bandwidth.

A suitable analogy may be that Bitcoin uses a Proof of Work verification, and in the process wastes a lot of work (CPU/GPU/ASIC processing power).  Bitcloud uses a Proof of Bandwidth verification, and in the process will waste a lot of bandwidth.  A flaw in this analogy is that Bitcoin is not meant to provide significant quantities of the thing it wastes to its users, while that seems to be the goal of Bitcloud.

Bandwidth verification would have to consume a relatively small part of a node's total throughput.  If a node claims 100mbps upload then in 10 minutes the traffic from verification could reasonably total 6gbit (10% of 60gbit total available throughput).

A fundamental part of this solution is that the traffic of nodes doing verification downloads from other nodes is indistinguishable from the traffic that comes from users.

A problem is that if a node is under any sizeable load such as serving on average 40mbps of its total 100mbps upload to users, then nodes performing verification may observe that it can only supply 60mbps on average.  To allow for this, a node broadcasts a claim of how much data it has transferred in a given time period and this is used to determine if the verification vs. claimed upload speed difference is acceptable.  This leads to a problem of the node cheating by falsely reporting that claim of total data transfer.

However, every node that is doing verification transfers from that node, and all the users doing "useful" transfers from that node also broadcast their claims.  These claims should match (within some tolerance).  Since downloading from a node is not a free action, these claims are expensive to spoof.

A problem is that this does not incentivize actually making files available for download.

## Used-bandwidth verification
**The more data a node transfers, the more cloudcoins a node gets.**