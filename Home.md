Welcome to the project wiki!

This is the C++ implementation of the GraphAPI project that implements various representations of the graphs (Adjacency List, CSR etc.) and uses the WiredTiger KV store as the storage engine. We implement the graph representations, and the benchmark code to measure the performance of these systems.
### Prerequisites:
- The project works with [WiredTiger v3.2.1](http://source.wiredtiger.com/3.2.1/index.html). Wiredtiger is configured as a git submodule for this project. Running `cmake` should initialize the submodule, and run autoconf on it.


