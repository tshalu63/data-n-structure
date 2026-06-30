# 📘 Data Structures Interview Notes
> Part 1 - Basics

**Placement Focus:** TCS | Infosys | Accenture | Capgemini | Cognizant | Wipro

---

# 1. What is Data Structure?

A **Data Structure (DS)** is a way of organizing and storing data so that operations like searching, inserting, deleting, and updating can be performed efficiently.

### Why do we use Data Structures?

- Organize data efficiently
- Improve program performance
- Reduce execution time
- Optimize memory usage

### Examples

- Array
- Linked List
- Stack
- Queue
- Tree
- Graph

---

# 2. Storage Structure vs File Structure

| Storage Structure | File Structure |
|-------------------|---------------|
| Stored in Main Memory (RAM) | Stored in Secondary Memory (Disk) |
| Temporary Storage | Permanent Storage |
| Faster Access | Slower Access |
| Used while program is running | Used for long-term data storage |

### Interview Tip

**Storage Structure → RAM**

**File Structure → Hard Disk**

---

# 3. Applications of Data Structures

Data Structures are used in many computer science fields.

### Common Applications

- Operating System
- Database Management System (DBMS)
- Artificial Intelligence (AI)
- Compiler Design
- Computer Graphics
- Numerical Analysis
- Statistical Analysis

---

# 4. Linear vs Non-Linear Data Structure

| Linear | Non-Linear |
|---------|------------|
| Data is stored sequentially | Data is stored hierarchically or as a network |
| Easy to traverse | Multiple paths are possible |
| One-to-One relationship | One-to-Many relationship |

### Examples

**Linear**
- Array
- Linked List
- Stack
- Queue

**Non-Linear**
- Tree
- Graph

---

# 5. Array

An **Array** stores elements of the same data type in **contiguous memory locations**.

### Features

- Fixed Size
- Fast Access using Index
- Random Access
- Stores Similar Data Types

### Advantages

- Fast element access (O(1))
- Easy Traversal

### Disadvantages

- Fixed Size
- Insertion and Deletion are costly

---

# 6. Linked List

A **Linked List** is a collection of nodes connected using pointers.

Each node contains:
- Data
- Address of Next Node

### Features

- Dynamic Size
- Non-Contiguous Memory
- Easy Insertion and Deletion

### Types

- Singly Linked List
- Doubly Linked List
- Circular Linked List

---

# 7. Array vs Linked List

| Array | Linked List |
|--------|-------------|
| Contiguous Memory | Non-Contiguous Memory |
| Fixed Size | Dynamic Size |
| Fast Random Access | Sequential Access |
| Insertion Slow | Insertion Fast |
| Deletion Slow | Deletion Fast |

### Interview Question

**Which is better?**

- Use **Array** when fast access is required.
- Use **Linked List** when frequent insertion/deletion is required.

---

# 8. Dynamic Memory Allocation

Dynamic Memory Allocation allows memory to be allocated during **runtime** instead of compile time.

### Advantages

- Efficient Memory Usage
- Dynamic Size
- Reduces Memory Wastage

### Used In

- Linked List
- Stack
- Queue
- Tree
- Graph

---

# 9. Pointer Usage in Data Structures

Pointers store the address of another variable.

### Common Uses

- Linked List
- Stack (Linked List Implementation)
- Queue (Linked List Implementation)
- Tree
- Graph

### Interview Point

Without pointers, dynamic data structures cannot be implemented efficiently.

---

# 10. Dynamic Data Structure

Dynamic Data Structures can grow or shrink during program execution.

### Examples

- Linked List
- Stack (Linked List)
- Queue (Linked List)
- Tree
- Graph

### Static vs Dynamic

| Static | Dynamic |
|---------|----------|
| Fixed Size | Variable Size |
| Array | Linked List |

---

# Quick Revision

✅ Data Structure → Organize Data Efficiently

✅ Storage Structure → RAM

✅ File Structure → Disk

✅ Linear → Array, Stack, Queue, Linked List

