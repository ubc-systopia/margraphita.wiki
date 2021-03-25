# Code Walk-through Meeting notes (Edited by Puneet and Amee):

## Template: 
- Date 
- Tasks List
- Assignments
- Learnings

(APT): Amee
(PM) : Puneet

## March 24, 2021
### Task List with Assignment:
1. (APT) get_in_edges: Changes (i) remove the if from 1445, it's redundant (ii) Do all cursor operations in one go, open the cursor read the hit + populate the edge_id vector (iii) vector<edge> in_edges keep and update accordingly, the vector of int for index is not needed, extra computation + boundary bug.
2. (APT) get_out_edges: same changes as #1
3. (PM) Add index on edge_id in edge table, if not write optimized
4. (PM) node_attr remove we do not have attr format now.. it is a bit string (Line 207)
5. (PM) remove duplicate src_edge index on edge table
6. (APT) run the test
7. (PM) add_node: node_cursor is a global cursor why have it?
8. add_edge: while insertion how to handle edges with no mention of edge_id ... we cannot use raw mode i.e. auto incr + 1 nor can we use max edge_id assigned so far +1… computation overhead
9. (PM and APT) Read wiredTiger raw mode
10. (APT) compressing : check the representation of attributes attr in edge stuct
11. (PM) Line 1029 and Line 1040 in add_edge change to undirected that's a bug.

### Achievements

### Questions:
Add edge without edge_id how to handle? Global node cursor? 

Name of functions/file reviewed: standard_graph.cpp: APT to make a note of the functions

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