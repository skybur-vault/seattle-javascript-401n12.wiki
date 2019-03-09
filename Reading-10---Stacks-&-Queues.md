**Stack:** A data structure that consists of nodes, where each node reference the next node but no the previous one (similar to a basic linked list). The stack uses a *last in, first out* order of operations(push and pop) and allows you to *peek* at the *top* (head) node to make sure it is not a *null* reference.

- `push()` is an O(1) operation that assigns the `.next` property of the new node the same reference that the `top` of the stack is holding. It then assigns the `top` a reference to the new node.

- `pop()` is an O(1) operation that removes the `top` node from the stack by storing a new reference to the top node, and then reassigning `top` to the value of the top node's `.next` reference.

- `peek()` is an O(1) operation that checks the value of `top` to make sure it is not `null` before trying to perform a `pop()` operation.

**Queue:** Uses a *first in, first out* approach unlike the stack and linked lists.
- `Front`: a reference to the first (head) node.
- `rear`: a reference to the last (tail) node.
- `enqueue()` an O(1) operation that adds a node to the queue. First, the rear node's `.next` property is assigned a reference to the new node. Then the `rear` is reassigned a reference to the new node.
- `dequeue()` an O(1) operation that removes the `head` node from the queue. First a temporary reference to the `head` node is created. The `head` is then reassigned a reference to the previous head node's `.next` property.
- `peek()` An O(1) operation that allows you to check the value of the queue's `front` reference to make sure it is not `null` before running any operations.