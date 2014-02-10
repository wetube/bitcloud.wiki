Gateways are the special nodes that act as an entry point into a specific storage grid for users and publishers. Each [private grid](https://github.com/wetube/bitcloud/wiki/Bitcloud-Private-Grids) is created by the first gateway of that grid. That gateway then controls which [storage nodes](https://github.com/wetube/bitcloud/wiki/Bitcloud-Storage-Nodes) can become gateways in that particular grid.

When a [user](https://github.com/wetube/bitcloud/wiki/Bitcloud-Users) requests a specific file from a private grid, parts of the file are collected by the gateway from many different storage nodes. The gateway then puts those pieces together and checks to make sure that the correct data is being sent to the user. If the gateway notices a problem, it punishes the storage node who sent the wrong data.

In the public grid, all storage nodes also act as gateways. This is one of the reasons the public grid will have similar problems to other distributed storage systems that don't offer financial incentives for nodes (i2p, freenet, emule, Maidsafe).

#### Original Gateways

Under construction.