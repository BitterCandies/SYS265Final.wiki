Server 2019 Core

DFS1: 172.16.1.17

DFS2: 172.16.1.18

Admin Pass/Admin2020!

Gateway: 172.16.1.2

DNS: 172.16.1.12,13

All work to install the Distributed File System was done on MGMT1.

  - Opened the server manager and added GRP31-DFS1 and GRP31-DFS2 to the server list.
  - Installed DFS Replication and File Server on both DFS1 and DFS2.
  - On DFS1, created a new share called dfs1 and set permissions so admins have full access and everyone else is read only.
  - The same was done for DFS2.
  - Added DFS Namespaces, DFS replication, File Server, and DFS Management Tools to MGMT1.
  - Opened the DFS manager on MGMT1 and created a new namespace leaving everything default except the mane which is   - grp31DFSshare and the permissions which all users have read and write access.
  - Within the namespace, created a folder called dfsShare
  - Added folder targets of \\grp31-dfs1\dfs1\ and \\grp31\dfs2\dfs2 to the folder
  - Clicked yes on the prompt to create a replication group
  - Set the primary member to GRP31-DFS1
  - Set it to use full mesh and left everything else default
  - Ran cat “testfile dfs1”> \\grp31-dfs1\dfs1\dfs1.txt to test if everything is working
  - Ran a ls command against \\grp31-dfs1\dfs1 and \\grp31-dfs2\dfs2 to make sure that the file was in both places
