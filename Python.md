### Memory Types
* **Stack Memory**
     * Used for storing function calls, local variables, and control flow.
     * Objects declared on stack memory are cleaned up once the function return.
                    
* **Heap Memory** 
     * Used for storing all Python objects (e.g., lists, dictionaries, custom objects).
     * Dynamic memory - Holds object for defined lifetime.

### Memory management Techniques
* **Reference Counter**
      *Python keep track of reference to each objects.
      * Whenever a object is created or initialized the reference to the object will be 1. If same object is referenced it increases the counter (which will be very usable incase of immutable data structures).
      * When reference to object is reduced to 0 then the space occupied by the object is cleared.  

* **Garbage Collector**
     * Used to deallocate memory occupied which cant be freed up by reference counter. Specifically used for circular references.
     * It periodically runs a mark-and-sweep algorithm to identify and clean up unused objects.
```Python
# Example for Circular referencing
class Node:
    def __init__(self, value):
        self.value = value
        self.ref = None

# Create a circular reference
a = Node(1)
b = Node(2)
a.ref = b
b.ref = a

del a  # Decreases reference count of 'a' but 'b.ref' still references 'a'
del b  # Decreases reference count of 'b' but 'a.ref' still references 'b'

# Both 'a' and 'b' are unreachable but not deallocated due to the circular reference.
# The garbage collector will eventually detect and clean this up.
import gc
gc.collect()  # Manually trigger garbage collection
```

* **Memory Pools**
    * Python uses memory pools to manage small objects (objects less than 512 bytes).
    * For these objects, Python employs a custom memory allocator called pymalloc, which reduces overhead and fragmentation.



### Shallow vs Deep Copy

* **Shallow Copy** - Creates a new object but doesn't recursively copy data instead references to original objects

* **Deep Copy** - Creates a new object and recursively copy data from the original object, works as an independent duplicate data 

**When to Use Which?** <br>
* Shallow Copy: Use when the object is simple, or you don't need to modify nested objects.
* Deep Copy: Use when the object has nested, mutable objects, and you require full independence between copies.

### Generators
Generators are a special type of iterable in Python that allow you to yield values one at a time using the yield keyword. Unlike lists, which compute and store all elements in memory at once, generators produce values on demand, thus making them memory-efficient.

```python
# Generating squares of numbers using a list
squares = [x**2 for x in range(10**6)]  # Consumes significant memory
print(squares[:5])  # Access first 5 elements

# Generating squares of numbers using a generator
def generate_squares(n):
    for x in range(n):
        yield x**2

squares_gen = generate_squares(10**6)  # Memory efficient
for i, square in enumerate(squares_gen):
    if i < 5:  # Print the first 5 elements
        print(square)

```

### Yield vs Return
* **Yield:** is used in generator functions to provide a sequence of values over time. When yield is executed, it pauses the function, returns the current value and retains the state of the function. This allows the function to continue from the same point when called again, making it ideal for generating large or complex sequences efficiently.
* **Return:** on the other hand, is used to exit a function and return a final value. Once return is executed, the function is terminated immediately, and no state is retained. This is suitable for cases where a single result is needed from a function.



### List vs Tuple vs Set vs Dict

  |**List** | **Tuple** | **Set** | **Dictionary**
-- | -- | -- | -- | --
**Mutualable** | Yes | No | Yes | Yes
**Ordered** | No | No | Yes | No
**Memory management** | The   storage is allocated in a contiguous block of memory, and if the list grows   beyond the current capacity, a new, larger block is allocated, and the   existing data is copied over. | Fixed memory is   allocated so no need for resizing | Uses a hash table to   store the value | Uses a hash table to   store the value
**Memory usage** | High(cuz of resizing) | Low(cuz of fixed   size) | High(cuz of resizing) | High(cuz of resizing)
**Duplicates** | Yes | Yes | Not allowed | wrt to keys not   allowed

### Time complexity comparison

| Data Structure | Insertion | Deletion | Search |
| :-- | :-- | :-- | :-- |
| List (Array) | O(1)O(1) (end), O(n)O(n) (anywhere) | O(1)O(1) (end), O(n)O(n) (anywhere) | O(n)O(n) |
| Tuple | Not applicable | Not applicable | O(n)O(n) |
| Set | O(1)O(1) (avg.), O(n)O(n) (worst) | O(1)O(1) (avg.), O(n)O(n) (worst) | O(1)O(1) (avg.), O(n)O(n) (worst) |
| Dict | O(1)O(1) (avg.), O(n)O(n) (worst) | O(1)O(1) (avg.), O(n)O(n) (worst) | O(1)O(1) (avg.), O(n)O(n) (worst) |

### Time complexity comparison(Sort)

| Algorithm | Best Time | Average Time | Worst Time | Space Complexity |
| :-- | :-- | :-- | :-- | :-- |
| Bubble Sort | O(n)O(n) | O(n2)O(n^2) | O(n2)O(n^2) | O(1)O(1) |
| Selection Sort | O(n2)O(n^2) | O(n2)O(n^2) | O(n2)O(n^2) | O(1)O(1) |
| Insertion Sort | O(n)O(n) | O(n2)O(n^2) | O(n2)O(n^2) | O(1)O(1) |
| Merge Sort | O(nlog⁡n)O(n \log n) | O(nlog⁡n)O(n \log n) | O(nlog⁡n)O(n \log n) | O(n)O(n) |
| Quick Sort | O(nlog⁡n)O(n \log n) | O(nlog⁡n)O(n \log n) | O(n2)O(n^2) | O(log⁡n)O(\log n) |
| Heap Sort | O(nlog⁡n)O(n \log n) | O(nlog⁡n)O(n \log n) | O(nlog⁡n)O(n \log n) | O(1)O(1) |

### Time complexity comparison(Search)
| Algorithm | Best Time | Average Time | Worst Time | Space Complexity |
| :-- | :-- | :-- | :-- | :-- |
| Linear Search | O(1)O(1) | O(n)O(n) | O(n)O(n) | O(1)O(1) |
| Binary Search | O(1)O(1) | O(log⁡n)O(\log n) | O(log⁡n)O(\log n) | O(1)O(1) |
| Interpolation Search | O(1)O(1) | O(log⁡log⁡n)O(\log \log n) | O(n)O(n) | O(1)O(1) |


### Algorithms

* Insertion sort  
* Selection sort
* Merge sort
* Quick sort 
* Bubble sort

### Data Structures
* Linked List 
* Stack 
* Queue
* Heap
* Tree
* Graph 




