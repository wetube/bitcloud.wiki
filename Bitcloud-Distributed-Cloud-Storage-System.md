![Bitcloud Distributed Cloud Storage System](https://github.com/wetube/bitcloud/blob/master/img/structure.png?raw=true)

The Bitcloud distributed cloud storage system involves four different participants: storage nodes, gatekeepers, publishers, and users.

I. Storage Nodes

Storage nodes are the nodes on the Bitcloud network that are actually storing all the data. They get paid by publishers for storing the data and sharing it to users. As long as they deliver the correct content to the user, they are paid for their work. All of the data they store is encrypted, which means they don't what they are storing. Storage nodes also only have a portion of the entire file requested by a user.

II. Gateways

Gateways are basically storage nodes with a good reputations. When a user requests a file, parts of the file are collected from many different storage nodes. The gateway then puts those pieces together and checks to make sure that the correct data is being sent to the user. If the gateway notices a problem, it punishes the storage node who sent them the wrong data.

III. Publishers

Publishers are the people or decentralized applications who are sending data into the node pool. They pay the storage nodes for storing all of their content. They also have the final say on whether or not the correct data has been sent to the user. Once the publisher confirms that the user has received the correct data, the escrow payment can be released.

IV. Users

Users are just the people who are requesting specific data from the Bitcloud node pool. For example, it could be someone watching a video on WeTube.