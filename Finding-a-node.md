Although it is possible to [navigate a hierarchy](Navigating-a-node-tree) using the recursive method this method is most suited to tasks that affect all or a substantial proportion of the nodes.  It is not an ideal method when the requirement is to find a specific node because on average half of all the nodes must be traversed.  

This is OK when there are a small number of nodes or if only one node need to be retrieved.  But if the requirement is to find a succession of nodes, perhaps scattered throughout the hierarchy, then search half of all the nodes each time is not efficient.

Instead, compiled taxonomies include an index that 