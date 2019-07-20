# Stacks and Queues
## What is a Stack
_A stack is a data structure that consists of Nodes. Each Node references the next node in the stack, but does not reference it’s previous._

Common terminology for a stack is

**Push **- Nodes or items that are put into the stack are pushed
**Pop **- Nodes or items that are removed from the stack are popped
**Top **- This is the top of the stack.
**Peek **- When you Peek you will view the Top node in the stack. If the stack is empty, and you don’t Peek, you will receive a NullReferenceException if you attempt to Pop. .

## Stacks follow these concepts:

**FILO concept:** First In Last Out. This means that the first item in the stack, will be the last item out.

**LIFO concept:** Last In First Out This means that the last item in the stack, will be the first item out.

This is what a stack looks like:
Singly Linked List

Push O(1)
Pushing a node onto a stack will be an O(1) operation. This is because it takes the same amount of time, no matter how many nodes you have in the stack.

When adding a node, you essentially want to Push it into the stack and then re-assign the Top to newly added node.

Let’s walk through the steps:

First, you should have the node that you want to add. Here is an example of a Node that we want to add to the stack.
Singly Linked List

Next, you need to assign the Next property of Node5 to reference the same Node that Top is referencing. This will end up being Node4
Singly Linked List

Technically at this point, your new node is added to your stack, but there is no indication that it is the first node in the stack. To make this happen, you have to re-assign our reference type Top to the newly added node, Node5.
Singly Linked List

Congratulations! You completed a successful Push of Node5 onto the stack.
Here is the pseudo code to Push a node onto a stack:

ALOGORITHM Push(node)
//INPUT <-- Node to add
// OUTPUT <-- none

	node.Next <-- Top
	Top <-- node

Pop O(1)
Popping a node off a stack the action of removing a node from the top. When conducting a Pop, the Top node will be re-assigned to the node that lives below and the Top node is returned to the user.

Let’s try and Pop off Node5 from the stack. Here is a visual of the current state of our stack:

Singly Linked List

The first step of removing Node5 from the stack is to create a reference named Temp that points to the same node that Top points to.
Singly Linked List

Once you have created the new reference type, you now need to re-assign Top to the value that the Next property is referencing. In our visual, we can see that the Next property is pointing to Node4. We will re-assign Top to be Node4.
Singly Linked List

We can now remove Node5 safely without it affecting the rest of the stack. Before we do that though you may want to make sure that you clear out the Next property in your current Temp reference. This will ensure that no further references to Node4 are floating around the heap. This will allow our garbage collector to cleanly and safely dispose of the nodes correctly.
Singly Linked List

Finally, we return the Temp node.
Singly Linked List

Here is the pseudo code for a Pop

ALGORITHM Pop()
// INPUT <-- No input
/ OUTPUT <-- Top Node of stack

	Node temp <-- Top
	Top <-- Top.Next
	temp.Next <-- null
	return temp