✅ Non-Linear → Tree, Graph

✅ Array → Contiguous Memory

✅ Linked List → Pointer Based

✅ Dynamic Memory → Runtime Allocation

✅ Pointer → Stores Address

✅ Dynamic DS → Size Changes at Runtime

---

# 📘 Data Structures Interview Notes
> Part 2 - Stack & Queue

**Placement Focus:** TCS | Infosys | Accenture | Capgemini | Cognizant | Wipro

---

# 1. Stack

A **Stack** is a **Linear Data Structure** that follows the **LIFO (Last In First Out)** principle.

> The last element inserted is the first element removed.

### Real-Life Examples

- Stack of Plates
- Browser Back Button
- Undo Operation (Ctrl + Z)
- Function Calls (Recursion)

### Basic Operations

| Operation | Description |
|-----------|-------------|
| Push | Insert an element |
| Pop | Remove the top element |
| Peek (Top) | View the top element |
| isEmpty() | Check whether stack is empty |
| isFull() | Check whether stack is full (Array Implementation) |

### Working of Stack

```

Push(10)

Top
10

---

Push(20)

Top
20
10

---

Push(30)

Top
30
20
10

---

Pop()

Top
20
10

Removed → 30

```

### Time Complexity

| Operation | Complexity |
|-----------|------------|
| Push | O(1) |
| Pop | O(1) |
| Peek | O(1) |
| Search | O(n) |

### Advantages

- Fast insertion and deletion
- Simple implementation
- Efficient memory usage

### Disadvantages

- Only top element is accessible
- Overflow and Underflow may occur

### Applications

- Function Call Stack
- Recursion
- Undo / Redo
- Browser History
- Expression Evaluation
- Parenthesis Matching
- Backtracking Algorithms

---

# 2. LIFO

**LIFO = Last In First Out**

The last inserted element is removed first.

### Example

```

Push : 10 20 30

Top
30
20
10

Pop → 30

```

### Used In

- Stack
- Function Calls
- Undo Feature

---

# 3. Queue

A **Queue** is a **Linear Data Structure** that follows the **FIFO (First In First Out)** principle.

> The first element inserted is the first element removed.

### Real-Life Examples

- Ticket Counter
- Printer Queue
- ATM Line
- CPU Scheduling

### Basic Operations

| Operation | Description |
|-----------|-------------|
| Enqueue | Insert element |
| Dequeue | Remove element |
| Front | First element |
| Rear | Last element |
| isEmpty() | Check queue is empty |
| isFull() | Check queue is full (Array Implementation) |

### Working of Queue

```

Enqueue(10)

Front Rear
10

---

Enqueue(20)

Front    Rear
10 20

---

Enqueue(30)

Front       Rear
10 20 30

---

Dequeue()

Front   Rear
20 30

Removed → 10

```

### Time Complexity

| Operation | Complexity |
|-----------|------------|
| Enqueue | O(1) |
| Dequeue | O(1) |
| Front | O(1) |
| Rear | O(1) |
| Search | O(n) |

### Advantages

- Fair processing (FIFO)
- Efficient insertion and deletion
- Suitable for scheduling tasks

### Disadvantages

- Middle element cannot be accessed directly
- Overflow and Underflow may occur

### Applications

- CPU Scheduling
- Printer Queue
- Network Packet Processing
- BFS (Breadth First Search)
- Call Center Systems
- Task Scheduling

---

# 4. FIFO

**FIFO = First In First Out**

The first inserted element is removed first.

### Example

```

Enqueue : 10 20 30

Front
10 20 30
       Rear

Dequeue → 10

```

### Used In

- Queue
- Printer
- Scheduling
- Ticket Booking

---

# 5. Stack vs Queue

| Stack | Queue |
|--------|-------|
| LIFO | FIFO |
| Insert → Push | Insert → Enqueue |
| Delete → Pop | Delete → Dequeue |
| One End | Two Ends |
| Top Pointer | Front & Rear Pointer |
| Faster for Backtracking | Better for Scheduling |

### Memory Trick

