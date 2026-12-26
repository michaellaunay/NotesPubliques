---
schema_version: 1
uid: 01M02EX5ASH4A4GJQ56SQGWRVY
titre: Advanced Algorithms in Python
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- algorithmique
- structures-de-donnees
- python
resume: 'Complete advanced algorithms course in Python: sorting, data structures and graphs, shortest paths and spanning trees, dynamic programming, backtracking and greedy algorithms, string algorithms, computational geometry, combinatorial optimization, parallelism and global lock, k-means and decision trees, and final course project.'
niveau: avance
prerequis:
- '[[Python]]'
auteurs:
- Michaël Launay
langue: en
date_creation: 2024-03-19
date_modification: 2026-12-19
date_verification: 2026-08-29
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02EX5ASV3GZ0Z2C98RG7SRJ
empreinte_source: 4a9c4d5a783c2beb743f275ec5ab0e0a
---
# Origin
The term "algorithm" derives from the name of a 9th-century Persian mathematician, Abu Abdullah Muhammad ibn Musa al-Khwarizmi. The word "algorithm" is derived from the Latinization of his name, Algoritmi, in medieval translations of his works in Europe.

Al-Khwarizmi played a crucial role in the development of mathematics, particularly in the field of algebra. His most famous work, "Al-Kitab al-Mukhtasar fi Hisab al-Jabr wal-Muqabala" (The Compendium of Calculation by Completion and Balancing), introduced the foundational concepts of algebra. The word "algebra" itself is derived from the title of this book.

Al-Khwarizmi's work on systematic methods for solving equations laid the foundations of algebra and, by extension, influenced the development of mathematical and computer algorithms. During the Middle Ages, his texts, translated into Latin, were widely studied in Europe, spreading his computational methods and problem-solving techniques.

Thus, the origin of the term "algorithm" is closely tied to this mathematician and his contributions to the science of mathematics, which played a fundamental role in the evolution of the discipline and the development of the principles of algorithms as we know them today.

# Evolution

### The Middle Ages and Renaissance

During the Middle Ages and Renaissance, Al-Khwarizmi's works were translated and studied in Europe, greatly influencing Western mathematics. The use of algorithms then expanded to astronomical calculations, navigation, and finance, with the development of new methods for calculating interest, loan amortization, and currency conversion.

### The Age of Mechanization

In the 17th century, with the invention of the first calculating machines by Blaise Pascal and Gottfried Wilhelm Leibniz, the concept of algorithms began to take mechanical form. These machines were capable of performing basic arithmetic operations, demonstrating the potential of algorithms to automate calculation and reduce human error.

### The Jacquard Loom

In the early 19th century, the programmable Jacquard loom by Joseph Marie Jacquard marked a turning point. Using punched cards to control the weaving of fabric, this invention demonstrated how coded instructions could drive a machine to perform complex tasks. This concept of mechanical programming foreshadowed the basic principles of modern computing.

### Babbage's Analytical Engine and Ada Lovelace's Note G

Charles Babbage designed the Analytical Engine in the 1830s, envisioning the first programmable mechanical calculator capable of executing any algorithmic operation. Although never fully realized in his lifetime, his design strongly influenced future computer development. Ada Lovelace, Babbage's collaborator, wrote Note G, considered the first algorithm intended to be executed by a machine, making her the first computer programmer in history.

### Hollerith's Tabulator

The late 19th century saw the invention by Herman Hollerith of a machine capable of sorting and counting punched cards, designed to speed up the 1890 U.S. census. This innovation demonstrated the efficiency of machines in data processing and laid the groundwork for business computing. It led to the founding of IBM.

### The Advent of Computers

The 20th century witnessed the emergence of computing, with the development of the first computers. Algorithms then took on a central role, enabling the execution of complex tasks at speeds and with precision unimaginable before. The pioneering work of figures such as Alan Turing and John von Neumann established the theoretical foundations of computing, including the design of the first algorithms for information processing, coding and decryption, and the solution of complex mathematical problems.

### The Digital Age

With the advent of the digital age, algorithms have become ubiquitous in all aspects of daily life and society. Advances in algorithmics have enabled the development of artificial intelligence, natural language processing, complex graphs and social networks, as well as advanced cryptographic methods. Algorithms are now essential for analyzing vast amounts of data, optimizing logistics operations, developing complex software, and creating sophisticated recommendation systems.

----------------------------
# Plan

## 1. Introduction to Advanced Algorithms
### 1.1. Brief review of algorithmic fundamentals and Python.
### 1.2. Importance of advanced algorithms in software development.

## 2. Sorting and Searching Algorithms
### 2.1. QuickSort.
### 2.2. MergeSort.
### 2.3. Binary search.

## 3. Advanced Data Structures
### 3.1. Binary Search Trees (BST).
### 3.2. Heaps.
### 3.3. Graphs (representation, depth-first and breadth-first traversal).

## 4. Graph Algorithms
### 4.1. Dijkstra's algorithm for shortest paths.
### 4.2. Kruskal's algorithm for minimum spanning trees.
### 4.3. Floyd-Warshall algorithm.

## 5. Advanced Algorithmic Techniques
### 5.1. Dynamic programming: basic principles and applications.
### 5.2. Backtracking: solving puzzle-type problems (e.g., Sudoku).
### 5.3. Greedy algorithms: principles and application examples.

## 6. String Processing Algorithms
### 6.1. Substring search (e.g., KMP algorithm).
### 6.2. Trie (prefix tree) and its applications.

## 7. Computational Geometry Algorithms
### 7.1. Convex hull (convex envelope).
### 7.2. Segment intersection.

## 8. Combinatorial Optimization
### 8.1. Knapsack problem.
### 8.2. Traveling Salesman Problem (TSP).

## 9. Parallel and Concurrent Algorithms
### 9.1. Introduction to parallel programming in Python.
### 9.2. Examples of parallel algorithms.

## 10. Artificial Intelligence and Machine Learning Algorithms
### 10.1. Overview of clustering algorithms (e.g., K-means).
### 10.2. Classification algorithms (e.g., decision trees).

## 11. Final Course Project
### 11.1. Practical application: solving a complex problem using learned techniques.
### 11.2. Presentation and discussion of solutions.

---------------------------
# 1. Introduction to Advanced Algorithms
## 1.1. Brief review of algorithmic fundamentals and Python.

### 1.1.1. Algorithmics: The Basics
- **Definition and Objectives:** An algorithm is a finite and unambiguous sequence of instructions for solving a problem or performing a task. Algorithms aim to optimize criteria such as execution speed, memory usage, or implementation simplicity.
- **Algorithmic Complexity:** Introduction to the concepts of time and space complexity (Big O notation) for evaluating and comparing algorithm efficiency.
- **Basic Algorithms:** Review of sorting algorithms (such as insertion sort and bubble sort) and search algorithms (linear search and binary search), with emphasis on their implementation and complexity analysis.

### 1.1.2. Python: Essential Refresher
- **Basic Syntax:** Review of built-in data structures (lists, dictionaries, sets, tuples), loops (for, while), conditional statements (if, elif, else), and functions.
- **Important Functions:** Focus on useful built-in functions for algorithmics, such as `range()`, `len()`, `min()`, `max()`, and list comprehensions.
- **Object-Oriented Programming (OOP):** Brief refresher on defining classes and creating objects in Python, as some advanced algorithms can be more easily implemented and understood using OOP concepts.
- **Modules and Libraries:** Introduction to standard modules (`math`, `itertools`, `collections`) and third-party libraries (such as NumPy for advanced mathematical operations) that facilitate the implementation of complex algorithms.

