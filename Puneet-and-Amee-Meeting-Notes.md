# Code Walk-through Meeting notes (Edited by Puneet and Amee):

## Template: 
- Date 
- Tasks List
- Assignments
- Learnings

## March 23, 2021
### Task List:
1. get_out_degree : (i) Change projection from nodeid_src_dst to src, (ii) Change Line 1020 to fetch srcid (remove dst_id) (iii) Change the logic remove current if condition + while loop with a single while loop. In if statement we aren't checking src_id == node_id and that is a bug, needs to be fixed.
2. get_out_edges : (i) Change projection from nodeid_src_dst to nodeid_src, (ii) Get list vector : Same code as get_out_degree but add node_id in projection and check for cursor.src== node_id (iii) Decided that it returns only the vector of edge_ids.

### Assignments:
1. (APT) Send public key to Puneet
2. (APT) Make code changes for Task#1 and Task#2 above

### Questions:

Name of functions/file reviewed: standard_graph.cpp : APT to make a note of the functions

## March 22, 2021
### Task List:
1. Review Graph Structure for Std Graph in branch noattr
2. Review functions related to Insert Node in Graph in branch noattr
3. Resolve make errors on mac

### Assignments:
1. Review together on call (branch noattr)
2. **(PM):** edit the top level cmake file to make sure wt does not get made everytime. __<- update: done. I check for the wt binary in the wiredtiger top level directory.__

### Questions:
1. Why the concatenated index in edge table. Currently we have 3 indexes (src_nodeid, dst_nodeid, edge_src_dst), why edge_src_dst
2. Current implementation of get_out_edges scans using edge_src_dst replace it with search for src_nodeid for out-degree and dst_nodeid for in-degree function. 

Name of functions/file reviewed: common.h node, edge struct