**Stack**

```
Books

3
2
1

Take → 3
```

**Queue**

```
People in Line

A B C D

Leave → A
```

---

# 6. Push vs Pop

| Push | Pop |
|------|-----|
| Insert Element | Remove Element |
| Top Increases | Top Decreases |
| O(1) | O(1) |

---

# 7. Enqueue vs Dequeue

| Enqueue | Dequeue |
|----------|----------|
| Insert at Rear | Delete from Front |
| Queue Operation | Queue Operation |
| O(1) | O(1) |

---

# 8. Stack Overflow vs Stack Underflow

| Stack Overflow | Stack Underflow |
|----------------|-----------------|
| Stack is Full | Stack is Empty |
| Push is not Possible | Pop is not Possible |

### Example

```
Size = 3

Push 10
Push 20
Push 30

Push 40

❌ Overflow
```

---

# 9. Queue Overflow vs Queue Underflow

| Queue Overflow | Queue Underflow |
|----------------|-----------------|
| Queue is Full | Queue is Empty |
| Enqueue Fails | Dequeue Fails |

---

# 10. Interview Questions

### Why does Stack use LIFO?

Because only the **Top** element is accessible. The last inserted element remains on the top, so it is removed first.

---

### Why does Queue use FIFO?

Because elements are inserted from the **Rear** and removed from the **Front**, maintaining the order of insertion.

---

### Why is Recursion implemented using Stack?

Every function call is stored in the **Call Stack**. When a function finishes, it returns in the reverse order (LIFO).

---

### Can Stack be implemented using an Array?

✔ Yes

---

### Can Stack be implemented using a Linked List?

✔ Yes

---

### Can Queue be implemented using an Array?

✔ Yes

---

### Can Queue be implemented using a Linked List?

✔ Yes

---

### Which data structure is used in BFS?

✔ Queue

---

### Which data structure is used in DFS?

✔ Stack

---

### Which data structure is used for Undo?

✔ Stack

---

### Which data structure is used in CPU Scheduling?

✔ Queue

---

# Quick Revision

✅ Stack → LIFO

✅ Queue → FIFO

✅ Push → Insert in Stack

✅ Pop → Delete from Stack

✅ Enqueue → Insert in Queue

✅ Dequeue → Delete from Queue

✅ Stack → One End

✅ Queue → Two Ends

✅ DFS → Stack

✅ BFS → Queue

✅ Browser Back → Stack

✅ Printer Queue → Queue

✅ Recursion → Stack

---
# 📘 Data Structures Interview Notes
> Part 3 - Trees

**Placement Focus:** TCS | Infosys | Accenture | Capgemini | Cognizant | Wipro

---

# 1. Tree

A **Tree** is a **Non-Linear Data Structure** used to represent hierarchical data.

It consists of **Nodes** connected by **Edges**.

### Real-Life Examples

- Family Tree
- Folder Structure
- Company Hierarchy
- HTML DOM

---

# 2. Basic Terminology

| Term | Meaning |
|------|---------|
| Node | Basic element of a tree |
| Root | Top-most node |
| Parent | Node having child nodes |
| Child | Node connected below a parent |
| Sibling | Nodes having same parent |
| Leaf Node | Node with no children |
| Edge | Connection between two nodes |
| Height | Longest path from root to leaf |
| Level | Position of a node from root |

### Example

```

        A
      /   \
     B     C
    / \     \
   D   E     F

```

Root → A

Leaf Nodes → D, E, F

Parent of D → B

Children of B → D, E

Sibling of B → C

Edges → 5

---

# 3. Binary Tree

A **Binary Tree** is a tree where each node can have **at most two children**.

- Left Child
- Right Child

### Example

```

      10
     /  \
    5    20
   / \
  2   8

```

### Advantages

- Easy to implement
- Faster searching than linear structures
- Used in many algorithms

### Applications

- Expression Tree
- Decision Tree
- File System
- Huffman Coding

---

# 4. Binary Search Tree (BST)

