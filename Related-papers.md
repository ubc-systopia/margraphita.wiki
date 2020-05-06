While reading related work for this project, I have uncovered some papers that I find important:

- [LiveGraph: A Transactional Graph Storage System withPurely Sequential Adjacency List Scans](http://www.vldb.org/pvldb/vol13/p1020-zhu.pdf): I presented this paper at the NSS Seminar. The slides are available [here](https://docs.google.com/presentation/d/1ZS4ukc-XHNaVG_dfi9aBlGPIcnxJhMDKT9eSJfJnL88/edit#slide=id.g76e335066e_0_1)

- [Do We Need Specialized Graph Databases? Benchmarking Real-Time Social Networking Applications](https://event.cwi.nl/grades/2017/12-Apaci.pdf): relevant, the focus of evaluation is real-time Social Network analysis on graph DB vs RDBMS. Ingest updates from a Kafka queue to model the real-time scenario. Verdict: no.

-