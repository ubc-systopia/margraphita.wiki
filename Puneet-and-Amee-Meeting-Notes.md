# This is a journal of meeting notes (Edited by Puneet and Amee):

## Template: 
- Date 
- Tasks List
- Assignments
- Learnings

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