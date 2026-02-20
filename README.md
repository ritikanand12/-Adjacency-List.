Graph Implementation Using Adjacency List in C

This project demonstrates how to implement a graph using an adjacency list in C programming language. The graph is created using linked lists to represent connections between vertices.

📌 Description

In this program:

A graph with 5 vertices is created.

Each vertex maintains a linked list of its adjacent vertices.

Edges are added using dynamic memory allocation (malloc).

The adjacency list is displayed in a readable format.

This implementation is efficient in terms of memory compared to an adjacency matrix, especially for sparse graphs.

📂 Code Structure
🔹 Data Structure Used
struct Node {
    int vertex;
    struct Node* next;
};

vertex → stores the adjacent vertex

next → pointer to the next node in the list

🔹 Global Array
struct Node* adj[5];

An array of pointers where each index represents a vertex.

🔹 Functions
addEdge(int u, int v)

Adds an edge from vertex u to vertex v

Inserts the new node at the beginning of the linked list

display()

Displays the adjacency list of the graph

🖥️ Graph Representation

Edges added in the program:

0 → 1

0 → 2

1 → 3

3 → 4

📌 Adjacency List Output
Vertex 0: 2 -> 1 -> NULL
Vertex 1: 3 -> NULL
Vertex 2: NULL
Vertex 3: 4 -> NULL
Vertex 4: NULL

(Note: Order may vary because insertion happens at the beginning.)

▶️ How to Compile and Run
1️⃣ Compile the program
gcc graph.c -o graph
2️⃣ Run the program
./graph
🧠 Time & Space Complexity

Time Complexity (Add Edge): O(1)

Time Complexity (Display): O(V + E)

Space Complexity: O(V + E)

Where:

V = Number of vertices

E = Number of edges

🚀 Concepts Covered

Graph Data Structure

Adjacency List

Linked List

Dynamic Memory Allocation

Basic Graph Representation in C