A **Binary Search Tree (BST)** is a Binary Tree that follows a specific rule.

### BST Rule

```

Left Subtree < Root < Right Subtree

```

### Example

```

        50
      /    \
    30      70
   /  \    /  \
 20   40 60   80

```

### Why BST?

- Faster Searching
- Faster Insertion
- Faster Deletion

### Time Complexity

| Operation | Average | Worst |
|-----------|---------|--------|
| Search | O(log n) | O(n) |
| Insert | O(log n) | O(n) |
| Delete | O(log n) | O(n) |

---

# 5. Binary Tree vs Binary Search Tree

| Binary Tree | Binary Search Tree |
|-------------|--------------------|
| No ordering rule | Left < Root < Right |
| Searching is slower | Searching is faster |
| Used for hierarchy | Used for searching |
| May or may not be sorted | Always follows BST property |

### Interview Tip

Every **BST is a Binary Tree**

Every **Binary Tree is NOT a BST**

---

# 6. Binary Search in BST

### Steps

1. Start from Root.
2. If key == Root → Found
3. If key < Root → Go Left
4. If key > Root → Go Right
5. Repeat until found or NULL.

### Example

Search 40

```

        50
      /    \
    30      70
   /  \
 20   40

```

40 < 50 → Left

40 > 30 → Right

Found ✔

---

# 7. Insertion in BST

### Rules

- Tree Empty → New node becomes Root.
- Smaller value → Left
- Greater value → Right

### Example

Insert 65

```

Before

      50
     /  \
   30    70
         /
       60

After

      50
     /  \
   30    70
         /
       60
         \
          65

```

---

# 8. Minimum Nodes in Binary Tree

A Binary Tree can have

- 0 Nodes (Empty Tree)
- 1 Node (Only Root)
- 2 Nodes

> Minimum number of nodes = **0**

---

# 9. AVL Tree

An **AVL Tree** is a **Self-Balancing Binary Search Tree**.

The difference between the heights of the left and right subtrees should not be more than **1**.

### Balance Factor

```

Balance Factor = Height(Left) - Height(Right)

```

Allowed Values

- -1
- 0
- +1

### Advantages

- Faster Searching
- Balanced Height
- Better Performance than an unbalanced BST

---

# 10. Huffman Tree

A **Huffman Tree** is used for **Data Compression**.

It assigns **shorter binary codes** to frequently occurring characters.

### Applications

- ZIP Files
- Image Compression
- Audio Compression
- File Compression

---

# 11. Tree vs Graph

| Tree | Graph |
|------|-------|
| Hierarchical Structure | Network Structure |
| One Root Node | No Root Required |
| No Cycle | May Contain Cycles |
| Connected | May or May Not be Connected |
| N Nodes → N-1 Edges | No Fixed Rule |

---

# 12. Linear vs Tree

| Linear Structure | Tree |
|-----------------|------|
| Sequential | Hierarchical |
| One Level | Multiple Levels |
| Single Path | Multiple Paths |

---

# 13. Interview Questions

### Why is BST faster than Binary Tree?

Because BST stores data in sorted order, reducing the search space.

---

### Is every BST a Binary Tree?

✔ Yes

---

### Is every Binary Tree a BST?

❌ No

---

### Maximum children in Binary Tree?

✔ Two

---

### Which side contains smaller values in BST?

✔ Left Subtree

---

### Which side contains greater values in BST?

✔ Right Subtree

---

### Why do we use AVL Tree?

To keep the BST balanced and improve search performance.

---

### Where is Huffman Tree used?

- File Compression
- Image Compression
- Audio Compression

---

# Quick Revision

✅ Tree → Non-Linear Data Structure

✅ Root → Top Node

✅ Leaf → No Children

✅ Binary Tree → Maximum 2 Children

✅ BST → Left < Root < Right

✅ AVL → Self-Balancing BST

✅ Huffman Tree → Data Compression

✅ Search in BST → Left if Smaller, Right if Greater

✅ Every BST is a Binary Tree

✅ Every Binary Tree is NOT a BST

---
