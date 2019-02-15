# Linked Lists

**Linked List:**
<br> A data structure that contains nodes that link (point by reference) to the `next` node in the list.
<br> `HEAD --> Node --> Node --> Node --> Null`

**Node:**
<br> Individual items in a linked list that store their value, a reference to the `next` node, and potentially a reference to the `previous` node.

**Head:**
<br> The first node in a linked list.

**Current:**
<br> The node that is currently being observed.

**Singly/Doubly Linked:**
<br> All nodes in a linked list have a reference to the `next` node. If this is the only node reference each node contains, it is a singly linked list. If each node has a reference to the `next` and `previous` node, it is a doubly linked list. We rely on these references to traverse a linked list, we're not able to iterate over them with a for loop or forEach. We are able to use a while loop to check that the value of `next` is not null (the end of the list). 

**Circular Linked List:**
<br> A linked list where the last node, the `tail`, points to the first node in the list instead of `null`.
***

**Linear/Non-Linear Data Structures:**
<br> If a data structure has to be traversed in sequence, it is a linear data structure. Arrays and linked lists are examples of linear data structures, where the order matters. If the items in a data structure are not arranged in a particular order and can be traversed non-sequentially, it is a non-linear data structure.

**Static/Dynamic Data Structure:**
<br> A static data structure needs to have its resources allocated at the time of its creation. The initially allocated resources do not change, if more memory is needed, the contents of the data structure would have to be moved into a new structure with the required amount of memory. A dynamic data structure does not require all of its resources to be allocated at the time of creation. It is able to adapt as the contents change. 

**Memory Allocation:**
<br> Arrays require a contiguous block of storage in memory. Since nodes in linked lists contain references to the next node, the nodes can be saved anywhere in memory and do not need to be a part of a contiguous block.