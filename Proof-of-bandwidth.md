# Proposed methods
## Max-bandwidth verification
A node specifies a max-upload speed.  The higher this value, the more cloudcoins the node gets.

If a node specifies a higher max-upload speed than it can deliver, then it gets less cloudcoins than it would have gotten if it had specified the amount that it actually can deliver.  For example, a node claims it can upload 100mbps.  If it can actually deliver 100mbps, then it gets 100 cloudcoins.  If it can only deliver 50mbps, the network only gives it 40 cloudcoins.  If the node had claimed that it could deliver 50mbps and was able to deliver 50mbps, it would have received 50 cloudcoins.  (The relationship need not be linear as in this example.)

This provides incentive to accurately estimate your upload speed.  When purchasing a network connection (in real life), it is natural that a connection is more valuable for two things: speed and reliability.  The reward scheme described above matches that.




## Used-bandwidth verification