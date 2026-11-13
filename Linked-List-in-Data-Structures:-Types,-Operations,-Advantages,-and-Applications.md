
# Introduction

A Linked List is an important linear data structure used to store and manage data dynamically. Unlike arrays, where elements are stored in contiguous memory locations, a Linked List stores elements in separate memory locations and connects them using pointers.

Each element in a Linked List is called a node. Every node contains two main parts: data and a pointer that stores the address of the next node.

[Linked Lists](https://www.tpointtech.com/linked-list-in-data-structure) are widely used in computer science because they provide flexible memory management and make insertion and deletion operations easier.

In this article, we will explore the Linked List in Data Structures, its representation, types, operations, implementation, advantages, disadvantages, and real-world applications.

**What Is a Linked List?**

A Linked List is a linear data structure consisting of a collection of nodes connected through pointers. Each node stores a data value and a reference to another node.

The first node of a Linked List is called the Head, while the last node generally points to NULL, indicating the end of the list.

Unlike arrays, Linked Lists do not require continuous memory allocation. Nodes can be stored at different memory locations and connected through pointers.

Example:

Consider a Linked List containing four elements: 10, 20, 30, and 40.

The structure can be represented as:

10 → 20 → 30 → 40 → NULL

Here:

10 is the first node.

20 and 30 are intermediate nodes.

40 is the last node.

NULL indicates the end of the list.

Representation of a Linked List

A Linked List consists of nodes, and each node contains two important components:

Data: Stores the actual value or information.

Next Pointer: Stores the address or reference of the next node.

A simple node structure in C can be represented as:

struct Node {
    int data;
    struct Node *next;
};

In this structure, data stores an integer value, while next stores the address of the next node.

The Head pointer stores the address of the first node and is used to access the entire Linked List.

**Why Use a Linked List Over an Array?**

Arrays and Linked Lists are both used to store collections of data, but they have different characteristics.

Some limitations of arrays include:

Arrays generally have a fixed size once created.

Increasing an array's capacity may require allocating a new array and copying elements.

Inserting or deleting elements in the middle may require shifting other elements.

Arrays generally require contiguous memory allocation.

A Linked List helps overcome several of these limitations.

Important benefits:

It supports dynamic memory allocation.

Its size can grow or shrink during program execution.

Nodes do not need to occupy contiguous memory locations.

Insertion and deletion can be efficient when the required node or position is already known.

**Types of Linked List**

Linked Lists are classified into four major types based on how their nodes are connected.

1. Singly Linked List

A Singly Linked List is the simplest type of Linked List. Each node contains data and a pointer to the next node.

The last node points to NULL.

Representation:

10 → 20 → 30 → 40 → NULL

Characteristics:

Each node contains one next pointer.

Traversal is possible only in the forward direction.

It requires less pointer memory than a doubly linked list.

It is simple to implement.

2. Doubly Linked List

A Doubly Linked List is a type of Linked List in which every node contains three components:

Previous pointer.

Data.

Next pointer.

The previous pointer stores the address of the preceding node, while the next pointer stores the address of the following node.

Representation:

NULL ← 10 ⇄ 20 ⇄ 30 ⇄ 40 → NULL

Characteristics:

Supports forward and backward traversal.

Makes deletion easier when a reference to the node is available.

Requires additional memory for previous pointers.

Provides more flexible navigation.

3. Circular Linked List

A Circular Linked List is a type of Linked List in which the last node points back to the first node instead of pointing to NULL.

This creates a circular structure.

Representation:

10 → 20 → 30 → 40 → (back to 10)

Characteristics:

The last node connects to the first node.

There is no NULL pointer at the end of a non-empty circular list.

Traversal can continue repeatedly.

It is useful for applications involving repeated cycles.

4. Circular Doubly Linked List

A Circular Doubly Linked List combines the features of a Doubly Linked List and a Circular Linked List.

Each node contains a previous pointer and a next pointer. The last node connects to the first node, and the first node connects back to the last node.

Characteristics:

Supports forward and backward traversal.

The last node points to the first node.

The first node points back to the last node.

It is useful for applications requiring continuous bidirectional navigation.

**Operations of a Linked List**

A Linked List supports several basic operations that help manage and manipulate its elements.

1. Insertion

Insertion is the process of adding a new node to a Linked List.

There are three common insertion operations:

Insertion at the Beginning:

A new node is added before the current Head node. The new node becomes the Head of the list.

Insertion at the End:

A new node is added after the last node. Its next pointer is set to NULL.

Insertion at a Specific Position:

A new node is inserted between two existing nodes by updating their pointers.

2. Deletion

Deletion is the process of removing an existing node from a Linked List.

Common deletion operations include:

Deletion at the Beginning: Removes the first node and updates the Head pointer.

Deletion at the End: Removes the last node and updates the next pointer of the previous node.

Deletion at a Specific Position: Removes a selected node and connects its previous node to its next node.

3. Traversal

Traversal means visiting each node of the Linked List one by one to access or display its data.

The traversal process generally starts from the Head node and continues until the last node is reached.

4. Searching

Searching is used to find a particular element in a Linked List.

The process starts from the Head node and compares each node's data with the required value until the element is found or the list ends.

**Implementation of Linked List Using Python**

The following Python program demonstrates how to create and display a simple Singly Linked List.

# Define a Node class
class Node:
    def __init__(self, data):
        self.data = data
        self.next = None


# Define a Linked List class
class LinkedList:
    def __init__(self):
        self.head = None

    # Insert a node at the end
    def insert(self, data):
        new_node = Node(data)

        if self.head is None:
            self.head = new_node
            return

        current = self.head

        while current.next:
            current = current.next

        current.next = new_node

    # Display the Linked List
    def display(self):
        current = self.head

        while current:
            print(current.data, end=" -> ")
            current = current.next

        print("NULL")


# Create a Linked List
ll = LinkedList()

ll.insert(10)
ll.insert(20)
ll.insert(30)
ll.insert(40)

print("Linked List:")
ll.display()

Output:

Linked List:
10 -> 20 -> 30 -> 40 -> NULL

In this program, the Node class creates individual nodes, while the LinkedList class manages the nodes and provides insertion and display operations.

**Advantages of Linked List**

Linked Lists provide several advantages over traditional arrays.

Dynamic Size: A Linked List can grow or shrink according to the application's requirements.

Efficient Insertion: New nodes can be inserted without shifting existing elements.

Efficient Deletion: Nodes can be removed by updating pointer connections.

Flexible Memory Allocation: Nodes can be stored at different memory locations.

Implementation of Other Data Structures: Linked Lists can be used to implement stacks, queues, and other structures.

**Disadvantages of Linked List**

Despite their advantages, Linked Lists also have some limitations.

Additional Memory: Each node requires extra memory to store pointer information.

Sequential Access: Elements cannot generally be accessed directly using an index.

Traversal Time: Searching for an element may require visiting multiple nodes.

Complex Implementation: Pointer management can make implementation more difficult.

Poor Cache Locality: Nodes may be stored in different memory locations, which can reduce cache efficiency compared with arrays.

**Applications of Linked List**

Linked Lists are used in several computer science applications where dynamic data management is required.

Some common applications include:

Stack Implementation: Linked Lists can be used to implement stacks with dynamic memory allocation.

Queue Implementation: They support efficient insertion and deletion operations in queue structures.

Graph Representation: Adjacency lists use linked structures to represent connections between graph vertices.

Polynomial Representation: Linked Lists can store polynomial coefficients and their corresponding exponents.

Memory Management: Linked structures are used in certain memory allocation and management systems.

Browser Navigation: Doubly linked structures can help manage backward and forward navigation.

Music Playlists: Linked structures can support navigation between songs.

Undo and Redo Operations: Linked structures can help maintain sequences of previous and next states.

**Conclusion**

A Linked List is an important linear data structure that stores data in connected nodes. Unlike arrays, it supports dynamic memory allocation and allows elements to be inserted or deleted by updating pointer connections.

Singly Linked Lists, Doubly Linked Lists, Circular Linked Lists, and Circular Doubly Linked Lists are the four major types of Linked Lists.

Although Linked Lists require additional pointer memory and do not support direct random access, they are useful in applications involving dynamic data management, stacks, queues, graphs, and memory management.

Understanding Linked Lists is essential for students learning Data Structures and Algorithms because they form the foundation for many advanced data structures.

To explore more data structures, algorithms, programming examples, and computer science tutorials, visit TPointTech.