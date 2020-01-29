# The Stack
### A stack is a data structure that consists of Nodes. Each Node references the next Node in the stack, but does not reference its previous.

## A stack terminology is : 
1. **Push **- Nodes or items that are put into the stack are pushed
2. **Pop **- Nodes or items that are removed from the stack are popped. When you attempt to pop an empty stack, you will receive a NullReferenceException
3. **Top **- This is the top of the stack.
4. **Peek **- When you peek you will view the top Node in the stack.

## Stacks follow these concepts:
1. **FILO **=> _First In Last Out_
This means that the first item added in the stack will be the last item popped out of the stack.

1. **LIFO **=> _Last In First Out_
This means that the last item added to the stack will be the first item popped out of the stack.

## Stack Visualization
* **Push O(1)**
- Pushing a Node onto a stack will always be an O(1) operation. This is because it takes the same amount of time no matter how many Nodes (n) you have in the stack.
- When adding a Node, you push it into the stack by assigning it as the new top, with its next property equal to the original top.


* **Pop O(1)**
- Popping a Node off a stack is the action of removing a Node from the top. When conducting a pop, the top Node will be re-assigned to the Node that lives below and the top Node is returned to the user.

* **Peek O(1)**
- When conducting a peek, you will only be viewing the top Node of the stack. Traditionally, you always want to peek before conducting a pop. This will ensure that you do not receive a NullExceptionError on your pop action.

------------------------------------------------------------------------------------------------------------------------

# What is a Queue
_* Common terminology for a queue is_
1. **Enqueue **- Nodes or items that are added to the queue.
2. **Dequeue **- Nodes or items that are removed from the queue.
3. **Front **- This is the front/first Node of the queue.
4. **Rear** - This is the rear/last Node of the queue.
5. **Peek **- When you peek you will view the top Node in the queue. If the queue is empty, and you don’t peek, you will receive a NullReferenceException.

1. **FIFO **=> _First In First Out_
This means that the first item in the queue will be the first item out of the queue.

2. **LILO **=> _Last In Last Out_
This means that the last item in the queue will be the last item out of the queue.

## Queue Visualization
* **Enqueue O(1)**
- When you add an item to a queue, you use the enqueue action. This is done with an O(1) operation in time because it does not matter how many other items live in the queue (n); it takes the same amount of time to perform the operation.

* **Dequeue O(1)**
- When you remove an item from a queue, you use the dequeue action. This is done with an O(1) operation in time because it doesn’t matter how many other items are in the queue, you are always just removing the front Node of the queue.

* **Peek O(1)**
- When conducting a peek, you will only be viewing the front Node of the queue. Traditionally, you always want to peek before conducting a dequeue. This will ensure that you do not receive a NullExceptionError on your dequeue action.





