### 1.1.3. Best Practices for Python Development
- **Writing Readable and Maintainable Code:** Importance of adhering to naming conventions, using relevant comments, and following the DRY (Don't Repeat Yourself) and KISS (Keep It Simple, Stupid) principles.
- **Testing and Debugging:** Introduction to assertions, using `pytest` for unit testing, and basic debugging techniques.

## 1.2. The Importance of Advanced Algorithms in Software Development

The study and application of advanced algorithms play a crucial role in software development for several fundamental reasons. Understanding their importance allows developers and researchers to better grasp how these algorithms can be used to solve complex problems efficiently and optimally.

### 1.2.1. Solving Complex Problems

Advanced algorithms provide solutions to problems that are either too difficult or inefficient to solve with naive or basic approaches. By leveraging sophisticated data structures and intelligent computational techniques, they enable the processing of large datasets, complex graphs, large character strings, and other advanced data structures more efficiently.

### 1.2.2. Performance Optimization

One of the main advantages of advanced algorithms is their ability to optimize application performance, whether in terms of execution speed, memory usage, or energy consumption. This is particularly important in developing software intended to run on devices with limited resources or in environments where response time is critical.

### 1.2.3. Improving Software Quality

The application of advanced algorithms contributes to improving software quality by ensuring more robust, reliable, and maintainable solutions. By using proven algorithmic approaches, developers can reduce the likelihood of errors, simplify the testing process, and enhance the maintainability of the code.

### 1.2.4. Foundation for Innovation

Advanced algorithms form the foundation of innovation in many technology fields, including artificial intelligence, machine learning, cryptography, bioinformatics, and more. Understanding and applying these algorithms is essential for developing new applications and technologies that shape our future.

### 1.2.5. Market Competitiveness

In an increasingly competitive business environment, the ability to efficiently solve complex problems can provide a significant advantage. Companies that integrate advanced algorithms into their solutions can offer more performant, secure, and innovative products, thereby standing out in the market.
# 2. Sorting and Searching Algorithms
## 2.1. QuickSort

QuickSort is an extremely efficient and widely used sorting algorithm, developed by Tony Hoare in 1960. It is based on the "divide and conquer" principle and stands out for its speed and simplicity, especially for large datasets. Here is an explanation of its operation and implementation in Python.

### 2.1.1. Working Principle

QuickSort sorts an array by following these steps:

1. **Pivot Selection:** Choose an element from the array to use as the pivot. The choice of pivot can be random, fixed, or optimized using strategies such as the median of three.
2. **Partitioning:** Rearrange the array so that all elements less than the pivot come before it, while all elements greater than the pivot come after. At the end of this step, the pivot is in its final position.
3. **Recursion:** Recursively apply the same operation to the subarrays on either side of the pivot until the entire array is sorted.

### 2.1.2. Properties

- **Time Complexity:** On average, QuickSort has a time complexity of O(n log n), but in the worst case, it can degrade to O(n²). The worst case typically occurs when the smallest or largest element is always chosen as the pivot.
- **Memory Space:** QuickSort is an in-place sort, requiring only a small amount of additional memory for the recursive call stacks. Its space complexity is therefore O(log n) on average.
- **Stability:** QuickSort is not stable; that is, the order of equal elements may not be preserved.

### 2.1.3. Implementation in Python

```python
def quicksort(arr):
    if len(arr) <= 1:
        return arr
    pivot = arr[len(arr) // 2]
    left = [x for x in arr if x < pivot]
    middle = [x for x in arr if x == pivot]
    right = [x for x in arr if x > pivot]
    return quicksort(left) + middle + quicksort(right)
```

### 2.1.4. Usage Example

```python
arr = [3, 6, 8, 10, 1, 2, 1]
print(quicksort(arr))
```

### 2.1.5. Conclusion

QuickSort is particularly effective for processing large datasets due to its average time complexity of O(n log n) and ease of implementation. Although its worst-case scenario can be costly in terms of execution time, intelligent pivot selection strategies can reduce this probability. QuickSort remains one of the most popular and powerful sorting algorithms available.

## 2.2. MergeSort

MergeSort is another powerful example of a sorting algorithm based on the divide and conquer paradigm. Developed by John von Neumann in 1945, this algorithm demonstrates consistent efficiency across various scenarios, effectively handling large datasets with a guaranteed time complexity of O(n log n) in the best, average, and worst cases. Here is how MergeSort works and how it can be implemented in Python.

### 2.2.1. Working Principle

MergeSort operates according to the following steps:

1. **Division:** If the array contains more than one element, divide it into two halves (or nearly equal halves if the number of elements is odd).
2. **Conquest:** Recursively apply MergeSort to both halves.
3. **Merge:** Combine the two sorted halves into a single sorted array.

### 2.2.2. Properties

- **Time complexity:** MergeSort has a time complexity of O(n log n) for all cases, making it extremely efficient and predictable for processing large amounts of data.
- **Space complexity:** Unlike QuickSort, merge sort is not an in-place sort. It requires additional memory proportional to the size of the array being sorted, resulting in a space complexity of O(n).
- **Stability:** Merge sort is stable, meaning the order of equivalent elements is preserved, which is an important advantage when sorting complex data structures where this property is required.

### 2.2.3. Implementation in Python

```python
def merge_sort(arr):
    if len(arr) > 1:
        mid = len(arr) // 2
        left_half = arr[:mid]
        right_half = arr[mid:]

        merge_sort(left_half)
        merge_sort(right_half)

        i = j = k = 0

        while i < len(left_half) and j < len(right_half):
            if left_half[i] < right_half[j]:
                arr[k] = left_half[i]
                i += 1
            else:
                arr[k] = right_half[j]
                j += 1
            k += 1

        while i < len(left_half):
            arr[k] = left_half[i]
            i += 1
            k += 1

        while j < len(right_half):
            arr[k] = right_half[j]
            j += 1
            k += 1
    return arr
```

### 2.2.4. Usage Example

```python
arr = [38, 27, 43, 3, 9, 82, 10]
print(merge_sort(arr))
```

### 2.2.5. Conclusion

Merge sort is ideal for applications requiring performance guarantees in terms of time, regardless of the nature of the input data. Its stability and predictability make it a preferred choice for sorting complex data in critical applications. Although it is more memory-intensive than some other sorting algorithms, the benefits in terms of performance and reliability often outweigh this drawback.

## 2.3. Binary Search

Binary search is an efficient technique for finding a specific element in a sorted array. This method uses a divide-and-conquer approach, making it considerably faster than sequential search methods, especially for large datasets. Here is an explanation of its operation and implementation in Python.

### 2.3.1. Working Principle

Binary search compares the target element with the element in the middle of the array:

1. **If the target element equals the middle element, the search is complete.**
2. **If the target element is smaller than the middle element, the search continues on the left subsequence of the middle element.**
3. **If the target element is larger than the middle element, the search continues on the right subsequence of the middle element.**

The search continues recursively or iteratively on progressively smaller subsequences until the target element is found or the subsequence is reduced to zero.

### 2.3.2. Properties

- **Time complexity:** Binary search has a time complexity of O(log n), which is significantly more efficient than linear search for large datasets.
- **Prerequisites:** The array must be sorted to apply binary search. If the array is not sorted, the cost of sorting it must be considered.
- **Space complexity:** Binary search itself requires only constant space, O(1), if implemented iteratively; the recursive version requires O(log n) due to the recursive call stack.

### 2.3.3. Implementation in Python

Here is an iterative implementation of binary search:

```python
def binary_search(arr, x):
    low = 0
    high = len(arr) - 1
    mid = 0

    while low <= high:
        mid = (high + low) // 2

        # Si x est plus grand, ignorer la moitié gauche
        if arr[mid] < x:
            low = mid + 1

        # Si x est plus petit, ignorer la moitié droite
        elif arr[mid] > x:
            high = mid - 1

        # x est exactement au milieu
        else:
            return mid

    # Si nous sommes ici, l'élément n'était pas présent
    return -1
```

### 2.3.4. Usage Example

```python
arr = [2, 3, 4, 10, 40]
x = 10

# La fonction renvoie l'index de x dans 'arr' si présent, sinon -1
result = binary_search(arr, x)
if result != -1:
    print(f"L'élément est présent à l'index {result}")
else:
    print("L'élément n'est pas présent dans le tableau")
```

### 2.3.5. Conclusion

Binary search is an essential tool in every developer's or data scientist's toolkit, offering a fast and efficient method for searching sorted arrays. Its simplicity and efficiency make binary search a preferred first step before considering more complex search algorithms.

# 3. Advanced Data Structures
## 3.1. Binary Search Trees (BST)

Binary Search Trees (BSTs for Binary Search Tree) are a fundamental data structure that allows storing data in an organized manner to facilitate search, insertion, and deletion operations. BSTs leverage the properties of binary trees and binary search algorithms to provide efficient performance on average.

### 3.1.1 Definition and Properties

A BST is a binary tree where each node has at most two children (called left child and right child) with the following properties:
- The key stored in each node is greater than all keys stored in the nodes of its left subtree and less than those of its right subtree.
- Each left and right subtree must also be a BST.

These properties ensure that the tree is always sorted, enabling fast searches as well as efficient insertions and deletions.

### 3.1.2. Main Operations

#### 3.1.2.1. Search
To search for a value in a BST, start by comparing the value with the key of the root node. If the value is less than the key, move to the left subtree; if greater, move to the right subtree. This process repeats until the value is found or the explored subtree is empty.

#### 3.1.2.2. Insertion
Insertion begins by searching for the appropriate position for the new element, following the same process as for a search. Once the position is found (a leaf node), the new element is added as a child of that node, maintaining the BST properties.

#### 3.1.2.3. Deletion
Deletion is more complex and can occur in three cases:
1. **Deletion of a leaf node (no children):** The node is simply removed.
2. **Deletion of a node with one child:** The node is removed and its child takes its place.
3. **Deletion of a node with two children:** Typically, the immediate predecessor (the largest node in the left subtree) or the immediate successor (the smallest node in the right subtree) is found, and the key of the node to be deleted is replaced with that of the predecessor/successor. Then, the predecessor/successor is deleted.

### 3.1.2.4. Complexity

- **Search, insertion, deletion:** On average, these operations have a time complexity of O(log n) in a balanced BST. However, in the worst case (e.g., a degenerate tree where the tree takes the form of a linked list), the complexity can degrade to O(n).

### 3.1.2.5. Python Implementation Example

Here is a simple example of a node structure for a BST:

```python
class Node:
    def __init__(self, key):
        self.left = None
        self.right = None
        self.val = key

def insert(root, key):
    if root is None:
        return Node(key)
    else:
        if root.val < key:
            root.right = insert(root.right, key)
        else:
            root.left = insert(root.left, key)
    return root
```

### 3.1.2.6. Conclusion

BSTs are an extremely useful data structure for storing data in an organized manner for fast access. They are widely used in the implementation of databases and file systems due to their efficiency in performing basic data operations. However, it is crucial to maintain balanced trees to avoid degraded performance in extreme cases.
## 3.2. Heaps

A heap is a tree-based data structure that satisfies the heap property: in a max heap, for any node other than the root, the node's value is less than or equal to its parent's value; in a min heap, for any node other than the root, the node's value is greater than or equal to its parent's value. This property ensures that the largest element (in a max heap) or the smallest element (in a min heap) is always at the root of the tree. Heaps are primarily used to implement priority queues and for heap sort.

### 3.2.1. Properties

- **Complete structure:** A heap is always a complete binary tree; all levels of the tree, except possibly the last, are fully filled, and all nodes are as far left as possible.
- **Quick access to minimum/maximum:** The root of the heap always contains the minimum element (in a min heap) or maximum element (in a max heap), allowing O(1) access.
- **Efficient insertion and deletion:** Insertion and deletion (typically of the minimum/maximum element) can be performed in O(log n) time through tree restructuring to maintain the heap property.

### 3.2.2. Main Operations

#### 3.2.2.1. Insertion
1. Add the new element to the end of the last level to maintain the complete tree structure.
2. Compare the value of this element with its parent; if they do not satisfy the heap property, swap them.
3. Repeat the process until the heap property is restored.

#### 3.2.2.2. Removal of the Root (min/max element)
1. Remove the root and replace it with the last element in the tree.
2. Compare the new root with its children and swap it with one of them to maintain the heap property (the child chosen is the one that will maintain the heap property after the swap).
3. Repeat the process until the heap property is restored.

### 3.2.3. Applications

- **Priority queues:** Heaps allow for efficient implementation of priority queues, where the highest or lowest priority element must be accessed, inserted, or removed quickly.
- **Heap sort:** An efficient sorting algorithm that uses a heap to sort an array.
- **Graphs:** Used in graph algorithms, such as Dijkstra's algorithm for finding the shortest path, where min-heaps are used to quickly select the unprocessed node with the minimum distance.

### 3.2.4. Python Implementation Example

Python provides a `heapq` module that implements a min-heap using a list. Here's how to use `heapq` to create a min-heap and perform basic operations:

```python
import heapq

# Créer un tas min vide
heap = []

# Insérer des éléments
heapq.heappush(heap, 10)
heapq.heappush(heap, 1)
heapq.heappush(heap, 5)

# Obtenir et supprimer l'élément minimum
min_element = heapq.heappop(heap)
print(f"L'élément minimum est : {min_element}")

# Obtenir l'élément minimum sans le supprimer
min_element = heap[0]
print(f"L'élément minimum sans le supprimer est : {min_element}")
```

### 3.2.5. Conclusion

Heaps are an extremely useful data structure for managing sets of data organized by priority, offering efficient operations for inserting and removing elements. Their ability to provide quick access to the minimum or maximum element makes them indispensable for many algorithmic and system applications.

## 3.3. Graphs (Representation, Depth-First and Breadth-First Traversal)

Graphs are data structures that model a set of objects (vertices or nodes) along with the relationships (edges) between these objects. They are used in many fields such as social networks, navigation systems, and network analysis, providing a powerful way to represent and solve complex problems.

### 3.3.1. Graph Representation

There are primarily two ways to represent a graph in computer science:

#### 3.3.2. Adjacency Matrix
A square matrix used to represent a finite graph. The elements of the matrix indicate whether pairs of vertices are adjacent or not in the graph.

#### 3.3.3. Adjacency List
A list where each element represents a vertex of the graph, and each vertex stores a list of adjacent vertices. This representation is more memory-efficient for sparse graphs.

### 3.3.4. Graph Traversal

Graph traversal is a fundamental method for exploring all vertices and edges of a graph. The two basic approaches are depth-first search (DFS) and breadth-first search (BFS).

#### 3.3.4.1. Depth-First Search (DFS)

DFS explores a graph by going as far as possible along each branch before backtracking. This can be implemented recursively or using a stack. DFS is particularly useful for finding connected components, checking connectivity, and detecting cycles.

**Python Implementation (Recursive):**

```python
def dfs(graph, node, visited=None):
    if visited is None:
        visited = set()
    visited.add(node)
    print(node, end=' ')
    for neighbour in graph[node]:
        if neighbour not in visited:
            dfs(graph, neighbour, visited)
```

#### 3.3.4.2. Breadth-First Search (BFS)

BFS explores the graph layer by layer, visiting all neighbors of a vertex before moving to the neighbors of neighbors. BFS uses a queue to manage the order of visitation and is useful for finding the shortest path in an unweighted graph.

**Python Implementation:**

```python
from collections import deque

def bfs(graph, start):
    visited = set()
    queue = deque([start])
    while queue:
        vertex = queue.popleft()
        if vertex not in visited:
            visited.add(vertex)
            print(vertex, end=' ')
            queue.extend(set(graph[vertex]) - visited)
```

### 3.3.4.3. Example

Consider the graph represented by the following adjacency list:

```python
graph = {
    'A' : ['B','C'],
    'B' : ['D', 'E'],
    'C' : ['F'],
    'D' : [],
    'E' : ['F'],
    'F' : []
}
```

The DFS traversal of this graph, starting from 'A', might look like A B D E F C, while the BFS traversal could be A B C D E F.

### 3.3.4.4. Conclusion

The representation and traversal of graphs are essential tools in computer science, enabling efficient modeling and exploration of complex data. A deep understanding of these concepts is crucial for solving advanced algorithmic problems and for practical applications in fields such as network analysis, path planning, and beyond.

---

# 4. Graph Algorithms

The traversals from the previous section answer "can we go from A to B?" The following algorithms answer "by which path, and at what cost?"

All of them rely on the same representation: an adjacency dictionary associating each vertex with its list of neighbors and the edge weight.

```python
graphe = {
    "A": {"B": 4, "C": 2},
    "B": {"C": 5, "D": 10},
    "C": {"E": 3},
    "D": {"F": 11},
    "E": {"D": 4},
    "F": {},
}
```

## 4.1. Dijkstra's Algorithm for Shortest Paths

### 4.1.1. Working Principle

Dijkstra maintains a provisional distance for each vertex, initially infinite except for the source. At each step, it **extracts the unvisited vertex with the smallest known distance**, declares it final, and updates its neighbors — this is edge *relaxation*.

```mermaid
flowchart LR
    A["distances initialisées<br/>source = 0, autres = ∞"] --> B["extraire le sommet<br/>de distance minimale"]
    B --> C["relaxer chacun<br/>de ses voisins"]
    C --> D{"file vide ?"}
    D -->|non| B
    D -->|oui| E["distances définitives"]
```

The algorithm is **greedy**: it never revisits a decision. This boldness relies on a precise assumption, stated below.

### 4.1.2. Properties

- **Complexity:** O((V + E) log V) with a binary heap, where V is the number of vertices and E the number of edges.
- **Correctness:** guaranteed only if **all weights are non-negative**.
- **Output:** distances from a source to all vertices, and the shortest path tree.

> **A negative-weight edge breaks Dijkstra.** A vertex declared final could later be improved by a detour with negative cost, which the algorithm never re-examines. In such cases, Bellman-Ford must be used, at O(V·E).

This is the point students remember least but that matters most: knowing the validity condition of an algorithm is as important as understanding its operation.

### 4.1.3. Implementation in Python

```python
import heapq


def dijkstra(graphe: dict, source: str) -> tuple[dict, dict]:
    """Distances minimales depuis `source`, et prédécesseurs pour reconstruire.

    `heapq` fournit un tas-min : la file de priorité de la partie 3.2 sans
    avoir à la réécrire.
    """
    distances = {sommet: float("inf") for sommet in graphe}
    distances[source] = 0
    predecesseurs: dict[str, str | None] = {source: None}
    file = [(0, source)]
    visites = set()

    while file:
        distance, sommet = heapq.heappop(file)
        if sommet in visites:          # entrée périmée, laissée dans le tas
            continue
        visites.add(sommet)

        for voisin, poids in graphe[sommet].items():
            candidate = distance + poids
            if candidate < distances[voisin]:
                distances[voisin] = candidate
                predecesseurs[voisin] = sommet
                heapq.heappush(file, (candidate, voisin))

    return distances, predecesseurs


def chemin(predecesseurs: dict, cible: str) -> list[str]:
    route = []
    while cible is not None:
        route.append(cible)
        cible = predecesseurs.get(cible)
    return route[::-1]
```

Why check `if sommet in visites: continue`? The `heapq` module cannot decrease the key of an entry already in the heap. Instead, we push a new entry onto the heap and skip stale entries as we pop them. This *lazy* approach is simpler and almost as fast in practice.

### 4.1.4. Usage Example

```python
distances, predecesseurs = dijkstra(graphe, "A")
print(distances)              # {'A': 0, 'B': 4, 'C': 2, 'D': 9, 'E': 5, 'F': 20}
print(chemin(predecesseurs, "F"))   # ['A', 'C', 'E', 'D', 'F']
```

The path to `D` goes through `C` and `E` at a cost of 9, whereas the direct edge `B → D` would cost 14. This is exactly what a breadth-first search, which is blind to weights, would miss.

### 4.1.5. Conclusion

Dijkstra is the premier routing algorithm: route calculation, OSPF and IS-IS protocols, trajectory planning. Its limitation — negative weights — is not theoretical: modeling a "gain" as a negative cost is enough to invalidate the result without any error message.

---

## 4.2. Kruskal's Algorithm for Minimum Spanning Trees

### 4.2.1. Working Principle

A **minimum spanning tree** connects all vertices of an undirected graph at the lowest total cost, without cycles. Kruskal proceeds by sorting:

```text
1. trier toutes les arêtes par poids croissant
2. pour chaque arête, dans l'ordre :
       si elle relie deux composantes distinctes, la retenir
       sinon, l'écarter — elle créerait un cycle
3. s'arrêter à V − 1 arêtes retenues
```

The entire difficulty lies in "two distinct components," which must be determined quickly.

### 4.2.2. The Union-Find Structure

It maintains a partition of the set of vertices through two operations: finding the representative of an element, and merging two classes.

```python
class UnionFind:
    """Partition avec compression de chemin et union par rang.

    Ces deux optimisations amènent le coût amorti d'une opération à
    O(α(n)), où α est l'inverse de la fonction d'Ackermann — inférieure
    à 5 pour tout n physiquement représentable. Autrement dit :
    constant en pratique.
    """

    def __init__(self, elements):
        self.parent = {e: e for e in elements}
        self.rang = {e: 0 for e in elements}

    def trouver(self, x):
        if self.parent[x] != x:
            self.parent[x] = self.trouver(self.parent[x])   # compression
        return self.parent[x]

    def unir(self, a, b) -> bool:
        ra, rb = self.trouver(a), self.trouver(b)
        if ra == rb:
            return False                    # déjà dans la même classe
        if self.rang[ra] < self.rang[rb]:
            ra, rb = rb, ra
        self.parent[rb] = ra
        if self.rang[ra] == self.rang[rb]:
            self.rang[ra] += 1
        return True
```

### 4.2.3. Implementation in Python

```python
def kruskal(sommets: list, aretes: list[tuple]) -> list[tuple]:
    """`aretes` est une liste de (poids, u, v)."""
    partition = UnionFind(sommets)
    arbre = []
    for poids, u, v in sorted(aretes):
        if partition.unir(u, v):
            arbre.append((poids, u, v))
            if len(arbre) == len(sommets) - 1:
                break
    return arbre
```

### 4.2.4. Usage Example

```python
sommets = ["A", "B", "C", "D", "E"]
aretes = [(1, "A", "B"), (3, "A", "C"), (4, "B", "C"),
          (2, "C", "D"), (5, "B", "E"), (7, "D", "E")]

arbre = kruskal(sommets, aretes)
print(arbre)                              # [(1,'A','B'), (2,'C','D'), (3,'A','C'), (5,'B','E')]
print(sum(p for p, _, _ in arbre))        # 11
```

### 4.2.5. Properties and Conclusion

- **Complexity:** O(E log E), dominated by the edge sorting.
- **Alternative:** Prim's algorithm, at O(E log V) with a heap, preferable on a **dense** graph; Kruskal's algorithm outperforms on a **sparse** graph.

Applications: distribution networks — electricity, fiber, water —, hierarchical clustering in unsupervised learning, and image segmentation.

---

## 4.3. Floyd-Warshall Algorithm

### 4.3.1. Working Principle

Where Dijkstra starts from **a single** source, Floyd-Warshall computes the shortest paths between **all pairs** of vertices. Its idea is remarkably simple:

> For each intermediate vertex `k`, check if going through `k` improves the path from `i` to `j`.

```python
for k in sommets:
    for i in sommets:
        for j in sommets:
            if d[i][k] + d[k][j] < d[i][j]:
                d[i][j] = d[i][k] + d[k][j]
```

The loop order is not interchangeable: `k` must be the **outer** loop, as the invariant is "`d[i][j]` is optimal using only previously processed intermediates." This is an example of dynamic programming, covered in part 5.

### 4.3.2. Python Implementation

```python
def floyd_warshall(graphe: dict) -> dict:
    sommets = list(graphe)
    d = {i: {j: (0 if i == j else float("inf")) for j in sommets} for i in sommets}

    for i in graphe:
        for j, poids in graphe[i].items():
            d[i][j] = min(d[i][j], poids)

    for k in sommets:
        for i in sommets:
            if d[i][k] == float("inf"):
                continue                     # aucun chemin i → k, on saute
            for j in sommets:
                if d[i][k] + d[k][j] < d[i][j]:
                    d[i][j] = d[i][k] + d[k][j]

    for i in sommets:
        if d[i][i] < 0:
            raise ValueError("cycle de poids négatif détecté")

    return d
```

### 4.3.3. Properties

- **Complexity:** O(V³) in time, O(V²) in memory.
- **Negative weights:** allowed, unlike Dijkstra. The final check `d[i][i] < 0` **detects** negative cycles, for which no shortest path exists.
- **Choice:** on a sparse graph, running Dijkstra from each vertex costs O(V·E log V), often less than V³. Floyd-Warshall is preferable on dense graphs and small graphs, where its simplicity is advantageous.

### 4.3.4. Conclusion

Recall the decision grid, which is better than memorizing three algorithms separately:

| Question | Weights | Algorithm |
| --- | --- | --- |
| One source, all vertices | positive | Dijkstra |
| One source, all vertices | arbitrary | Bellman-Ford |
| All pairs | arbitrary | Floyd-Warshall |
| Connect everything at minimal cost | undirected | Kruskal or Prim |
| Shortest path in terms of number of edges | unweighted | Breadth-first search |

The last line is often forgotten: on an unweighted graph, a simple BFS gives the shortest path, without heaps or sorting.

---

# 5. Advanced Algorithmic Techniques

The three techniques in this section are not algorithms but **design methods**. They differ in how they handle choices.

```mermaid
flowchart TB
    A["un choix à faire"] --> B["Glouton<br/>choisir le meilleur localement<br/>ne jamais revenir"]
    A --> C["Programmation dynamique<br/>explorer tous les choix<br/>mémoriser les résultats"]
    A --> D["Retour sur trace<br/>essayer, et défaire<br/>si l'on aboutit à une impasse"]
    B --> E["rapide, correct<br/>seulement si la structure s'y prête"]
    C --> F["optimal, coût mémoire"]
    D --> G["exhaustif, élagage indispensable"]
```

## 5.1. Dynamic Programming

### 5.1.1. Two Conditions

Dynamic programming applies when a problem satisfies two properties:

- **optimal substructure**: the optimal solution is composed of optimal solutions to subproblems;
- **overlapping subproblems**: the same subproblems recur multiple times.

Without the second, it is simply "divide and conquer" — merge sort from part 2 is an example, and memoization would not help.

### 5.1.2. Memoization: The Bottom-Up Approach

The Fibonacci sequence provides the canonical illustration.

```python
def fibonacci_naif(n: int) -> int:
    if n < 2:
        return n
    return fibonacci_naif(n - 1) + fibonacci_naif(n - 2)
```

This version recalculates `fibonacci(30)` thousands of times: its complexity is exponential, O(φⁿ). A single line fixes it:

```python
from functools import cache


@cache
def fibonacci(n: int) -> int:
    if n < 2:
        return n
    return fibonacci(n - 1) + fibonacci(n - 2)
```

`functools.cache`, available since Python 3.9, memoizes previously computed results. Complexity shifts from exponential to **linear**, without altering a line of logic.

```python
import timeit

timeit.timeit(lambda: fibonacci_naif(30), number=1)   # ≈ 0,3 s
timeit.timeit(lambda: fibonacci(30), number=1)        # ≈ 10⁻⁵ s
```

Two precautions: the cache is unbounded — `functools.lru_cache(maxsize=1000)` limits it — and arguments must be **hashable**, disallowing lists. Instead, pass a tuple or indices.

### 5.1.3. Tabulation: The Top-Down Approach

```python
def fibonacci_table(n: int) -> int:
    if n < 2:
        return n
    precedent, courant = 0, 1
    for _ in range(n - 1):
        precedent, courant = courant, precedent + courant
    return courant
```

The top-down version fills a table from the smallest subproblem to the largest. It avoids recursion stack — thus bypassing Python's default recursion limit of 1,000 — and here allows keeping only two values instead of n.

| | Memoization | Tabulation |
| --- | --- | --- |
| Writing | close to definition | requires finding the fill order |
| Calculations | only reached subproblems | all |
| Stack | recursive depth | none |
| Memory | complete dictionary | often reducible to a few rows of the table |

### 5.1.4. A less academic example: edit distance

How many insertions, deletions, or substitutions are needed to transform one word into another? This is the Levenshtein distance, at the heart of spell checkers and sequence alignment.

```python
def distance_edition(a: str, b: str) -> int:
    ligne_precedente = list(range(len(b) + 1))

    for i, ca in enumerate(a, 1):
        ligne = [i]
        for j, cb in enumerate(b, 1):
            cout = 0 if ca == cb else 1
            ligne.append(min(
                ligne_precedente[j] + 1,        # suppression
                ligne[j - 1] + 1,               # insertion
                ligne_precedente[j - 1] + cout, # substitution
            ))
        ligne_precedente = ligne

    return ligne_precedente[-1]
```

```python
distance_edition("chaton", "chien")     # 3
```

Three operations: `a → i`, `t → e`, then deletion of `o`. The count can be verified manually, and this is a good practice: a wrong edit distance may go unnoticed, unlike an incorrect sort.

Time complexity O(m·n); memory complexity O(n) instead of O(m·n) since only the previous line is kept—a classic tabulation optimization.

## 5.2. Backtracking

### 5.2.1. Principle

Backtracking builds a solution step by step and **undoes** the last choice as soon as a constraint is violated. It is a depth-first traversal of the possibility tree, with pruning.

```text
choisir      → poser une valeur candidate
explorer     → descendre dans la suite du problème
défaire      → retirer la valeur si l'exploration a échoué
```

### 5.2.2. The eight queens problem

```python
def dames(n: int = 8) -> list[list[int]]:
    """Retourne toutes les dispositions de n dames sans prise mutuelle.

    `position[colonne] = ligne`. Le codage par un seul entier par colonne
    élimine d'emblée les conflits de colonne : la moitié des contraintes
    disparaît du simple fait de la représentation choisie.
    """
    solutions = []
    position: list[int] = []

    def compatible(ligne: int) -> bool:
        colonne = len(position)
        return all(
            l != ligne and abs(l - ligne) != colonne - c
            for c, l in enumerate(position)
        )

    def explorer():
        if len(position) == n:
            solutions.append(position.copy())
            return
        for ligne in range(n):
            if compatible(ligne):
                position.append(ligne)      # choisir
                explorer()                  # explorer
                position.pop()              # défaire
        return

    explorer()
    return solutions
```

```python
print(len(dames(8)))       # 92 solutions
```

> **The choice of representation does half the work.** A 8×8 grid of booleans would have required checking rows, columns, and diagonals; a list of integers makes column conflicts impossible by construction. This is a lesson that goes beyond backtracking.

### 5.2.3. When pruning becomes essential

Without constraints, backtracking is an exhaustive search: 8⁸ ≈ 16 million positions for the eight queens. Pruning using `compatible` reduces the exploration to a few thousand nodes.

The efficiency of backtracking therefore depends not on the algorithm but on the **quality of the constraints** and their detection **as early as possible**—as soon as a choice is made, never at the end.

## 5.3. Greedy algorithms

### 5.3.1. Principle and validity condition

A greedy algorithm makes at each step the choice that seems best locally, without ever going back. It is fast; it is correct only if the problem has the **greedy choice property**: a local optimum leads to a global optimum.

Dijkstra and Kruskal, seen earlier, are greedy—and correct, a property that can be proven.

### 5.3.2. Coin change: when it works, and when it fails

```python
def rendre(montant: int, pieces: list[int]) -> list[int]:
    rendu = []
    for piece in sorted(pieces, reverse=True):
        while montant >= piece:
            rendu.append(piece)
            montant -= piece
    return rendu
```

```python
rendre(63, [1, 2, 5, 10, 20, 50])     # [50, 10, 2, 1] — optimal
rendre(6,  [1, 3, 4])                 # [4, 1, 1] — trois pièces
                                      # l'optimum est [3, 3], deux pièces
```

The euro system is *canonical*: the greedy approach is always optimal. An arbitrary system is not, and dynamic programming must then be used.

> **This is the key example from all of section 5.** The same algorithm, on the same problem, is optimal or incorrect depending on the data. A greedy algorithm must always be accompanied by a proof—or at least a statement—of its validity condition.

### 5.3.3. A greedy algorithm that can be proven: activity selection

Select the maximum number of compatible activities from overlapping time slots.

```python
def selectionner(activites: list[tuple[int, int]]) -> list[tuple[int, int]]:
    """`activites` : liste de (debut, fin). Trier par fin croissante."""
    retenues = []
    fin_courante = float("-inf")
    for debut, fin in sorted(activites, key=lambda a: a[1]):
        if debut >= fin_courante:
            retenues.append((debut, fin))
            fin_courante = fin
    return retenues
```

The sorting criterion is the entire algorithm: sorting by **earliest end time** is optimal, sorting by duration or start time is not. Choosing the activity that ends earliest leaves the maximum available time for the rest—and this argument constitutes the proof.

---

# 6. String processing algorithms

## 6.1. Substring search

### 6.1.1. The cost of the naive approach

```python
def recherche_naive(texte: str, motif: str) -> int:
    n, m = len(texte), len(motif)
    for i in range(n - m + 1):
        if texte[i:i + m] == motif:
            return i
    return -1
```

Worst-case time complexity O(n·m). The degenerate case is easily achieved: searching for `"aaaab"` in a string of a thousand `"a"`s compares four characters before failing, a thousand times in a row.

The observation that underlies the Knuth-Morris-Pratt algorithm is captured in one sentence:

> When a comparison fails after recognizing `k` characters, those `k` characters are already known—there is no need to backtrack in the text.

### 6.1.2. The prefix table

KMP precomputes, for each position in the pattern, the length of the longest prefix that is also a suffix. This table indicates how much to shift without losing any matches.

```python
def table_prefixes(motif: str) -> list[int]:
    table = [0] * len(motif)
    longueur = 0
    for i in range(1, len(motif)):
        while longueur and motif[i] != motif[longueur]:
            longueur = table[longueur - 1]
        if motif[i] == motif[longueur]:
            longueur += 1
            table[i] = longueur
    return table
```

```python
table_prefixes("ABABCABAB")     # [0, 0, 1, 2, 0, 1, 2, 3, 4]
```

### 6.1.3. The complete algorithm

```python
def kmp(texte: str, motif: str) -> list[int]:
    """Toutes les positions d'apparition de `motif` dans `texte`."""
    if not motif:
        return []
    table = table_prefixes(motif)
    positions = []
    j = 0                                   # caractères du motif reconnus

    for i, caractere in enumerate(texte):
        while j and caractere != motif[j]:
            j = table[j - 1]                # décalage sans reculer dans le texte
        if caractere == motif[j]:
            j += 1
        if j == len(motif):
            positions.append(i - j + 1)
            j = table[j - 1]                # poursuivre pour les chevauchements

    return positions
```

```python
kmp("ABABDABACDABABCABAB", "ABABCABAB")     # [10]
kmp("aaaaa", "aa")                          # [0, 1, 2, 3] — chevauchements inclus
```

### 6.1.4. Properties

- **Complexity:** O(n + m), compared to O(n·m) for the naive approach.
- **The index `i` never moves backward:** This is what makes the algorithm usable on a stream that cannot be reread.
- **Alternatives:** Boyer-Moore, often faster in practice on natural text because it skips forward; Rabin-Karp, which compares fingerprints and generalizes well to searching for multiple patterns simultaneously.

### 6.1.5. In practice, in Python

```python
"chaîne".find("aîn")          # C optimisé, à préférer pour un motif unique
import re
re.finditer(r"motif", texte)  # pour un motif complexe
```

The `str.find` method in CPython uses a hybrid algorithm, faster than any pure Python implementation. **KMP is studied to understand, not to replace `find`.** It becomes useful again when working with something other than strings — a sequence of events, a byte stream — or when bounding the worst case is required.

## 6.2. The prefix tree

### 6.2.1. Principle

A *trie* stores a set of words in a tree where each path from the root to a node represents a prefix. Two words sharing a prefix share the beginning of their path.

```mermaid
flowchart TB
    R(( )) --> C["c"]
    C --> A["a"]
    A --> R2["r"]
    R2 --> T["t"]
    T --> E["e ✓"]
    R2 --> O["o ✓"]
    A --> S["s ✓"]
    C --> H["h"]
    H --> A2["a"]
    A2 --> T2["t ✓"]
```

The stored words here are *carte*, *caro*, *cas*, and *chat* — terminal nodes are marked.

### 6.2.2. Implementation in Python

```python
class Trie:
    def __init__(self):
        self.enfants: dict[str, "Trie"] = {}
        self.terminal = False

    def inserer(self, mot: str) -> None:
        noeud = self
        for lettre in mot:
            noeud = noeud.enfants.setdefault(lettre, Trie())
        noeud.terminal = True

    def _descendre(self, prefixe: str) -> "Trie | None":
        noeud = self
        for lettre in prefixe:
            noeud = noeud.enfants.get(lettre)
            if noeud is None:
                return None
        return noeud

    def contient(self, mot: str) -> bool:
        noeud = self._descendre(mot)
        return noeud is not None and noeud.terminal

    def par_prefixe(self, prefixe: str) -> list[str]:
        """Tous les mots commençant par `prefixe` — l'opération qui justifie
        la structure : aucun autre conteneur ne la rend efficace."""
        depart = self._descendre(prefixe)
        if depart is None:
            return []

        trouves = []

        def parcourir(noeud: "Trie", courant: str) -> None:
            if noeud.terminal:
                trouves.append(courant)
            for lettre, enfant in sorted(noeud.enfants.items()):
                parcourir(enfant, courant + lettre)

        parcourir(depart, prefixe)
        return trouves
```

### 6.2.3. Usage example

```python
dictionnaire = Trie()
for mot in ["carte", "caro", "cas", "chat", "chien"]:
    dictionnaire.inserer(mot)

dictionnaire.contient("cas")        # True
dictionnaire.contient("ca")         # False — préfixe, pas un mot
dictionnaire.par_prefixe("ca")      # ['caro', 'carte', 'cas']
dictionnaire.par_prefixe("ch")      # ['chat', 'chien']
```

### 6.2.4. Properties and comparison

| Operation | Trie | `set` | Sorted list |
| --- | --- | --- | --- |
| Exact search | O(m) | O(m) on average | O(m log n) |
| Prefix search | **O(m + k)** | O(n) | O(m log n + k) |
| Memory | high | medium | low |

`m` is the word length, `n` the number of words, `k` the number of results.

For exact search, a `set` performs just as well with much less memory. **The only reason to use a trie is prefix search:** autocompletion, spell checking, IP routing tables, URL filtering.

### 6.2.5. Conclusion

The trie illustrates a principle that goes beyond its specific case: a data structure is not chosen for what it stores, but for **the operation that will be performed most frequently**. Storing a dictionary in a trie for only exact searches is wasteful; storing the same words to provide completions is the right choice.

---

# 7. Computational geometry algorithms

Computational geometry has a particularity: its statements are visually obvious, but implementations are full of pitfalls. Is a point *on* a segment or just beside it? The answer depends on floating-point representation, not on geometry.

Hence the guiding principle of this section:

> **Reduce every geometric question to a sign test on integers whenever possible.**

## 7.1. The cross product, the basic building block

Three points *A*, *B*, *C* form a left turn, a right turn, or are collinear. The cross product of vectors *AB* and *AC* answers all three cases with a single sign:

```python
def orientation(a: tuple, b: tuple, c: tuple) -> int:
    """> 0 : virage à gauche (sens trigonométrique)
       < 0 : virage à droite
       = 0 : les trois points sont alignés"""
    return (b[0] - a[0]) * (c[1] - a[1]) - (b[1] - a[1]) * (c[0] - a[0])
```

With integer coordinates, this calculation is **exact**: no division, no rounding. This is what allows building robust algorithms on top of it.

```mermaid
flowchart LR
    A["orientation(A,B,C)"] --> B{"signe ?"}
    B -->|"> 0"| C["C est à gauche de AB"]
    B -->|"< 0"| D["C est à droite de AB"]
    B -->|"= 0"| E["A, B, C alignés"]
```

## 7.2. Convex hull

### 7.2.1. Principle

The convex hull of a point cloud is the smallest convex polygon containing all points — the rubber band stretched around the pins. It is used to define a region, detect collisions, or reduce a point cloud to its outer shape.

The **monotone chain** algorithm by Andrew proceeds in two passes:

```text
1. trier les points par abscisse, puis ordonnée
2. construire l'enveloppe inférieure de gauche à droite
3. construire l'enveloppe supérieure de droite à gauche
4. concaténer, en retirant les extrémités dupliquées
```

At each addition, we remove from the top of the stack any point that does not "turn" in the correct direction.

### 7.2.2. Implementation in Python

```python
def enveloppe_convexe(points: list[tuple]) -> list[tuple]:
    """Chaîne monotone d'Andrew. Retourne les sommets en sens trigonométrique.

    Complexité O(n log n), dominée par le tri.
    """
    points = sorted(set(points))
    if len(points) <= 2:
        return points

    def demi_enveloppe(sequence):
        pile = []
        for point in sequence:
            while len(pile) >= 2 and orientation(pile[-2], pile[-1], point) <= 0:
                pile.pop()
            pile.append(point)
        return pile

    inferieure = demi_enveloppe(points)
    superieure = demi_enveloppe(reversed(points))
    return inferieure[:-1] + superieure[:-1]
```

The `<= 0` deserves a word: with `< 0`, points aligned on an edge would be kept. Depending on convention, one or the other is desired — keeping them to draw the contour, or moving them apart to count vertices.

### 7.2.3. Example of use

```python
nuage = [(0, 0), (1, 1), (2, 2), (2, 0), (0, 2), (1, 0), (3, 1)]
print(enveloppe_convexe(nuage))
# [(0, 0), (2, 0), (3, 1), (2, 2), (0, 2)]
```

Interior points — `(1, 1)` — and those aligned on an edge — `(1, 0)` — are moved apart.

### 7.2.4. Properties

- **Complexity:** O(n log n); sorting dominates, the double pass is linear.
- **Robustness:** exact on integers, to be monitored on floats.
- **Alternatives:** Graham's scan, same complexity, sorts by polar angle — introducing an `atan2` and thus floats. The monotone chain is preferable for this reason alone.

## 7.3. Segment Intersection

### 7.3.1. The orientation test

Two segments *[P1P2]* and *[P3P4]* intersect if *P3* and *P4* are on opposite sides of the line *(P1P2)*, **and** vice versa.

```python
def sur_segment(p, q, r) -> bool:
    """q est-il dans le rectangle englobant de [pr] ? (utilisé quand alignés)"""
    return (min(p[0], r[0]) <= q[0] <= max(p[0], r[0])
            and min(p[1], r[1]) <= q[1] <= max(p[1], r[1]))


def segments_se_croisent(p1, p2, p3, p4) -> bool:
    d1 = orientation(p3, p4, p1)
    d2 = orientation(p3, p4, p2)
    d3 = orientation(p1, p2, p3)
    d4 = orientation(p1, p2, p4)

    if ((d1 > 0) != (d2 > 0)) and ((d3 > 0) != (d4 > 0)):
        return True                          # cas général

    # cas dégénérés : un point aligné avec l'autre segment
    if d1 == 0 and sur_segment(p3, p1, p4):
        return True
    if d2 == 0 and sur_segment(p3, p2, p4):
        return True
    if d3 == 0 and sur_segment(p1, p3, p2):
        return True
    if d4 == 0 and sur_segment(p1, p4, p2):
        return True
    return False
```

The last four tests represent half the code for cases that intuition forgets: overlapping collinear segments, endpoints exactly on another segment. **In computational geometry, degenerate cases are not rare exceptions: they are real data.** Coordinates from a grid, cadastral plan, or mesh constantly produce alignments.

### 7.3.2. Example of use

```python
segments_se_croisent((0, 0), (4, 4), (0, 4), (4, 0))   # True  — croisement en (2,2)
segments_se_croisent((0, 0), (1, 1), (2, 2), (3, 3))   # False — alignés, disjoints
segments_se_croisent((0, 0), (2, 2), (1, 1), (3, 3))   # True  — alignés, chevauchants
segments_se_croisent((0, 0), (2, 0), (2, 0), (4, 0))   # True  — extrémité commune
```

### 7.3.3. Detecting all intersections: the sweep

Testing all pairs costs O(n²). The Bentley-Ottmann algorithm sweeps the plane with a vertical line and compares only segments **adjacent in vertical order**, achieving O((n + k) log n) for k intersections.

```mermaid
flowchart LR
    A["événements triés<br/>par abscisse"] --> B["extrémité gauche :<br/>insérer le segment"]
    A --> C["extrémité droite :<br/>retirer le segment"]
    A --> D["intersection :<br/>échanger l'ordre"]
    B --> E["tester les nouveaux<br/>voisins verticaux"]
    C --> E
    D --> E
```

Its full implementation exceeds the scope of this course; `shapely`, backed by the GEOS library, provides it — as well as boolean operations on polygons.

```python
from shapely.geometry import LineString

a = LineString([(0, 0), (4, 4)])
b = LineString([(0, 4), (4, 0)])
print(a.intersects(b), a.intersection(b))    # True POINT (2 2)
```

---

# 8. Combinatorial Optimization

Problems in this section have a **finite but enormous** solution space. Choosing a subset from 100 objects means 2¹⁰⁰ possibilities — more than there are atoms in the Milky Way. Enumeration is thus excluded, and either an exploitable structure must be found, or optimality must be abandoned.

## 8.1. The Knapsack Problem

### 8.1.1. Statement and variants

Given objects each with a weight and a value, and a bag with limited capacity, maximize the total value carried.

| Variant | Rule | Method | Complexity |
| --- | --- | --- | --- |
| Fractional | objects can be cut | greedy | O(n log n) |
| 0/1 | each object whole, once | dynamic programming | O(n·W) |
| Unbounded | any number of copies of each item | dynamic programming | O(n·W) |

The first line is instructive: making the problem **more permissive** makes it much easier. This is common in optimization.

### 8.1.2. The fractional variant: a correct greedy approach

```python
def sac_fractionnaire(objets: list[tuple], capacite: float) -> float:
    """`objets` : liste de (valeur, poids). Retourne la valeur maximale."""
    total = 0.0
    for valeur, poids in sorted(objets, key=lambda o: o[0] / o[1], reverse=True):
        if capacite <= 0:
            break
        pris = min(poids, capacite)
        total += valeur * pris / poids
        capacite -= pris
    return total
```

Sorting by **value density** — value per unit weight — is optimal, and the argument fits in one line: replacing a fraction of the densest object with another would reduce value for the same weight.

### 8.1.3. The 0/1 variant: dynamic programming

The greedy approach fails here. Counterexample: capacity 10, three objects.

| Object | Value | Weight | Density |
| --- | ---: | ---: | ---: |
| A | 10 | 6 | 1.67 |
| B | 7 | 5 | 1.40 |
| C | 7 | 5 | 1.40 |

The greedy approach takes A — the highest density — then only 4 capacity remains: neither B nor C fits. Total: **10**. The optimum takes B and C, totaling **14**.

The densest object is not always in the optimal solution: it is the indivisibility that breaks the greedy choice property.

```python
def sac_01(objets: list[tuple], capacite: int) -> tuple[int, list[int]]:
    """Retourne (valeur maximale, indices des objets retenus)."""
    n = len(objets)
    table = [[0] * (capacite + 1) for _ in range(n + 1)]

    for i in range(1, n + 1):
        valeur, poids = objets[i - 1]
        for c in range(capacite + 1):
            table[i][c] = table[i - 1][c]                    # ne pas prendre
            if poids <= c:
                table[i][c] = max(table[i][c],
                                  table[i - 1][c - poids] + valeur)   # prendre

    # remonter la table pour retrouver les objets choisis
    retenus, c = [], capacite
    for i in range(n, 0, -1):
        if table[i][c] != table[i - 1][c]:
            retenus.append(i - 1)
            c -= objets[i - 1][1]

    return table[n][capacite], retenus[::-1]
```

```python
objets = [(10, 6), (7, 5), (7, 5)]
print(sac_01(objets, 10))              # (14, [1, 2])  — les deux derniers
print(sac_fractionnaire(objets, 10))   # 15.6 — on coupe, donc on fait mieux
```

The difference between 14 and 15.6 exactly measures the cost of indivisibility.

### 8.1.4. Pseudo-polynomial complexity

O(n·W) appears polynomial. It is not: `W` is a **value**, not a data size. A capacity of 10⁹ fits in ten characters but generates a billion columns.

> **A complexity that depends on the value of a number, rather than the number of digits that represent it, is called *pseudo-polynomial*.** The 0/1 knapsack problem remains NP-hard.

This is the distinction students most often miss, and it determines the practical applicability of the algorithm.

## 8.2. The traveling salesman problem

### 8.2.1. Statement

Visit n cities once each and return to the start, minimizing the total distance. The naive enumeration costs (n−1)!/2 tours: 181,440 for 10 cities, more than 10⁶⁰ for 50.

### 8.2.2. The exact solution: Held-Karp

```python
from functools import cache


def tsp_exact(distances: list[list[float]]) -> tuple[float, list[int]]:
    """Programmation dynamique sur les sous-ensembles. O(n²·2ⁿ).

    L'état est (ensemble de villes visitées, ville courante). Le masque de bits
    représente l'ensemble : la ville i est visitée si le bit i vaut 1.
    """
    n = len(distances)
    complet = (1 << n) - 1

    @cache
    def parcourir(visitees: int, ville: int) -> float:
        if visitees == complet:
            return distances[ville][0]
        return min(
            distances[ville][suivante] + parcourir(visitees | (1 << suivante), suivante)
            for suivante in range(n)
            if not visitees & (1 << suivante)
        )

    cout = parcourir(1, 0)

    # reconstruction de la tournée
    tournee, visitees, ville = [0], 1, 0
    while visitees != complet:
        suivante = min(
            (v for v in range(n) if not visitees & (1 << v)),
            key=lambda v: distances[ville][v] + parcourir(visitees | (1 << v), v),
        )
        tournee.append(suivante)
        visitees |= 1 << suivante
        ville = suivante

    return cout, tournee
```

```python
distances = [[0, 10, 15, 20],
             [10, 0, 35, 25],
             [15, 35, 0, 30],
             [20, 25, 30, 0]]
print(tsp_exact(distances))      # (80, [0, 1, 3, 2])
```

O(n²·2ⁿ) is a significant improvement over O(n!)—but remains exponential. In practice, the limit lies around twenty cities.

### 8.2.3. Heuristics

Beyond that, we give up on optimality for a good solution. Two building blocks suffice to achieve respectable results.

```python
def plus_proche_voisin(distances: list[list[float]], depart: int = 0) -> list[int]:
    """Construction gloutonne. Rapide, typiquement 25 % au-dessus de l'optimum."""
    n = len(distances)
    tournee = [depart]
    restantes = set(range(n)) - {depart}
    while restantes:
        courante = tournee[-1]
        suivante = min(restantes, key=lambda v: distances[courante][v])
        tournee.append(suivante)
        restantes.remove(suivante)
    return tournee


def longueur(distances, tournee) -> float:
    return sum(distances[tournee[i]][tournee[(i + 1) % len(tournee)]]
               for i in range(len(tournee)))


def deux_opt(distances: list[list[float]], tournee: list[int]) -> list[int]:
    """Amélioration locale : décroiser les arêtes qui se croisent.

    Tant qu'un échange réduit la longueur, on le fait. On s'arrête sur un
    optimum local — pas global.
    """
    ameliore = True
    while ameliore:
        ameliore = False
        for i in range(1, len(tournee) - 1):
            for j in range(i + 1, len(tournee)):
                candidate = tournee[:i] + tournee[i:j + 1][::-1] + tournee[j + 1:]
                if longueur(distances, candidate) < longueur(distances, tournee):
                    tournee = candidate
                    ameliore = True
    return tournee
```

The intuition behind 2-opt is geometric: in the Euclidean plane, **an optimal tour never crosses itself**. Each crossing can be resolved by reversing a segment, which always shortens the path.

### 8.2.4. What to remember

| Size | Approach |
| --- | --- |
| n ≤ 20 | Held-Karp, exact solution |
| n ≤ 100,000 | heuristics: nearest neighbor, followed by 2-opt or Lin-Kernighan |
| in production | a solver: OR-Tools, Concorde |

And the general lesson from section 8:

> Facing an NP-hard problem, the question is not "what algorithm solves it," but **"what am I willing to give up":** optimality, generality, or time.

---

# 9. Parallel and concurrent algorithms

## 9.1. The global lock, and what it becomes

For thirty years, the answer to "why don't my Python threads use more than one core?" was the **global interpreter lock** (*GIL*): only one thread executes Python bytecode at a time.

This is no longer a given. PEP 703 has designed a lock-free version, and PEP 779 has promoted it from "experimental" to **officially supported** in Python 3.14, released in October 2025.

```bash
python3.14t --version        # le suffixe « t » désigne la version sans verrou
```

Key points to know:

- overhead on single-threaded code: **5 to 10%**, compared to about 40% during the experimental phase of 3.13;
- observed speedup on multi-threaded computation: a factor of **2 to 4** on four cores;
- 15 to 20% higher memory consumption;
- **the version remains optional**: it is not installed by default;
- if a non-declared compatible C extension is imported, the interpreter **silently reactivates the lock** for the entire process. Threads continue running, but no longer in parallel.

The last point is what matters in practice: in a real project with NumPy, Pandas, and some compiled libraries, the guarantee of parallelism depends on the full stack, not just our code.

The roadmap plans a Phase III where the lock-free version becomes the default, without a set date.

## 9.2. Choosing the right tool

```mermaid
flowchart TB
    A["Ma tâche est-elle limitée par..."] --> B["l'attente<br/>réseau, disque, base"]
    A --> C["le calcul<br/>processeur saturé"]
    B --> D["asyncio<br/>un fil, milliers de tâches"]
    B --> E["ThreadPoolExecutor<br/>si bibliothèque synchrone"]
    C --> F["ProcessPoolExecutor<br/>fonctionne partout"]
    C --> G["fils sur 3.14t<br/>si toute la pile est compatible"]
    C --> H["NumPy vectorisé<br/>souvent la vraie réponse"]
```

The `H` branch deserves to be addressed upfront: before parallelizing a Python loop, one should ask whether it shouldn't simply disappear. A vectorized NumPy operation is already in C, often multi-threaded, and generally faster than the same loop distributed across four processes.

## 9.3. `concurrent.futures`, the single interface

The module offers the same interface for threads and processes, allowing one to change their mind by modifying a single word.

```python
from concurrent.futures import ProcessPoolExecutor, ThreadPoolExecutor
import math


def est_premier(n: int) -> bool:
    if n < 2:
        return False
    for d in range(2, math.isqrt(n) + 1):
        if n % d == 0:
            return False
    return True


nombres = [112_272_535_095_293, 112_582_705_942_171, 115_280_095_190_773,
           115_797_848_077_099, 1_099_726_899_285_419]

if __name__ == "__main__":
    # calcul : les processus contournent le verrou global
    with ProcessPoolExecutor() as executeur:
        resultats = list(executeur.map(est_premier, nombres))
```

```python
# attente : les fils suffisent, ils sont bien moins coûteux
with ThreadPoolExecutor(max_workers=32) as executeur:
    pages = list(executeur.map(telecharger, urls))
```

Three precautions with processes:

- arguments and results are **serialized** by `pickle` — an unserializable object fails, and large arrays are expensive to transmit;
- creating a process costs milliseconds: for short tasks, parallelization slows things down;
- on Windows and macOS, top-level code is re-executed in each child process, hence the need for `if __name__ == "__main__":` above.

## 9.4. Data Parallelism: Divide and Conquer

The merge sort from part 2 naturally parallelizes, as its two halves are independent.

```python
from concurrent.futures import ProcessPoolExecutor


def tri_fusion_parallele(tableau: list, profondeur: int = 2) -> list:
    """Parallélise les `profondeur` premiers niveaux de récursion, puis
    bascule en séquentiel : au-delà, le coût de création des processus
    dépasse le gain."""
    if len(tableau) <= 1:
        return tableau
    if profondeur == 0:
        return tri_fusion(tableau)

    milieu = len(tableau) // 2
    with ProcessPoolExecutor(max_workers=2) as executeur:
        gauche = executeur.submit(tri_fusion_parallele, tableau[:milieu], profondeur - 1)
        droite = executeur.submit(tri_fusion_parallele, tableau[milieu:], profondeur - 1)
        return fusionner(gauche.result(), droite.result())
```

The `profondeur` parameter illustrates a general rule. **Granularity matters.** When tasks are too small, coordination costs cancel out the gains. When tasks are too large, some cores sit idle.

## 9.5. Amdahl's Law

If a fraction *p* of the program is parallelizable, the maximum speedup on *n* cores is:

```text
            1
S(n) = ─────────────
       (1 − p) + p/n
```

With 90% parallelizable code and an infinite number of cores, the speedup caps at **10**. With 95%, it reaches 20.

```python
def amdahl(p: float, n: int) -> float:
    return 1 / ((1 - p) + p / n)


amdahl(0.90, 4)      # 3.08
amdahl(0.90, 64)     # 8.77
amdahl(0.90, 10**6)  # 9.99 — le plafond
```

> **Optimizing the sequential part often yields more benefit than adding more cores.** This is the most useful counterargument to present against a parallelization project.

## 9.6. Subinterpreters

Stabilized by PEP 734 in Python 3.14, they offer a middle ground: multiple interpreters within a single process, each with its own state and lock. This provides memory isolation similar to processes but with a much lower creation cost — useful for web servers or task queues.

---

# 10. Artificial Intelligence and Learning Algorithms

This section is not a machine learning course — see [[Data Mining en Python]] — but an **algorithmic** examination of two classic methods. The question is not "how to use them" but "what is computed, at what cost, and why it converges."

## 10.1. K-Means Clustering

### 10.1.1. Lloyd's Algorithm

```text
1. choisir k centres initiaux
2. répéter :
       affecter chaque point au centre le plus proche
       recalculer chaque centre comme barycentre de son groupe
   jusqu'à stabilisation
```

```python
import random


def distance2(a, b) -> float:
    return sum((x - y) ** 2 for x, y in zip(a, b))


def barycentre(points: list[tuple]) -> tuple:
    n = len(points)
    return tuple(sum(coord) / n for coord in zip(*points))


def kmeans(points: list[tuple], k: int, iterations: int = 100,
           graine: int = 42) -> tuple[list, list]:
    rng = random.Random(graine)
    centres = rng.sample(points, k)

    for _ in range(iterations):
        groupes = [[] for _ in range(k)]
        for point in points:
            indice = min(range(k), key=lambda i: distance2(point, centres[i]))
            groupes[indice].append(point)

        nouveaux = [barycentre(g) if g else centres[i]
                    for i, g in enumerate(groupes)]
        if nouveaux == centres:
            return centres, groupes          # convergence
        centres = nouveaux

    return centres, groupes
```

`distance2` returns the squared distance: the square root does not change the order of comparisons, and avoiding it saves a calculation per point and per center.

### 10.1.2. Why It Converges, and to What

Each of the two steps **decreases** the inertia — the sum of squared distances of each point to its center. Since the number of partitions is finite and inertia decreases as long as assignments change, the algorithm terminates.

However, it converges to a **local minimum**, depending on the initial centers:

```python
kmeans(nuage, 3, graine=1)      # une partition
kmeans(nuage, 3, graine=2)      # possiblement une autre
```

Hence the **k-means++** initialization, which selects initial centers far apart from each other, and the common practice of running multiple executions and keeping the best — `n_init` in scikit-learn.

### 10.1.3. Limitations

- **k must be fixed in advance.** The elbow method and silhouette score help, but do not definitively decide.
- **Groups are assumed to be spherical and of similar size.** K-means fails where DBSCAN succeeds on nested growing clusters.
- **Complexity:** O(n·k·d·i) for n points in dimension d over i iterations.
- **Normalization is essential:** a variable expressed in euros overwhelms one expressed in years.

```python
from sklearn.cluster import KMeans

modele = KMeans(n_clusters=3, n_init=10, random_state=42).fit(donnees)
```

## 10.2. Decision Trees

### 10.2.1. Splitting Criterion

A decision tree poses successive questions about variables. The main challenge is choosing, at each node, **which question produces the best split**.

Gini impurity measures disorder in a set: 0 if all elements share the same label, maximal if labels are evenly distributed.

```python
from collections import Counter


def gini(etiquettes: list) -> float:
    n = len(etiquettes)
    if n == 0:
        return 0.0
    return 1 - sum((c / n) ** 2 for c in Counter(etiquettes).values())
```

```python
gini(["a", "a", "a", "a"])        # 0.0   — pur
gini(["a", "a", "b", "b"])        # 0.5   — équiréparti
gini(["a", "a", "a", "b"])        # 0.375
```

The **gain** of a split is the reduction in impurity it produces, weighted by the size of the branches:

```python
def gain(parent: list, gauche: list, droite: list) -> float:
    n = len(parent)
    return gini(parent) - (len(gauche) / n * gini(gauche)
                           + len(droite) / n * gini(droite))
```

### 10.2.2. Recursive Construction

```python
def meilleure_decoupe(donnees: list[tuple], etiquettes: list):
    """Cherche exhaustivement (variable, seuil) maximisant le gain.

    Coût : O(variables × valeurs distinctes × n). C'est là que passe
    l'essentiel du temps d'entraînement.
    """
    meilleur, choix = 0.0, None
    for variable in range(len(donnees[0])):
        for seuil in sorted({ligne[variable] for ligne in donnees}):
            gauche = [e for l, e in zip(donnees, etiquettes) if l[variable] <= seuil]
            droite = [e for l, e in zip(donnees, etiquettes) if l[variable] > seuil]
            if not gauche or not droite:
                continue
            g = gain(etiquettes, gauche, droite)
            if g > meilleur:
                meilleur, choix = g, (variable, seuil)
    return choix, meilleur
```

The algorithm is **greedy**: it chooses the best local split without reconsidering. Finding the optimal tree is NP-hard — we revisit section 5.3 and its warning.

### 10.2.3. Overfitting, and Pruning

A tree without constraints continues to split until every leaf is pure. It then achieves 100% on training and generalizes poorly: it has memorized, not learned.

Three safeguards:

```python
from sklearn.tree import DecisionTreeClassifier

modele = DecisionTreeClassifier(
    max_depth=5,               # profondeur maximale
    min_samples_leaf=20,       # taille minimale d'une feuille
    ccp_alpha=0.01,            # élagage par complexité de coût
    random_state=42,
)
```

> **A deep tree is not a wise tree.** Depth measures the fineness of the split, not the quality of generalization—and the two vary inversely beyond a certain point.

### 10.2.4. From Trees to Forests

A single tree is unstable: changing a few examples changes its structure. Ensemble methods exploit this instability instead of suffering from it.

| Method | Principle |
| --- | --- |
| Random forest | multiple trees on randomly sampled data and features, majority vote |
| Gradient boosting | trees built sequentially, each correcting the errors of the previous |

The price is interpretability: a single tree is readable and explainable—decisive in light of the GDPR's right to explanation—whereas a forest of five hundred trees is no longer readable.

---

# 11. Final Course Project

## 11.1. Objective

The project aims to do what isolated exercises cannot: **choose** an algorithm, justify the choice, measure what it produces, and recognize its limitations.

The expectation is not to write the fastest code, but to know why it is fast—or why it is not.

## 11.2. Proposed Topics

Each topic mobilizes at least three parts of the course.

**Multimodal Route Planner.** From an OpenStreetMap excerpt, compute the best route combining walking and public transport. *Parts 3, 4, 9.* The topic becomes interesting when cost depends on time—a single arc no longer has a fixed weight.

**Spell Corrector.** Propose corrections for a word missing from a dictionary, ranked by likelihood. *Parts 5, 6.* Sort candidates by prefix, rank by edit distance, and include a response time constraint.

**Production Scheduler.** Distribute tasks across machines to minimize total duration. *Parts 5, 8.* NP-hard: a heuristic and a lower bound are expected, not the optimum.

**Community Detection.** On a collaboration graph, identify groups. *Parts 3, 4, 10.* An opportunity to compare a graph-based approach with a partitioning approach.

**Bounding and Collisions.** Detect collisions between moving objects in the plane. *Parts 7, 9.* Convex hulls, intersection tests, and spatial partitioning to avoid O(n²).

## 11.3. Expectations

```text
1. Énoncé du problème et modélisation retenue
2. Choix des algorithmes, avec justification et complexité annoncée
3. Mise en œuvre commentée, testée
4. Mesures : temps réel selon la taille des données
5. Comparaison de la mesure à la complexité théorique, et explication des écarts
6. Limites connues et pistes d'amélioration
```

Point 5 is the heart of the exercise. A discrepancy between an O(n log n) claim and a curve that doesn't match it always has a cause: hidden constant, processor cache, memory allocation, or misanalyzed complexity. **Identifying it is better than achieving a nice curve.**

## 11.4. Evaluation Criteria

| Criterion | Weight |
| --- | ---: |
| Correctness of modeling and algorithmic choice | 30% |
| Correctness of implementation, presence of tests | 25% |
| Quality of measurement and analysis | 25% |
| Clarity on limitations | 10% |
| Clarity of code and presentation | 10% |

A project that honestly acknowledges a limitation scores higher than one that hides it. In algorithms as elsewhere, **knowing what you don't know is part of the result**.

## 11.5. A Methodological Warning

A code assistant will easily produce an implementation of Dijkstra or KMP. That is not what is evaluated. What is evaluated: the choice of data structure, complexity analysis, design of the measurement protocol, and interpretation of results.

This is also what the profession demands. Writing a sort is a school exercise; knowing not to write it, and why, is a professional skill.

---

# 12. What the Standard Library Already Provides

The previous sections reimplement structures and algorithms that Python provides. This is not contradictory: **we write them to understand them, we use the modules to produce**. One must still know what exists.

## 12.1. The Mapping Table

| Written in this course | To use in production | Note |
| --- | --- | --- |
| `quicksort`, `mergesort` | `sorted`, `list.sort` | Timsort, stable, O(n log n), written in C |
| `binary_search` | `bisect.bisect_left` | insertion and search in a sorted list |
| class `Tas` | `heapq` | min-heap on a regular list |
| queue for BFS | `collections.deque` | `popleft` in O(1), whereas `list.pop(0)` is in O(n) |
| manual memoization | `functools.cache` | one line |
| counting occurrences | `collections.Counter` | with `most_common` |
| complete graphs | `networkx` | Dijkstra, Kruskal, flows, communities |

## 12.2. Two Performance Pitfalls

**`list.pop(0)` is O(n).** A queue implemented with a list degrades a BFS from O(V + E) to O(V²). `collections.deque` fixes this without changing anything else.

```python
from collections import deque

file = deque(["A"])
sommet = file.popleft()      # O(1)
file.append("B")             # O(1)
```

**String concatenation in a loop is quadratic.** Each `+=` copies the entire string.

```python
# O(n²)
resultat = ""
for morceau in morceaux:
    resultat += morceau

# O(n)
resultat = "".join(morceaux)
```

## 12.3. Measure Before Optimizing

```python
import timeit
timeit.timeit(lambda: ma_fonction(donnees), number=100)
```

```bash
python3 -m cProfile -s cumtime mon_script.py    # où passe le temps
```

> **An O(n log n) algorithm written in Python can be slower than an O(n²) algorithm written in C for typical sizes.** Complexity describes asymptotic behavior, not performance on your data. A `sorted` on ten thousand elements beats any manual implementation, regardless of its elegance.

The resulting work rule: first write the simplest and most readable version, measure, then optimize only what the measurement identifies.
