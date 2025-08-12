# Welcome to the pyAlgorithm wiki!

---

# Table of Contents

* [[Data structures (classes)](https://chatgpt.com/?model=gpt-5&temporary-chat=true#data-structures-classes)](#data-structures-classes)

  * [[Array](https://chatgpt.com/?model=gpt-5&temporary-chat=true#array)](#array)
  * [[ListNode & LinkedList](https://chatgpt.com/?model=gpt-5&temporary-chat=true#listnode--linkedlist)](#listnode--linkedlist)
  * [[Stack](https://chatgpt.com/?model=gpt-5&temporary-chat=true#stack)](#stack)
  * [[Queue](https://chatgpt.com/?model=gpt-5&temporary-chat=true#queue)](#queue)
  * [[Deque](https://chatgpt.com/?model=gpt-5&temporary-chat=true#deque)](#deque)
  * [[PriorityQueue](https://chatgpt.com/?model=gpt-5&temporary-chat=true#priorityqueue)](#priorityqueue)
  * [[HashTable](https://chatgpt.com/?model=gpt-5&temporary-chat=true#hashtable)](#hashtable)
  * [[BinarySearchTree](https://chatgpt.com/?model=gpt-5&temporary-chat=true#binarysearchtree)](#binarysearchtree)
  * [[AVLTree](https://chatgpt.com/?model=gpt-5&temporary-chat=true#avltree)](#avltree)
  * [[RedBlackTree](https://chatgpt.com/?model=gpt-5&temporary-chat=true#redblacktree)](#redblacktree)
  * [[Graph](https://chatgpt.com/?model=gpt-5&temporary-chat=true#graph)](#graph)
  * [[Trie](https://chatgpt.com/?model=gpt-5&temporary-chat=true#trie)](#trie)
  * [[Heap](https://chatgpt.com/?model=gpt-5&temporary-chat=true#heap)](#heap)
  * [[SegmentTree](https://chatgpt.com/?model=gpt-5&temporary-chat=true#segmenttree)](#segmenttree)
  * [[BIT (Fenwick Tree)](https://chatgpt.com/?model=gpt-5&temporary-chat=true#bit-fenwick-tree)](#bit-fenwick-tree)
  * [[DSU (Disjoint Set Union)](https://chatgpt.com/?model=gpt-5&temporary-chat=true#dsu-disjoint-set-union)](#dsu-disjoint-set-union)
  * [[SuffixArray](https://chatgpt.com/?model=gpt-5&temporary-chat=true#suffixarray)](#suffixarray)
  * [[SuffixTree](https://chatgpt.com/?model=gpt-5&temporary-chat=true#suffixtree)](#suffixtree)
  * [[SkipList](https://chatgpt.com/?model=gpt-5&temporary-chat=true#skiplist)](#skiplist)
  * [[BitSet](https://chatgpt.com/?model=gpt-5&temporary-chat=true#bitset)](#bitset)
  * [[SieveOfEratosthenes](https://chatgpt.com/?model=gpt-5&temporary-chat=true#sieveoferatosthenes)](#sieveoferatosthenes)
  * [[SparseTableRMQ](https://chatgpt.com/?model=gpt-5&temporary-chat=true#sparsetablermq)](#sparsetablermq)
* [[Algorithms & utilities (functions)](https://chatgpt.com/?model=gpt-5&temporary-chat=true#algorithms--utilities-functions)](#algorithms--utilities-functions)

  * [[quicksort](https://chatgpt.com/?model=gpt-5&temporary-chat=true#quicksort)](#quicksort)
  * [[isSorted](https://chatgpt.com/?model=gpt-5&temporary-chat=true#issorted)](#issorted)
  * [binary\_search](#[binary_search](https://chatgpt.com/?model=gpt-5&temporary-chat=true#binary_search))
  * [[gcd](https://chatgpt.com/?model=gpt-5&temporary-chat=true#gcd)](#gcd)
  * [[lcm](https://chatgpt.com/?model=gpt-5&temporary-chat=true#lcm)](#lcm)
  * [prime\_factors](#[prime_factors](https://chatgpt.com/?model=gpt-5&temporary-chat=true#prime_factors))
  * [[binomial](https://chatgpt.com/?model=gpt-5&temporary-chat=true#binomial)](#binomial)
  * [[exp](https://chatgpt.com/?model=gpt-5&temporary-chat=true#exp)](#exp)
  * [[factorial](https://chatgpt.com/?model=gpt-5&temporary-chat=true#factorial)](#factorial)
  * [matrix\_determinant](#[matrix_determinant](https://chatgpt.com/?model=gpt-5&temporary-chat=true#matrix_determinant))
  * [[matMul](https://chatgpt.com/?model=gpt-5&temporary-chat=true#matmul)](#matmul)
  * [matrix\_inverse](#[matrix_inverse](https://chatgpt.com/?model=gpt-5&temporary-chat=true#matrix_inverse))
  * [mod\_inverse](#[mod_inverse](https://chatgpt.com/?model=gpt-5&temporary-chat=true#mod_inverse))
  * [chinese\_remainder\_theorem](#[chinese_remainder_theorem](https://chatgpt.com/?model=gpt-5&temporary-chat=true#chinese_remainder_theorem))

---

# Data structures (classes)

## Array  | [[Wikipedia: Array data structure](https://en.wikipedia.org/wiki/Array_data_structure)](https://en.wikipedia.org/wiki/Array_data_structure)

```python
from pyAlgorithm import Array

arr = Array(4)
arr.set(0, "alpha")
arr.set(3, "omega")

print(arr.get(0))   # alpha
print(arr.get(3))   # omega
print(arr.size())   # 4
```

## ListNode & LinkedList  | [[Wikipedia: Linked list](https://en.wikipedia.org/wiki/Linked_list)](https://en.wikipedia.org/wiki/Linked_list)

```python
from pyAlgorithm import ListNode, LinkedList

ll = LinkedList()
for x in [3, 2, 1]:
    ll.insert(x)              # head <- 1 -> 2 -> 3

print(ll.search(2))           # True
ll.delete(2)
print(ll.search(2))           # False
```

## Stack  | [[Wikipedia: Stack (abstract data type)](https://en.wikipedia.org/wiki/Stack_(abstract_data_type))](https://en.wikipedia.org/wiki/Stack_%28abstract_data_type%29)

```python
from pyAlgorithm import Stack

s = Stack()
s.push("a")
s.push("b")
print(s.peek())      # b
print(s.pop())       # b
print(s.is_empty())  # False
print(s.size())      # 1
```

## Queue  | [[Wikipedia: Queue (abstract data type)](https://en.wikipedia.org/wiki/Queue_(abstract_data_type))](https://en.wikipedia.org/wiki/Queue_%28abstract_data_type%29)

```python
from pyAlgorithm import Queue

q = Queue()
q.enqueue(10)
q.enqueue(20)
print(q.peek())     # 10
print(q.dequeue())  # 10
print(q.size())     # 1
```

## Deque  | [[Wikipedia: Double-ended queue](https://en.wikipedia.org/wiki/Double-ended_queue)](https://en.wikipedia.org/wiki/Double-ended_queue)

```python
from pyAlgorithm import Deque

dq = Deque()
dq.append(10)
dq.appendleft(5)
print(dq.peek())      # 10
print(dq.peekleft())  # 5
dq.pop()
dq.popleft()
print(dq.is_empty())  # True
```

## PriorityQueue  | [[Wikipedia: Priority queue](https://en.wikipedia.org/wiki/Priority_queue)](https://en.wikipedia.org/wiki/Priority_queue)

```python
from pyAlgorithm import PriorityQueue

# Min-heap (default)
pq = PriorityQueue()
for x in [4, 2, 7]:
    pq.push(x)

print(pq.top())   # 2
print(pq.pop())   # 2
print(pq.size())  # 2

# Max-heap
max_pq = PriorityQueue(max=True)
for x in [4, 2, 7]:
    max_pq.push(x)

print(max_pq.pop())  # 7
```

## HashTable  | [[Wikipedia: Hash table](https://en.wikipedia.org/wiki/Hash_table)](https://en.wikipedia.org/wiki/Hash_table)

```python
from pyAlgorithm import HashTable

ht = HashTable()
ht.insert("name", "Alice")
ht.insert("name", "Bob")  # update
print(ht.get("name"))     # Bob

ht.delete("name")
try:
    ht.get("name")
except KeyError as e:
    print("Missing:", e)
```

## BinarySearchTree  | [[Wikipedia: Binary search tree](https://en.wikipedia.org/wiki/Binary_search_tree)](https://en.wikipedia.org/wiki/Binary_search_tree)

```python
from pyAlgorithm import BinarySearchTree

bst = BinarySearchTree()
for x in [10, 5, 15, 12]:
    bst.insert(x)

node = bst.search(5)
print(node.key if node else None)  # 5

bst.delete(10)                     # remove root
print(bst.search(10))              # None
```

## AVLTree  | [[Wikipedia: AVL tree](https://en.wikipedia.org/wiki/AVL_tree)](https://en.wikipedia.org/wiki/AVL_tree)

```python
from pyAlgorithm import AVLTree

avl = AVLTree()
for x in [10, 20, 5, 4, 15, 30]:
    avl.insert(x)

avl.delete(10)   # rebalances as needed
```

## RedBlackTree  | [[Wikipedia: Red–black tree](https://en.wikipedia.org/wiki/Red%E2%80%93black_tree)](https://en.wikipedia.org/wiki/Red%E2%80%93black_tree)

```python
from pyAlgorithm import RedBlackTree

rbt = RedBlackTree()
for x in [10, 20, 15, 5, 1]:
    rbt.insert(x)

rbt.delete(10)   # maintains red-black properties
```

## Graph  | [[Wikipedia: Graph (abstract data type)](https://en.wikipedia.org/wiki/Graph_(abstract_data_type))](https://en.wikipedia.org/wiki/Graph_%28abstract_data_type%29)

```python
from pyAlgorithm import Graph

g = Graph()
g.add_vertex("A")
g.add_edge("A", "B")
g.add_edge("A", "C")

print(g.get_adjacency_list())
# {'A': ['B', 'C'], 'B': ['A'], 'C': ['A']}

g.remove_edge("A", "B")
g.remove_vertex("C")
print(g.get_adjacency_list())
# {'A': [], 'B': []}
```

## Trie  | [[Wikipedia: Trie](https://en.wikipedia.org/wiki/Trie)](https://en.wikipedia.org/wiki/Trie)

```python
from pyAlgorithm import Trie

tr = Trie()
tr.insert("apple")
print(tr.search("apple"))     # True
print(tr.search("app"))       # False
print(tr.starts_with("app"))  # True
tr.insert("app")
print(tr.search("app"))       # True
```

## Heap  | [[Wikipedia: Heap (data structure)](https://en.wikipedia.org/wiki/Heap_(data_structure))](https://en.wikipedia.org/wiki/Heap_%28data_structure%29)

```python
from pyAlgorithm import Heap

h = Heap([4, 1, 3, 2])
h.push(0)
print(h.pop())   # 0
print(h.peek())  # 1
print(h.size())  # 4

# Max-heap via key
max_heap = Heap([4, 1, 3, 2], key=lambda x: -x)
print(max_heap.pop())  # 4
```

## SegmentTree  | [[Wikipedia: Segment tree](https://en.wikipedia.org/wiki/Segment_tree)](https://en.wikipedia.org/wiki/Segment_tree)

```python
from pyAlgorithm import SegmentTree

st = SegmentTree(8)   # indices: 0..7
st.set(3, 5)
st.set(5, 2)
print(st.query(3, 5))       # 7
print(SegmentTree.LOG2(8))  # 3
```

## BIT (Fenwick Tree)  | [[Wikipedia: Fenwick tree](https://en.wikipedia.org/wiki/Fenwick_tree)](https://en.wikipedia.org/wiki/Fenwick_tree)

```python
from pyAlgorithm import BIT

bit = BIT(10)            # 1-based
bit.add(3, 5)
bit.add(5, 2)
print(bit.sum(5))         # 7
print(bit.range_sum(3,5)) # 7
```

## DSU (Disjoint Set Union)  | [[Wikipedia: Disjoint-set data structure](https://en.wikipedia.org/wiki/Disjoint-set_data_structure)](https://en.wikipedia.org/wiki/Disjoint-set_data_structure)

```python
from pyAlgorithm import DSU

dsu = DSU(5)               # sets: {0},{1},{2},{3},{4}
dsu.link(0, 1)
dsu.link(1, 2)
print(dsu.same_set(0, 2))    # True
print(dsu.same_set(0, 3))    # False
print(dsu.component_size(2)) # 3
```

## SuffixArray  | [[Wikipedia: Suffix array](https://en.wikipedia.org/wiki/Suffix_array)](https://en.wikipedia.org/wiki/Suffix_array)

```python
from pyAlgorithm import SuffixArray

sa = SuffixArray("banana")
print(sa.get_suffix_array())   # [5, 3, 1, 0, 4, 2]
```

## SuffixTree  | [[Wikipedia: Suffix tree](https://en.wikipedia.org/wiki/Suffix_tree)](https://en.wikipedia.org/wiki/Suffix_tree)

```python
from pyAlgorithm import SuffixTree

stree = SuffixTree("banana")
print(stree.search("ana"))    # True
print(stree.search("apple"))  # False
```

## SkipList  | [[Wikipedia: Skip list](https://en.wikipedia.org/wiki/Skip_list)](https://en.wikipedia.org/wiki/Skip_list)

```python
from pyAlgorithm import SkipList

sl = SkipList()
sl.insert(10, "a")
sl.insert(20, "b")
sl.insert(15, "c")

print(sl.search(15))  # 'c'
sl.delete(15)
print(sl.search(15))  # None
```

## BitSet  | [[Wikipedia: Bit array](https://en.wikipedia.org/wiki/Bit_array)](https://en.wikipedia.org/wiki/Bit_array)

```python
from pyAlgorithm import BitSet

bs = BitSet(10)
bs.set(3)
bs.set(5)

print(bs.test(3))  # True
print(bs[5])       # True via __getitem__
bs[5] = False
print(bs[5])       # False
print(bs.count())  # 1
print(bs)          # e.g., '0001000000'
```

## SieveOfEratosthenes  | [[Wikipedia: Sieve of Eratosthenes](https://en.wikipedia.org/wiki/Sieve_of_Eratosthenes)](https://en.wikipedia.org/wiki/Sieve_of_Eratosthenes)

```python
from pyAlgorithm import SieveOfEratosthenes

sieve = SieveOfEratosthenes(30)
print(sieve.get_primes())   # [2, 3, 5, 7, 11, 13, 17, 19, 23, 29]

sieve.setN(10)
print(sieve.get_primes())   # [2, 3, 5, 7]
print(sieve.getPrimeArr())  # boolean primality array up to 10
```

## SparseTableRMQ  | [[Wikipedia: Sparse table](https://en.wikipedia.org/wiki/Sparse_table)](https://en.wikipedia.org/wiki/Sparse_table)

```python
from pyAlgorithm import SparseTableRMQ

arr = [7, 2, 3, 0, 5, 10, 3, 12, 18]
st = SparseTableRMQ(arr)
print(st.query(0, 3))  # 0 (min in [7,2,3,0])
print(st.query(4, 6))  # 3 (min in [5,10,3])
```

---

# Algorithms & utilities (functions)

## quicksort

```python
from pyAlgorithm import quicksort

print(quicksort([3, 6, 2, 5, 1]))   # [1, 2, 3, 5, 6]
print(quicksort([]))                # []
```

## isSorted

```python
from pyAlgorithm import isSorted

print(isSorted([1, 2, 3, 4]))   # True
print(isSorted([3, 2, 1]))      # False
print(isSorted([]))             # True
```

## binary\_search

```python
from pyAlgorithm import binary_search

idx = binary_search([5, 3, 1, 4, 2], 4)
print(idx)  # 3 (in sorted [1,2,3,4,5])
```

## gcd

```python
from pyAlgorithm import gcd

print(gcd(48, 18))  # 6
print(gcd(7, 5))    # 1
```

## lcm

```python
from pyAlgorithm import lcm

print(lcm(12, 18))  # 36
print(lcm(7, 5))    # 35
```

## prime\_factors

```python
from pyAlgorithm import prime_factors

print(prime_factors(60))  # [2, 2, 3, 5]
print(prime_factors(13))  # [13]
```

## binomial

```python
from pyAlgorithm import binomial

print(binomial(5, 2, 1_000_000_007))  # 10
print(binomial(10, 3, 13))            # 3
```

## exp

```python
from pyAlgorithm import exp

print(exp(2, 10, 1000))  # 24
print(exp(5, 0, 13))     # 1
```

## factorial

```python
from pyAlgorithm import factorial

print(factorial(5))  # 120
print(factorial(0))  # 1
```

## matrix\_determinant

```python
from pyAlgorithm import matrix_determinant

mat = (
    (1, 2, 3),
    (0, 4, 5),
    (1, 0, 6)
)
print(matrix_determinant(mat))  # 22
```

## matMul

```python
from pyAlgorithm import matMul

A = [[1, 2], [3, 4]]
B = [[5, 6], [7, 8]]
print(matMul(A, B))  # [[19, 22], [43, 50]]
```

## matrix\_inverse

```python
from pyAlgorithm import matrix_inverse

A = [[4, 7], [2, 6]]
invA = matrix_inverse(A)
print([[round(x, 3) for x in row] for row in invA])
# [[0.6, -0.7], [-0.2, 0.4]]
```

## mod\_inverse

```python
from pyAlgorithm import mod_inverse

print(mod_inverse(3, 11))   # 4
print(mod_inverse(10, 17))  # 12
```

## chinese\_remainder\_theorem

```python
from pyAlgorithm import chinese_remainder_theorem

a = [2, 3, 2]
m = [3, 5, 7]
print(chinese_remainder_theorem(a, m))  # 23
```

