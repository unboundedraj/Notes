---
title: Data Structures and Algorithms
date: 2026-10-15
tags: [ascii, gk, sorting, bit operators, time complexity, space complexity, searching, dsa]
pinned: true
---

## **Ceil and Floor Functions in C++**

In C++, `ceil()` and `floor()` are mathematical functions available in the `<cmath>` header file.

### **1. ceil() Function**

- Returns the **smallest integer greater than or equal to** the given number.
- It rounds a number **upward**.

### **2. floor() Function**

- Returns the **largest integer less than or equal to** the given number.
- It rounds a number **downward**.

```cpp

#include <iostream>
#include <cmath>
using namespace std;

int main() {
    double x = 4.3;

    cout << "Ceil: " << ceil(x) << endl;
    cout << "Floor: " << floor(x) << endl;

    return 0;
}
//output
Ceil: 5
Floor: 4
```

## Approximate Range for numerical variables

In competitive programming, use:

- `int` for values up to around (10^9).
- `long long` for values up to around (10^18)

## ASCII Values

- **Uppercase letters (A - Z):** 65 to 90
  - 'A' = 65
  - 'Z' = 90
- **Lowercase letters (a - z):** 97 to 122
  - 'a' = 97
  - 'z' = 122
- **Note:** The gap between the uppercase and lowercase ranges (ASCII 91 to 96) contains symbols like `[`, `\`, `]`, `^`, `_`, and \`\`\`. The lowercase value of any letter is always exactly 32 greater than its uppercase counterpart (e.g., 'A' is 65, 'a' is 65 + 32 = 97).

---

> #Note that the newline "\\n" works faster than endl, because endl always causes a flush operation.  
> #8 bits = 1 byte  
> #Note that e is a scientific way to write 10 to the power something and it works in programming languages as well e.g.: 1e24 is (1 multiplied by 10 to the power 24)

> Use the below functions to find the minimum and maximum elements in vectors  
> Note that it returns the pointer and we are dereferencing it to find the actual value  
> The `min()` and `max()` functions work directly on two values.  
> You cannot directly write `min(v)` or `max(v)`.  
> Instead, use `min_element()` and `max_element()` from the `<algorithm>` library.
>
> ```
>     int mn = *min_element(v.begin(), v.end());
>     int mx = *max_element(v.begin(), v.end());
> //Both min_element() and max_element() take O(n) time, where n is the number of elements.
> ```

> ***In C++, the*** `std::ceil()` ***function rounds a number upward, returning the smallest integer value that is greater than or equal to the input. It is defined in the*** `<cmath>` ***header file.***

## Time Complexity

**Time Complexity** measures how the runtime of an algorithm scales as the input size (N) grows. It does not measure absolute seconds, as that depends on hardware; instead, it counts the total number of fundamental operations executed.

## Space Complexity

**Space Complexity** measures how the memory footprint of an algorithm scales with the input size. In problem-solving, this usually refers to **auxiliary space**—the temporary, extra memory your algorithm allocates (like hash maps, dynamic arrays, or the recursion call stack), excluding the memory needed to store the initial input.

**Big O Notation (O)** is the mathematical standard used to express these complexities. It strictly defines the **worst-case scenario** (the upper bound).

When calculating Big O, you drop constants and lower-order terms. For example, if an algorithm takes O(2N^2 + 50N + 5), it simplifies to O(N^2). As N approaches infinity, the constants and the 50N become statistically irrelevant; the N^2 term is the bottleneck that dictates system failure.

> **The Essential Big O Hierarchy (Fastest to Slowest):**
>
> - **O(1) Constant:** Execution time or space remains exactly the same regardless of input size.  
> *Examples:* Accessing an array by index, math formulas, pushing to a stack.
> - **O(log N) Logarithmic:** The algorithm repeatedly halves the search space. It is incredibly efficient, taking very few extra steps even if the dataset expands by millions.  
> *Examples:* Binary Search, finding an item in a balanced Binary Search Tree.
> - **O(N) Linear:** Execution scales at a 1:1 ratio with the input.  
> *Examples:* Iterating through a standard array with a single `for` loop, Two Pointers.
> - **O(N log N) Linearithmic:** The baseline for optimal comparison-based algorithms.  
> *Examples:* Standard library sorting (like C++ `std::sort` or Java `Arrays.sort()`), Merge Sort.
> - **O(N^2) Quadratic:** Every element interacts with every other element. Usually causes a "Time Limit Exceeded" (TLE) error on LeetCode for inputs larger than 10^4.  
> *Examples:* Double nested loops, Bubble Sort, Selection Sort.
> - **O(2^N) Exponential:** The runtime doubles with every single addition to the input.  
> *Examples:* Unoptimized branching recursion (like naive Fibonacci), generating all subsets of a set.

# **Recursion**

Recursion is a programming technique in which a function calls itself to solve a problem by breaking it into smaller subproblems. Each recursive call works towards a stopping condition, and the results can be combined to obtain the final solution.

- Base case defines when the recursion stops.
- Recursive case calls the function with modified input to approach the base case.

```cpp
#include <iostream>
using namespace std;

void printHello(int n) {

    // Base case
    if (n <= 0)
        return;

    cout << "Hello" << endl;

    // Recursive case
    printHello(n - 1);
}

int main() {
    printHello(5);
    return 0;
}
//Output
Hello
Hello
Hello
Hello
Hello
```

Each active function call typically has a stack frame that stores information such as its parameters and where execution resumes when it returns.

### **Applications of Recursion**

- Tree traversal and depth-first search.
- Divide-and-conquer algorithms such as binary search, merge sort, and quicksort.
- Backtracking problems such as generating permutations or solving N-Queens.

### **Limitations of Recursion**

- Function calls may introduce additional execution overhead.
- Deep recursion may consume significant stack memory.
- Excessive recursion depth or an incorrect base case may cause stack overflow.
- Complex recursive calls can be difficult to debug.

# Range based for loops in C++

Range-based loops provide an easier way to traverse containers like vectors, arrays, maps, etc., without using indices or iterators.

### 1. Without Reference (`&`)

```
for (int value : v) {
    cout << value << " ";
}
```

- A **copy** of each element is stored in `value`.
- Any modification affects only the copy, not the original vector.

```
for (int value : v) {
    value++;  // Original vector remains unchanged
}
```

### 2. With Reference (`&`)

```cpp
for (int &value : v) {
    value++;
}
```

- `value` becomes a reference to the actual element.
- Changes directly affect the original vector.
- No unnecessary copying takes place.

### 3. With Constant Reference

```cpp
for (const int &value : v) {
    cout << value << " ";
}
```

- Avoids copying.
- Does not allow modification of original elements.

**Quick comparison:**


| Syntax             | Meaning                |
| ------------------ | ---------------------- |
| `int value`        | Copy                   |
| `int &value`       | Reference (modifiable) |
| `const int &value` | Reference (read-only)  |


---

## Traversing maps in C++

A map stores elements as key-value pairs.

- `first` → Key
- `second` → Value

### 1. Range-Based Loop

```cpp
for (auto &itr : mp) {
    cout << itr.first << " " << itr.second;
}
```

- `auto` automatically determines the data type.
- `&` avoids copying and allows modification of values.
- `itr.first` accesses the key.
- `itr.second` accesses the value.

**Example:**

```cpp
for (auto &itr : mp) {
    itr.second++;  // Modifies original map
}
```

**Note:** Map keys are immutable, but values can be modified.

### 2. Accessing Pairs Using Iterators

When an iterator points to a pair, we can access its members using:

```
itr->first   // Key
itr->second  // Value
```

This is equivalent to:

```
(*itr).first
(*itr).second
```

**Example:**

```
for (auto itr = mp.begin(); itr != mp.end(); itr++) {
    cout << itr->first << " " << itr->second;

}
```

# Sorting Algorithms

---

## 1. Bubble Sort

Compares adjacent elements and swaps them if they are in the wrong order. Repeats until sorted. In each iteration the max element bubbles to the end of the array.

- Easy to understand, but slow for large arrays.
- Worst time: `O(n²)`

```cpp
void bubbleSort(vector<int>& a) {
    int n = a.size();

    for (int i = 0; i < n - 1; i++) {
        bool swapped = false;

        for (int j = 0; j < n - 1 - i; j++) {
            if (a[j] > a[j + 1]) {
                swap(a[j], a[j + 1]);
                swapped = true;
            }
        }

        if (!swapped) break;
    }
}
```

## 2. Selection Sort

Finds the smallest element and puts it at the beginning. Repeats for the remaining elements.

- Uses fewer swaps.
- Time: `O(n²)`

```cpp
void selectionSort(vector<int>& a) {
    int n = a.size();

    for (int i = 0; i < n - 1; i++) {
        int minIndex = i;

        for (int j = i + 1; j < n; j++) {
            if (a[j] < a[minIndex])
                minIndex = j;
        }

        swap(a[i], a[minIndex]);
    }
}
```

## 3. Insertion Sort

Takes one element at a time and inserts it into the correct position in the already-sorted part.

- Good for small or nearly sorted arrays.
- Worst time: `O(n²)`

```cpp
void insertionSort(vector<int>& a) {
    int n = a.size();

    for (int i = 1; i < n; i++) {
        int key = a[i];
        int j = i - 1;

        while (j >= 0 && a[j] > key) {
            a[j + 1] = a[j];
            j--;
        }

        a[j + 1] = key;
    }
}
```

## 4. Merge Sort

Divides the array into smaller parts, sorts them, and merges them back together.

- Reliable and efficient.
- Time: `O(n log n)`

```cpp
void merge(vector<int>& a, int l, int m, int r) {
    vector<int> temp;
    int i = l, j = m + 1;

    while (i <= m && j <= r) {
        if (a[i] <= a[j])
            temp.push_back(a[i++]);
        else
            temp.push_back(a[j++]);
    }

    while (i <= m) temp.push_back(a[i++]);
    while (j <= r) temp.push_back(a[j++]);

    for (int k = 0; k < temp.size(); k++)
        a[l + k] = temp[k];
}

void mergeSort(vector<int>& a, int l, int r) {
    if (l >= r) return;

    int m = l + (r - l) / 2;

    mergeSort(a, l, m);
    mergeSort(a, m + 1, r);
    merge(a, l, m, r);
}

// Call: mergeSort(a, 0, a.size() - 1);
```

## 5.Quick Sort

Picks a pivot, places smaller elements on one side and larger elements on the other, then sorts both sides.

- Usually very fast in practice.
- Worst time: `O(n²)`

```cpp
int partition(vector<int>& a, int low, int high) {
    int pivot = a[high];
    int i = low - 1;

    for (int j = low; j < high; j++) {
        if (a[j] <= pivot) {
            i++;
            swap(a[i], a[j]);
        }
    }

    swap(a[i + 1], a[high]);
    return i + 1;
}

void quickSort(vector<int>& a, int low, int high) {
    if (low >= high) return;

    int p = partition(a, low, high);

    quickSort(a, low, p - 1);
    quickSort(a, p + 1, high);
}

// Call: quickSort(a, 0, a.size() - 1);
```

# Searching Algorithms

---

## 1. Linear Search

Checks every element one by one from the start until the target is found or the array ends.

- Works on unsorted data, and is the simplest approach.
- Slow for large arrays.
- Worst time: `O(n)`, Space: `O(1)`

cpp

```cpp
int linearSearch(vector<int>& a, int key) {
    for (int i = 0; i < a.size(); i++) {
        if (a[i] == key) return i;
    }
    return -1;
}
```

## 2. Binary Search

Works on a **sorted** array. Compares the key with the middle element and discards the half that cannot contain it. Repeats on the remaining half.

- Extremely fast, and one of the most common interview topics.
- Use `l + (r - l) / 2` instead of `(l + r) / 2` to avoid integer overflow.
- Time: `O(log n)`, Space: `O(1)` (iterative)

cpp

```cpp
int binarySearch(vector<int>& a, int key) {
    int l = 0, r = a.size() - 1;

    while (l <= r) {
        int m = l + (r - l) / 2;

        if (a[m] == key) return m;
        else if (a[m] < key) l = m + 1;
        else r = m - 1;
    }

    return -1;
}
```

## 3. Fibonacci Search

Works on a **sorted** array. Similar to binary search, but it uses Fibonacci numbers to split the array into two unequal parts instead of two equal halves. It finds the smallest Fibonacci number greater than or equal to `n`, then uses the previous two Fibonacci numbers to decide which part to discard.

- Uses only addition and subtraction to compute indices (no division), which can help on hardware where division is costly.
- Accesses elements that are close together, which can be friendlier to the cache than binary search on very large arrays.
- Time: `O(log n)`, Space: `O(1)`

cpp

```cpp
int fibonacciSearch(vector<int>& a, int key) {
    int n = a.size();

    int fib2 = 0;             // (m-2)'th Fibonacci number
    int fib1 = 1;             // (m-1)'th Fibonacci number
    int fib = fib2 + fib1;    // m'th Fibonacci number

    // Find the smallest Fibonacci number >= n
    while (fib < n) {
        fib2 = fib1;
        fib1 = fib;
        fib = fib2 + fib1;
    }

    int offset = -1;          // eliminated range from the front

    while (fib > 1) {
        int i = min(offset + fib2, n - 1);

        if (a[i] < key) {
            // Move three Fibonacci numbers down, discard the left part
            fib = fib1;
            fib1 = fib2;
            fib2 = fib - fib1;
            offset = i;
        }
        else if (a[i] > key) {
            // Move two Fibonacci numbers down, discard the right part
            fib = fib2;
            fib1 = fib1 - fib2;
            fib2 = fib - fib1;
        }
        else return i;
    }

    // Compare the last remaining element
    if (fib1 && offset + 1 < n && a[offset + 1] == key)
        return offset + 1;

    return -1;
}
```

## 4. Breadth-First Search (BFS)

Graph/tree searching algorithm. Starts at a source node and explores all neighbours at the current level before moving to the next level, using a **queue**.

- Finds the shortest path in an unweighted graph.
- Time: `O(V + E)`, Space: `O(V)`

cpp

```cpp
void bfs(int start, vector<vector<int>>& adj) {
    vector<bool> visited(adj.size(), false);
    queue<int> q;

    visited[start] = true;
    q.push(start);

    while (!q.empty()) {
        int node = q.front();
        q.pop();

        cout << node << " ";

        for (int next : adj[node]) {
            if (!visited[next]) {
                visited[next] = true;
                q.push(next);
            }
        }
    }
}
```

## 5. Depth-First Search (DFS)

Graph/tree searching algorithm. Goes as deep as possible along one path before backtracking, using **recursion** (or an explicit stack).

- Useful for cycle detection, topological sort, connected components, and maze/path problems.
- Time: `O(V + E)`, Space: `O(V)`

cpp

```cpp
void dfs(int node, vector<vector<int>>& adj, vector<bool>& visited) {
    visited[node] = true;
    cout << node << " ";

    for (int next : adj[node]) {
        if (!visited[next])
            dfs(next, adj, visited);
    }
}

// Call: vector<bool> visited(n, false); dfs(0, adj, visited);
```

#### Quick Comparison


| Algorithm | Needs Sorted Data | Best   | Average    | Worst      |
| --------- | ----------------- | ------ | ---------- | ---------- |
| Linear    | No                | `O(1)` | `O(n)`     | `O(n)`     |
| Binary    | Yes               | `O(1)` | `O(log n)` | `O(log n)` |
| Fibonacci | Yes               | `O(1)` | `O(log n)` | `O(log n)` |
| BFS / DFS | No (graph)        | `O(1)` | `O(V + E)` | `O(V +`    |


# Arrays in C++

An array in C++ is a fixed-size sequence container that stores elements of the same type in contiguous memory locations. You can use either raw C-style arrays or the safer `std::array` from the `<array>` header.

```cpp
#include <iostream>
#include <array>
using namespace std;

int main() {
    // 1. C-style array
    int arr[4] = {10, 20, 30, 40};

    // 2. std::array (STL)
    array<int, 4> stlArr = {10, 20, 30, 40};

    // Zero-initialized array
    int zeros[5] = {0}; 

    cout << stlArr[2] << " " << arr[0]; // Output: 30 10
    return 0;
}
```

### Common Array Operations

- **Access (**`arr[i]` **/** `at(i)`**):** O(1)
- **Traversal:** O(N)
- **Sorting (**`sort(arr, arr + n)` **or** `sort(stlArr.begin(), stlArr.end())`**):** O(N log N)
- **Fill (**`stlArr.fill(val)`**):** O(N)

# **Vectors in C++**

---

A vector in C++ is a dynamic sequence container provided by the Standard Template Library (STL).

### **Using Initializer List**

We can initialize a vector with the list of values enclosed in **curly braces {}** known as [**initializer list**](https://www.geeksforgeeks.org/cpp/std-initializer_list-in-cpp-11/).

```
vector<type> v = {val1, val2, val3, ...};
```

### **One by One Initialization**

Vector can be initialized by pushing value one by one. In this method, an empty vector is created, and elements are added to it one by one using the [**vector::push\_back()**](https://www.geeksforgeeks.org/cpp/vector-push-back-cpp-stl/) method

```
v.push_back(val);
```

### **With a Single Value**

We can initialize all the elements of the vector to a single value. We create a vector of a specified size and initialize all elements to the same value using vector constructor.

```
vector<type> v(n, val);
```

**Where:**  
n -&gt; Size of vector  
val -&gt; Value assigned to all elements

### **From Another Vector**

We can also initialize a newly created vector from an already created vector if they are of same type.

```
vector<type> v2(v1.begin(), v1.end());
```

### **From Any STL Container**

Vectors are flexible containers that can be initialized by any other already existing containers such as set, multiset, map, etc. if they are of same type.

```
vector<type> v(first, last);
```

---

**A list of popular vector functions can be found in the table below.**


| **Function**                                                           | **Description**                                                  | Example                     | Importance |     |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------- | --------------------------- | ---------- | --- |
| [back()](https://www.w3schools.com/cpp/ref_vector_back.asp)            | Returns the last element of a vector                             | int b = vec.back();         |            |     |
| [at()](https://www.w3schools.com/cpp/ref_string_at.asp)                | Returns the character at a specified index, with bounds checking |                             |            |     |
| [clear()](https://www.w3schools.com/cpp/ref_vector_clear.asp)          | Removes all of the contents of a vector                          | vec.clear();                |            |     |
| [front()](https://www.w3schools.com/cpp/ref_vector_front.asp)          | Returns the first element of a vector                            | int f = vec.front();        |            |     |
| [push\_back()](https://www.w3schools.com/cpp/ref_vector_push_back.asp) | Adds an element to the end of a vector                           | vec.push\_back(10);         | \*\*\*     |     |
| [pop\_back()](https://www.w3schools.com/cpp/ref_vector_pop_back.asp)   | Removes the last element of a vector                             | vec.pop\_back();            | \*         |     |
| [swap()](https://www.w3schools.com/cpp/ref_vector_swap.asp)            | Swaps the contents of one vector with another                    | vec1.swap(vec2);            | \*         |     |
| size()                                                                 | Returns the number of elements currently in the vector.          | int s = vec.size();         | \*\*\*     |     |
| empty()                                                                | Checks whether the vector is empty (returns `true` or `false`).  | bool isEmpty = vec.empty(); |            |     |


> The v.begin() functions points to the first element of the vector whereas the v.end() points to the location after the last elements of the vector

# Maps in C++

---

A map stores elements in "**key/value**" pairs.

Elements in a map are:  
Accessible by keys (not index), and each key is unique.  
Automatically sorted in ascending order by their keys.  
Maps store the pair of values in the sorted order on account of the first value however memory allocation is not sequential

```cpp
//SYNTAX:
map<key's data type, value's data type>map name;
//typically you traverse in a map like this:
for (auto &itr : mp) {
    // ...
}
//but to traverse in the reverse order decreasing order of keys you may declare your map like 
map<int, int, greater<int>> mp;
//and then use the same range based loop
for (auto &itr : mp) {
    // ...
}
```

> When accessing elements using the **\[\] operator**, if the key does not already exist, it is inserted into the map with a default-constructed value. For primitive types like int, this default construction results in zero initialization. Therefore, if you access **map\[key\]** for a non-existent key, the map will create a new entry with that key and a value of 0. If the key exists, the current value will be returned.

**A list of popular map functions can be found in the table below.**


| Function                                                            | Description                                                                                                                             | Example                                          | Importance |     |
| ------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------ | ---------- | --- |
| [map::insert()](https://www.geeksforgeeks.org/map-insert-in-c-stl/) | Insert elements with a particular key in the map container –&gt; O(log n)                                                               | Map.insert({key,value})                          |            |     |
| erase()                                                             | Removes elements by key, by iterator, or a range of iterators.                                                                          | myMap.erase("apple");                            |            |     |
| swap()                                                              | Swaps the contents of this map with another map.                                                                                        | myMap.swap(otherMap);                            |            |     |
| size()                                                              | Returns the number of key-value pairs currently in the map.                                                                             | int s = myMap.size();                            |            |     |
| lower\_bound()                                                      | Returns an iterator to the first element whose key is *not less than* (&gt;=) the given key.                                            | auto it = myMap.lower\_bound(10);                |            |     |
| upper\_bound()                                                      | Returns an iterator to the first element whose key is *strictly greater than* (&gt;) the given key.                                     | auto it = myMap.upper\_bound(10);                |            |     |
| find()                                                              | Returns an iterator pointing to the key-value pair, or `map::end` if the key is not found.                                              | auto it = myMap.find("apple");                   |            |     |
| count()                                                             | Returns the number of elements matching the specific key. For standard maps/sets, it only returns `1` (exists) or `0` (does not exist). | if (myMap.count("apple")) { /\* key exists \*/ } | \*\*\*     |     |
| [map::clear()](https://www.geeksforgeeks.org/mapclear-c-stl/)       | Removes all the elements from the map.                                                                                                  |                                                  |            |     |
|                                                                     |                                                                                                                                         |                                                  |            |     |


## Unordered Map

An `std::unordered_map` in C++ is an associative container from the Standard Template Library (STL) that stores data in key-value pairs. It is implemented internally using a hash table.

> **Time Complexity:** It offers an average-case time complexity of O(1) for insertions, deletions, and lookups. This makes it significantly faster than a standard `std::map` (which takes O(log N) time) for large datasets.

# Sets in C++

---

A `std::set` in C++ is an associative container that stores unique elements in a specifically sorted order (ascending by default). It is implemented internally as a balanced binary search tree (typically a Red-Black Tree), which means its core operations—insertion, deletion, and search execute in O(log N) time.

```
std::set<int> numbers;
```


| Function       | Description                                                                                                           | Example                           | Importance |     |
| -------------- | --------------------------------------------------------------------------------------------------------------------- | --------------------------------- | ---------- | --- |
| insert()       | Adds a new element to the set and automatically sorts it.                                                             | mySet.insert(15);                 |            |     |
| erase()        | Removes a specific element by value or via an iterator.                                                               | mySet.erase(15);                  |            |     |
| find()         | Returns an iterator to the element if found, or `set::end` if not.                                                    | auto it = mySet.find(10);         |            |     |
| count()        | Returns 1 if the element exists in the set, and 0 if it does not.                                                     | if (mySet.count(10)) { }          | \*\*       |     |
| size()         | Returns the total number of elements currently in the set                                                             | int s = mySet.size();             |            |     |
| empty()        | Checks whether the set is empty (returns `true` or `false`).                                                          | bool isEmpty = mySet.empty();     |            |     |
| clear()        | Removes all elements from the set.                                                                                    | mySet.clear();                    |            |     |
| lower\_bound() | Returns an iterator to the first element strictly greater than the given value.                                       | auto it = mySet.lower\_bound(10); |            |     |
| upper\_bound() | returns the same element's index if it exists in the array otherwise it returns the index of the next greater element | auto it = mySet.upper\_bound(10); |            |     |


# Strings in C++

---

**The** `<string>` **library has many functions that allow you to perform tasks on strings.**


| **Function**                                                    | **Description**                                                                                       | **Example**                      | Importance |     |
| --------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | -------------------------------- | ---------- | --- |
| append()                                                        | Adds characters or another string to the end of the current string                                    | str.append("!");                 |            |     |
| [at()](https://www.w3schools.com/cpp/ref_string_at.asp)         | Returns the character at a specified index, with bounds checking                                      |                                  |            |     |
| [length()](https://www.w3schools.com/cpp/ref_string_length.asp) | Returns the number of characters in the string                                                        |                                  |            |     |
| push\_back()                                                    | Adds a single character to the end of the string                                                      |                                  |            |     |
| pop\_back()                                                     | Removes the last character from the string                                                            |                                  |            |     |
| [size()](https://www.w3schools.com/cpp/ref_string_size.asp)     | Alias of [length()](https://www.w3schools.com/cpp/ref_string_length.asp); returns the string's length |                                  |            |     |
| substr()                                                        | Returns a portion of the string, starting at a given index and length                                 |                                  |            |     |
| swap()                                                          | Exchanges the contents of two strings                                                                 |                                  |            |     |
| reverse()                                                       | The standard way to reverse data structures in C++ is by using `std::reverse()`                       | reverse(str.begin(), str.end()); |            |     |


# Stack in C++

---

A Stack is a linear data structure that strictly follows the **Last-In, First-Out (LIFO)** principle. The last element added to the stack is always the first one to be removed.

**Time &amp; Space Complexity:**

- **Push (Insert):** O(1)
- **Pop (Remove):** O(1)
- **Peek / Top (Access):** O(1)
  
  | Function | Description                                                        | Example                              | Importance |     |
  | -------- | ------------------------------------------------------------------ | ------------------------------------ | ---------- | --- |
  | push()   | Pushes an element onto the stack represented by this deque.        | stack.push(10);                      |            |     |
  | pop()    | Removes the top element. **Note: It does not return the element.** | st.pop();                            |            |     |
  | top()    | Returns a reference to the top element without removing it.        | int val = [st.top](http://st.top)(); |            |     |
  | empty()  | Checks if the stack is empty (returns `true` or `false`).          | bool isEmpty = st.empty();           |            |     |
  | size()   | Returns the number of elements in the stack.                       | int s = st.size();                   |            |     |
  

> The `toupper()` and `tolower()` functions are standard library functions in C++ (found in the `<cctype>` header file) used to convert individual alphabet characters between uppercase and lowercase ASCII values. Both functions take an `int` representation of a character and return its converted ASCII value—or the original character unchanged if it is already in the target case, a digit, or a special symbol. You can easily use them inside a range-based loop to transform entire strings, as demonstrated below:
>
> ```cpp
> #include <iostream>
> #include <string>
> #include <cctype>
> using namespace std;
>
> int main() {
>     string text = "GeeksforGeeks 123!";
>
>     for (char &c : text) {
>         c = toupper(c); // Converts alphabetical characters to uppercase
>     }
>     cout << "Uppercase: " << text << endl;
>
>     for (char &c : text) {
>         c = tolower(c); // Converts alphabetical characters to lowercase
>     }
>     cout << "Lowercase: " << text << endl;
>
>     return 0;
> }
> ```

# Linked Lists

### What is a Linked List?

A Linked List is a linear data structure in which elements, called nodes, are stored at non-contiguous memory locations.

Each node consists of:

1. Data: Stores the actual value.
2. Pointer: Stores the address of the next node.

Example:

```
10 → 20 → 30 → 40 → NULL
```

### What is a Node in a Linked List?

A node is an individual element of a linked list that contains data and pointer(s) to other nodes.

### What is the Head of a Linked List?

Head is a pointer that stores the address of the first node of a linked list.

### What is the Tail of a Linked List?

Tail is the last node of a linked list. In a singly linked list, its `next` pointer contains `NULL`.

### Why is Linked List called a dynamic data structure?

Because memory is allocated dynamically at runtime, and nodes can be inserted or deleted without requiring a fixed size.

### How is a Linked List different from an Array?


| Array                            | Linked List                             |
| -------------------------------- | --------------------------------------- |
| Contiguous memory allocation     | Non-contiguous memory allocation        |
| Fixed size in basic arrays       | Dynamic size                            |
| Random access O(1)               | Sequential access O(n)                  |
| Insertion/deletion can take O(n) | O(1) if relevant node/position is known |
| No pointer overhead              | Extra memory for pointers               |


### What are the advantages of Linked Lists?

- Dynamic memory allocation.
- Easy insertion and deletion when the relevant position is known.
- Does not require contiguous memory.
- Useful for implementing stacks, queues and other data structures.

### What are the disadvantages of Linked Lists?

- No direct/random access.
- Extra memory required for pointers.
- Traversal is slower than array indexing.
- Pointer manipulation can be complex.

### What are the different types of Linked Lists?

There are four major types:

1. Singly Linked List.
2. Doubly Linked List.
3. Circular Singly Linked List.
4. Circular Doubly Linked List.

### What is a Singly Linked List?

A Singly Linked List is a linked list in which every node contains data and a pointer to the next node.

```
10 → 20 → 30 → NULL
```

Each node can move only in the forward direction.

### What is a Doubly Linked List?

A Doubly Linked List is a linked list in which every node contains three parts:

- Data.
- Pointer to the previous node (`prev`).
- Pointer to the next node (`next`).

```
NULL ← 10 ⇄ 20 ⇄ 30 → NULL
```

### What is a Circular Singly Linked List?

It is a linked list in which the last node points back to the first node instead of pointing to `NULL`.

```
10 → 20 → 30
↑         ↓
└─────────┘
```

### What is a Circular Doubly Linked List?

It is a doubly linked list in which:

- Last node's `next` points to the first node.
- First node's `prev` points to the last node.

It supports circular traversal in both directions.

### How do we create a Node in C++?

We can create a node using a `struct` or `class`.

```
#include <bits/stdc++.h>
using namespace std;

struct Node {
    int data;
    Node* next;

    Node(int val) {
        data = val;
        next = nullptr;
    }
};
```

### What is the use of the `new` keyword?

The `new` keyword dynamically allocates memory at runtime.

Example:

```
Node* head = new Node(10);
```

It creates a node containing 10 and stores its address in `head`

### What is the difference between `.` and `->` operators?

- `.` is used to access members through an object.
- `->` is used to access members through a pointer.

Example:

```sql
Node obj(10);
cout << obj.data;

Node* ptr = new Node(20);
cout << ptr->data;
```

### What is the difference between `NULL` and `nullptr`?

Both represent a null pointer, but `nullptr` is the modern C++ keyword and is type-safe.

Prefer `nullptr` in modern C++.

### How do we traverse and print a Linked List in C++?

```
void printList(Node* head) {
    Node* temp = head;

    while (temp != nullptr) {
        cout << temp->data << " ";
        temp = temp->next;
    }
}
```

### Why do we use a temporary pointer during traversal?

We use a temporary pointer so that the original head pointer remains unchanged.

### What is the time and space complexity of traversal?

- Time Complexity: O(n).
- Auxiliary Space Complexity: O(1).

### What are the different ways to insert a node in a Singly Linked List?

There are three common ways:

1. Insertion at the beginning.
2. Insertion at the end.
3. Insertion at a given position.

### How do we insert a node at the beginning of a Linked List?

Create a new node, point its `next` to the current head, and update head to the new node.

```
Node* insertAtHead(Node* head, int val) {
    Node* newNode = new Node(val);

    newNode->next = head;
    head = newNode;

    return head;
}
```

Time Complexity: O(1).

### How do we insert a node at the end of a Linked List?

Traverse until the last node and connect its `next` pointer to the new node.

```cpp
Node* insertAtTail(Node* head, int val) {
    Node* newNode = new Node(val);

    if (head == nullptr)
        return newNode;

    Node* temp = head;

    while (temp->next != nullptr) {
        temp = temp->next;
    }

    temp->next = newNode;

    return head;
}
```

Time Complexity: O(n) without a tail pointer.

### How do we insert a node at a given position?

Assuming positions are 1-based:

```cpp
Node* insertAtPosition(Node* head, int pos, int val) {
    if (pos < 1) return head;

    if (pos == 1)
        return insertAtHead(head, val);

    Node* temp = head;

    for (int i = 1; temp != nullptr && i < pos - 1; i++) {
        temp = temp->next;
    }

    if (temp == nullptr)
        return head;

    Node* newNode = new Node(val);
    newNode->next = temp->next;
    temp->next = newNode;

    return head;
}
```

Time Complexity: O(n).

### How do we delete the first node of a Linked List?

```cpp
Node* deleteHead(Node* head) {
    if (head == nullptr)
        return nullptr;

    Node* temp = head;
    head = head->next;

    delete temp;

    return head;
}
```

Time Complexity: O(1).

### How do we delete the last node of a Linked List?

```cpp
Node* deleteTail(Node* head) {
    if (head == nullptr || head->next == nullptr) {
        delete head;
        return nullptr;
    }

    Node* temp = head;

    while (temp->next->next != nullptr) {
        temp = temp->next;
    }

    delete temp->next;
    temp->next = nullptr;

    return head;
}
```

Time Complexity: O(n).

### How do we delete a node at a given position?

Assuming positions are 1-based:

```cpp
Node* deleteAtPosition(Node* head, int pos) {
    if (head == nullptr || pos < 1)
        return head;

    if (pos == 1)
        return deleteHead(head);

    Node* temp = head;

    for (int i = 1; temp != nullptr && i < pos - 1; i++) {
        temp = temp->next;
    }

    if (temp == nullptr || temp->next == nullptr)
        return head;

    Node* toDelete = temp->next;

    temp->next = toDelete->next;

    delete toDelete;

    return head;
}
```

Time Complexity: O(n).

### Why do we use the `delete` keyword?

The `delete` keyword releases dynamically allocated memory and prevents memory leaks.

### How do we reverse a Linked List using an iterative approach?

```cpp
Node* reverseList(Node* head) {
    Node* prev = nullptr;
    Node* curr = head;

    while (curr != nullptr) {
        Node* nextNode = curr->next;

        curr->next = prev;

        prev = curr;
        curr = nextNode;
    }

    return prev;
}
```

Example:

```
Before: 10 → 20 → 30 → NULL

After:  30 → 20 → 10 → NULL
```

Time Complexity: O(n).

Space Complexity: O(1).

### How can we find the middle node of a Linked List?

We use the Slow and Fast Pointer approach, also called the Tortoise and Hare algorithm.

- Slow pointer moves one step at a time.
- Fast pointer moves two steps at a time.

When the fast pointer reaches the end, the slow pointer reaches the middle.

### Write the C++ code to find the middle node of a Linked List.

```cpp
Node* middleNode(Node* head) {
    Node* slow = head;
    Node* fast = head;

    while (fast != nullptr && fast->next != nullptr) {
        slow = slow->next;
        fast = fast->next->next;
    }

    return slow;
}
```

Time Complexity: O(n).

Space Complexity: O(1).

### What happens when a Linked List contains an even number of nodes?

This implementation returns the second middle node.

Example:

```
10 → 20 → 30 → 40

Middle = 30
```

### What is a Cycle in a Linked List?

A cycle exists when a node points back to a previously visited node instead of pointing to `NULL`.

Example:

```
10 → 20 → 30 → 40
     ↑         ↓
     └─────────┘
```

### How can we detect a cycle in a Linked List?

We use Floyd's Cycle Detection Algorithm.

It uses two pointers:

- Slow pointer moves one step.
- Fast pointer moves two steps.

If both pointers meet, a cycle exists.

### Write the C++ code to detect a cycle in a Linked List.

```
bool hasCycle(Node* head) {
    Node* slow = head;
    Node* fast = head;

    while (fast != nullptr && fast->next != nullptr) {
        slow = slow->next;
        fast = fast->next->next;

        if (slow == fast)
            return true;
    }

    return false;
}
```

Time Complexity: O(n).

Space Complexity: O(1).

### What are the most important Linked List problems to practise for interviews?


| No. | Problem                          | Main concept           |
| --- | -------------------------------- | ---------------------- |
| 1   | Reverse Linked List              | Three pointers         |
| 2   | Middle of Linked List            | Slow/Fast pointers     |
| 3   | Detect Cycle                     | Floyd's algorithm      |
| 4   | Find Starting Point of Cycle     | Slow/Fast pointers     |
| 5   | Remove Nth Node From End         | Two pointers           |
| 6   | Palindrome Linked List           | Reverse second half    |
| 7   | Merge Two Sorted Lists           | Two pointers           |
| 8   | Intersection of Two Lists        | Pointer switching      |
| 9   | Add Two Numbers                  | Carry handling         |
| 10  | Sort List                        | Merge Sort             |
| 11  | Reverse Nodes in K-Group         | Pointer manipulation   |
| 12  | Flatten a Multilevel Linked List | Recursion and pointers |


# Trees in C++

A tree is a hierarchical, non-linear data structure consisting of nodes connected by edges, starting from a **root** node. In a **Binary Search Tree (BST)**, left children hold smaller values and right children hold larger values.

```cpp
#include <iostream>
#include <queue>
using namespace std;

struct Node {
    int data;
    Node* left;
    Node* right;

    Node(int val) : data(val), left(nullptr), right(nullptr) {}
};

// Inorder Traversal (Left -> Root -> Right) - O(N)
void inorder(Node* root) {
    if (!root) return;
    inorder(root->left);
    cout << root->data << " ";
    inorder(root->right);
}

// Level Order Traversal (BFS) - O(N)
void levelOrder(Node* root) {
    if (!root) return;
    queue<Node*> q;
    q.push(root);
    while (!q.empty()) {
        Node* curr = q.front();
        q.pop();
        cout << curr->data << " ";
        if (curr->left) q.push(curr->left);
        if (curr->right) q.push(curr->right);
    }
}

int main() {
    Node* root = new Node(10);
    root->left = new Node(5);
    root->right = new Node(15);

    inorder(root); // Output: 5 10 15
    return 0;
}
```

### Tree Time Complexities

- **BST Search / Insert / Delete:** O(log N) average (balanced), O(N) worst-case (skewed)

# Graphs in C++

A graph is a collection of **vertices (nodes)** V and **edges** E connecting pairs of vertices. In competitive programming and interviews, graphs are most commonly represented using an **Adjacency List** (`vector<vector<int>>`).

```cpp
#include <iostream>
#include <vector>
#include <queue>
using namespace std;

// Depth-First Search (DFS) - O(V + E)
void dfs(int node, vector<vector<int>>& adj, vector<bool>& visited) {
    visited[node] = true;
    cout << node << " ";
    for (int neighbor : adj[node]) {
        if (!visited[neighbor]) {
            dfs(neighbor, adj, visited);
        }
    }
}

// Breadth-First Search (BFS) - O(V + E)
void bfs(int start, vector<vector<int>>& adj, int V) {
    vector<bool> visited(V, false);
    queue<int> q;
    visited[start] = true;
    q.push(start);

    while (!q.empty()) {
        int node = q.front();
        q.pop();
        cout << node << " ";
        for (int neighbor : adj[node]) {
            if (!visited[neighbor]) {
                visited[neighbor] = true;
                q.push(neighbor);
            }
        }
    }
}

int main() {
    int V = 4;
    vector<vector<int>> adj(V);

    // Adding undirected edges
    auto addEdge = [&](int u, int v) {
        adj[u].push_back(v);
        adj[v].push_back(u);
    };

    addEdge(0, 1);
    addEdge(0, 2);
    addEdge(1, 3);

    bfs(0, adj, V); // Output: 0 1 2 3
    return 0;
}
```

### Graph Complexity Summary

- **Adjacency List Space:** O(V + E)
- **Adjacency Matrix Space:** O(V^2)
- **BFS / DFS Traversal Time:** O(V + E)
- **Dijkstra’s Shortest Path (Min-Heap):** O((V + E) log V)

## Bitwise AND (`&`)

Bitwise AND (`&`) in C++ compares the corresponding bits of two integers and returns `1` only when both bits are `1`; otherwise, it returns `0`. It is commonly used in DSA for checking bits, clearing bits, identifying common set bits, and working with bit masks.


| Property                      | Description                                                                                     |     |
| ----------------------------- | ----------------------------------------------------------------------------------------------- | --- |
| AND with zero                 | `a & 0 = 0` — The result is always `0`.                                                         |     |
| AND with itself               | `a & a = a` — The number remains unchanged.                                                     |     |
| AND with all ones             | `a & -1 = a` — For standard C++ integer types, `-1` has all bits set to `1`.                    |     |
| Commutative                   | `a & b = b & a` — Operand order does not matter.                                                |     |
| Associative                   | `(a & b) & c = a & (b & c)` — Grouping does not matter.                                         |     |
| Check a bit                   | `a & (1 << k)` — Checks whether the (k)-th bit is set; a nonzero result means it is set.        |     |
| Clear the rightmost set bit   | `a & (a - 1)` — Changes the rightmost `1` bit to `0`.                                           |     |
| Isolate the rightmost set bit | `a & -a` — Keeps only the rightmost set bit for ordinary integer values where negation is safe. |     |
| Check power of two            | `a > 0 && (a & (a - 1)) == 0` — True when `a` is a power of two.                                |     |


## Bitwise OR (`|`)

Bitwise OR (`|`) in C++ compares the corresponding bits of two integers and returns `1` when at least one bit is `1`; it returns `0` only when both bits are `0`. It is commonly used in DSA to set bits, combine bit masks, and enable specific flags.


| Property         | Description                                                                 |     |
| ---------------- | --------------------------------------------------------------------------- | --- |
| OR with zero     | `a | 0 = a` — The number remains unchanged.                                 |     |
| OR with itself   | `a | a = a` — The number remains unchanged.                                 |     |
| OR with all ones | `a | -1 = -1` — For standard C++ integer types, all result bits become `1`. |     |
| Commutative      | `a | b = b | a` — Operand order does not matter.                            |     |
| Associative      | `(a | b) | c = a | (b | c)` — Grouping does not matter.                     |     |
| Set a bit        | `a | (1 << k)` — Sets the (k)-th bit to `1`, leaving other bits unchanged.  |     |
| Combine set bits | `a | b` — Combines the set bits of both numbers.                            |     |
| Idempotent       | `a | a = a` — Repeating the same OR operation does not change the result.   |     |


## XOR(^) operator

XOR (`^`) in C++ is a bitwise operator that compares corresponding bits of two integers and returns `1` if the bits are different and `0` if they are the same. It is commonly used in bit manipulation and DSA problems because of its cancellation properties, which help find unique or missing numbers efficiently.


| Property              | Description                                                                                                      |     |
| --------------------- | ---------------------------------------------------------------------------------------------------------------- | --- |
| XOR with zero         | `a ^ 0 = a` — XOR with `0` leaves the number unchanged.                                                          |     |
| XOR with itself       | `a ^ a = 0` — A number XORed with itself becomes `0`.                                                            |     |
| Commutative           | `a ^ b = b ^ a` — The order of operands does not matter.                                                         |     |
| Associative           | `(a ^ b) ^ c = a ^ (b ^ c)` — Grouping does not matter.                                                          |     |
| Cancellation          | `a ^ b ^ a = b` — Identical pairs cancel each other.                                                             |     |
| Even/odd occurrences  | An even number of occurrences of a value cancel to `0`; an odd number leave one occurrence.                      |     |
| Bit toggling          | XOR with a bit mask flips bits where the mask has `1` and leaves bits where it has `0` unchanged.                |     |
| Find a unique number  | XOR all array elements when every number appears twice except one; duplicates cancel, leaving the unique number. |     |
| Find a missing number | XOR the expected numbers and array elements; matching values cancel, leaving the missing number.                 |     |
| Swap two numbers      | XOR can swap two integers without a temporary variable, though `std::swap()` is generally clearer and safer.     |     |


# Standard Template Library

---

Here's a table that might come in very handy to understand the syntax and complexities of common functions that are associated with different data structures and might just be what you need:


| Function                    | Description                                                           | Data Structure &amp; Time Complexity                                                             | Example &amp; Output                                                                                          |
| --------------------------- | --------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------- |
| isdigit()                   | Returns true if the passed character is a digit                       | `string` (Time Complexity = O(1) for single char check, or O(N) if used in a loop over a string) | `string s = "a1b";`<br>`cout << isdigit(s[1]);`<br>`Output: 1`                                                |
| std::find                   | Finds first occurrence of a value in a range                          | string **(Time Complexity = O(N))**                                                              | `string s="hello"; cout<<(find(s.begin(),s.end(),'l')-s.begin());` Output: 2                                  |
| std::find                   | Finds first occurrence of a value in a range                          | array **(Time Complexity = O(N))**                                                               | `array<int,3> a={1,2,3}; cout<<(find(a.begin(),a.end(),3)-a.begin());` Output: 2                              |
| std::find                   | Finds first occurrence of a value in a range                          | vector **(Time Complexity = O(N))**                                                              | `vector<int> v={1,2,3,2}; cout<<(find(v.begin(),v.end(),2)!=v.end()?"Found":"Not Found");` Output: Found      |
| find() member               | Iterator to a key, or end() if missing                                | map **(Time Complexity = O(log N))**                                                             | `map<int,int> mp; mp[5]=10; cout<<(mp.find(5)!=mp.end()?"Found":"Missing");` Output: Found                    |
| find() member               | Iterator to a key, or end() if missing                                | unordered\_map **(Time Complexity = O(1) average)**                                              | `unordered_map<int,int> um={{3,30}}; cout<<um.find(3)->second;` Output: 30                                    |
| find() member               | Iterator to a key, or end() if missing                                | set **(Time Complexity = O(log N))**                                                             | `set<int> s={1,2}; cout<<(s.find(2)!=s.end()?"Found":"Missing");` Output: Found                               |
| std::count                  | Counts occurrences of a value in a range                              | string **(Time Complexity = O(N))**                                                              | `string s="banana"; cout<<count(s.begin(),s.end(),'a');` Output: 3                                            |
| std::count                  | Counts occurrences of a value in a range                              | array **(Time Complexity = O(N))**                                                               | `array<int,4> a={1,1,2,1}; cout<<count(a.begin(),a.end(),1);` Output: 3                                       |
| std::count                  | Counts occurrences of a value in a range                              | vector **(Time Complexity = O(N))**                                                              | `vector<int> v={1,2,2,3,2}; cout<<count(v.begin(),v.end(),2);` Output: 3                                      |
| count() member              | Returns number of elements matching a key (0 or 1)                    | map **(Time Complexity = O(log N))**                                                             | `map<int,int> mp={{1,10}}; cout<<mp.count(1);` Output: 1                                                      |
| count() member              | Returns number of elements matching a key (0 or 1)                    | unordered\_map **(Time Complexity = O(1) average)**                                              | `unordered_map<int,int> um={{1,10}}; cout<<um.count(1);` Output: 1                                            |
| count() member              | Returns number of elements matching a key (0 or 1)                    | set **(Time Complexity = O(log N))**                                                             | `set<int> s={1,2,3}; cout<<s.count(2);` Output: 1                                                             |
| std::binary\_search         | Checks if a value exists in a sorted range (returns bool)             | string **(Time Complexity = O(log N))**                                                          | `string s="abcxyz"; cout<<binary_search(s.begin(),s.end(),'c');` Output: 1                                    |
| std::binary\_search         | Checks if a value exists in a sorted range (returns bool)             | array **(Time Complexity = O(log N))**                                                           | `array<int,4> a={1,3,5,7}; cout<<binary_search(a.begin(),a.end(),4);` Output: 0                               |
| std::binary\_search         | Checks if a value exists in a sorted range (returns bool)             | vector **(Time Complexity = O(log N))**                                                          | `vector<int> v={1,3,5,7}; cout<<(binary_search(v.begin(),v.end(),5)?"Yes":"No");` Output: Yes                 |
| std::lower\_bound           | Iterator to first element greater than or equal to the value          | string **(Time Complexity = O(log N))**                                                          | `string s="acegik"; cout<<*lower_bound(s.begin(),s.end(),'d');` Output: e                                     |
| std::lower\_bound           | Iterator to first element greater than or equal to the value          | array **(Time Complexity = O(log N))**                                                           | `array<int,4> a={1,3,5,7}; cout<<*lower_bound(a.begin(),a.end(),3);` Output: 3                                |
| std::lower\_bound           | Iterator to first element greater than or equal to the value          | vector **(Time Complexity = O(log N))**                                                          | `vector<int> v={1,3,5,7}; cout<<*lower_bound(v.begin(),v.end(),4);` Output: 5                                 |
| lower\_bound() member       | Iterator to first element with key greater than or equal to key       | map **(Time Complexity = O(log N))**                                                             | `map<int,string> mp={{1,"a"},{5,"b"}}; cout<<mp.lower_bound(3)->second;` Output: b                            |
| lower\_bound() member       | Iterator to first element greater than or equal to key                | set **(Time Complexity = O(log N))**                                                             | `set<int> s={1,3,5,7}; cout<<*s.lower_bound(4);` Output: 5                                                    |
| std::upper\_bound           | Iterator to first element strictly greater than the value             | string **(Time Complexity = O(log N))**                                                          | `string s="acegik"; cout<<*upper_bound(s.begin(),s.end(),'e');` Output: g                                     |
| std::upper\_bound           | Iterator to first element strictly greater than the value             | array **(Time Complexity = O(log N))**                                                           | `array<int,4> a={1,3,5,7}; cout<<*upper_bound(a.begin(),a.end(),1);` Output: 3                                |
| std::upper\_bound           | Iterator to first element strictly greater than the value             | vector **(Time Complexity = O(log N))**                                                          | `vector<int> v={1,3,5,7}; cout<<*upper_bound(v.begin(),v.end(),5);` Output: 7                                 |
| upper\_bound() member       | Iterator to first element with key strictly greater than key          | map **(Time Complexity = O(log N))**                                                             | `map<int,string> mp={{1,"a"},{5,"b"}}; cout<<mp.upper_bound(1)->second;` Output: b                            |
| upper\_bound() member       | Iterator to first element strictly greater than key                   | set **(Time Complexity = O(log N))**                                                             | `set<int> s={1,3,5,7}; cout<<*s.upper_bound(5);` Output: 7                                                    |
| std::find\_if               | Finds first element satisfying a predicate                            | string **(Time Complexity = O(N))**                                                              | `string s="abCd"; cout<<*find_if(s.begin(),s.end(),[](char c){return isupper(c);});` Output: C                |
| std::find\_if               | Finds first element satisfying a predicate                            | array **(Time Complexity = O(N))**                                                               | `array<int,3> a={1,5,8}; cout<<*find_if(a.begin(),a.end(),[](int x){return x>4;});` Output: 5                 |
| std::find\_if               | Finds first element satisfying a predicate                            | vector **(Time Complexity = O(N))**                                                              | `vector<int> v={1,3,4,7}; cout<<*find_if(v.begin(),v.end(),[](int x){return x%2==0;});` Output: 4             |
| std::min\_element           | Iterator to smallest element in a range                               | string **(Time Complexity = O(N))**                                                              | `string s="hello"; cout<<*min_element(s.begin(),s.end());` Output: e                                          |
| std::min\_element           | Iterator to smallest element in a range                               | array **(Time Complexity = O(N))**                                                               | `array<int,3> a={5,2,9}; cout<<*min_element(a.begin(),a.end());` Output: 2                                    |
| std::min\_element           | Iterator to smallest element in a range                               | vector **(Time Complexity = O(N))**                                                              | `vector<int> v={4,1,8,3}; cout<<*min_element(v.begin(),v.end());` Output: 1                                   |
| std::min\_element (index)   | Index of smallest element (subtract begin)                            | vector **(Time Complexity = O(N))**                                                              | `vector<int> v={4,1,8,3}; cout<<(min_element(v.begin(),v.end())-v.begin());` Output: 1                        |
| std::max\_element           | Iterator to largest element in a range                                | string **(Time Complexity = O(N))**                                                              | `string s="hello"; cout<<*max_element(s.begin(),s.end());` Output: o                                          |
| std::max\_element           | Iterator to largest element in a range                                | array **(Time Complexity = O(N))**                                                               | `array<int,3> a={5,2,9}; cout<<*max_element(a.begin(),a.end());` Output: 9                                    |
| std::max\_element           | Iterator to largest element in a range                                | vector **(Time Complexity = O(N))**                                                              | `vector<int> v={4,1,8,3}; cout<<*max_element(v.begin(),v.end());` Output: 8                                   |
| std::sort                   | Sorts a range in ascending order (introsort)                          | string **(Time Complexity = O(N log N))**                                                        | `string s="dcba"; sort(s.begin(),s.end()); cout<<s;` Output: abcd                                             |
| std::sort                   | Sorts a range in ascending order (introsort)                          | array **(Time Complexity = O(N log N))**                                                         | `array<int,3> a={3,1,2}; sort(a.begin(),a.end()); cout<<a[0];` Output: 1                                      |
| std::sort                   | Sorts a range in ascending order (introsort)                          | vector **(Time Complexity = O(N log N))**                                                        | `vector<int> v={4,1,3}; sort(v.begin(),v.end()); cout<<v[0]<<" "<<v[2];` Output: 1 4                          |
| std::sort (descending)      | Sorts a range in descending order using a comparator                  | vector **(Time Complexity = O(N log N))**                                                        | `vector<int> v={4,1,3}; sort(v.begin(),v.end(),greater<int>()); cout<<v[0];` Output: 4                        |
| std::sort (pairs)           | Sorts pairs by first, then second                                     | vector **(Time Complexity = O(N log N))**                                                        | `vector<pair<int,int>> v={{2,1},{1,5}}; sort(v.begin(),v.end()); cout<<v[0].first;` Output: 1                 |
| std::reverse                | Reverses a range in place                                             | string **(Time Complexity = O(N))**                                                              | `string s="abc"; reverse(s.begin(),s.end()); cout<<s;` Output: cba                                            |
| std::reverse                | Reverses a range in place                                             | array **(Time Complexity = O(N))**                                                               | `array<int,3> a={1,2,3}; reverse(a.begin(),a.end()); cout<<a[0];` Output: 3                                   |
| std::reverse                | Reverses a range in place                                             | vector **(Time Complexity = O(N))**                                                              | `vector<int> v={1,2,3}; reverse(v.begin(),v.end()); cout<<v[0];` Output: 3                                    |
| std::rotate                 | Left-rotates so the middle iterator becomes the first element         | string **(Time Complexity = O(N))**                                                              | `string s="abcd"; rotate(s.begin(),s.begin()+1,s.end()); cout<<s;` Output: bcda                               |
| std::rotate                 | Left-rotates so the middle iterator becomes the first element         | array **(Time Complexity = O(N))**                                                               | `array<int,3> a={1,2,3}; rotate(a.begin(),a.begin()+2,a.end()); cout<<a[0];` Output: 3                        |
| std::rotate                 | Left-rotates so the middle iterator becomes the first element         | vector **(Time Complexity = O(N))**                                                              | `vector<int> v={1,2,3,4}; rotate(v.begin(),v.begin()+1,v.end()); cout<<v[0];` Output: 2                       |
| std::is\_sorted             | Checks if a range is in non-decreasing order                          | string **(Time Complexity = O(N))**                                                              | `string s="abc"; cout<<is_sorted(s.begin(),s.end());` Output: 1                                               |
| std::is\_sorted             | Checks if a range is in non-decreasing order                          | array **(Time Complexity = O(N))**                                                               | `array<int,3> a={3,1,2}; cout<<is_sorted(a.begin(),a.end());` Output: 0                                       |
| std::is\_sorted             | Checks if a range is in non-decreasing order                          | vector **(Time Complexity = O(N))**                                                              | `vector<int> v={1,2,3}; cout<<(is_sorted(v.begin(),v.end())?"Sorted":"No");` Output: Sorted                   |
| size()                      | Number of characters                                                  | string **(Time Complexity = O(1))**                                                              | `string s="hello"; cout<<s.size();` Output: 5                                                                 |
| size()                      | Number of elements (fixed at compile time)                            | array **(Time Complexity = O(1))**                                                               | `array<int,3> a={1,2,3}; cout<<a.size();` Output: 3                                                           |
| size()                      | Number of elements stored                                             | vector **(Time Complexity = O(1))**                                                              | `vector<int> v={1,2,3}; cout<<v.size();` Output: 3                                                            |
| size()                      | Number of key-value pairs                                             | map **(Time Complexity = O(1))**                                                                 | `map<int,int> mp={{1,1},{2,2}}; cout<<mp.size();` Output: 2                                                   |
| size()                      | Number of key-value pairs                                             | unordered\_map **(Time Complexity = O(1))**                                                      | `unordered_map<int,int> um={{1,1}}; cout<<um.size();` Output: 1                                               |
| size()                      | Number of unique elements                                             | set **(Time Complexity = O(1))**                                                                 | `set<int> s={1,2,2}; cout<<s.size();` Output: 2                                                               |
| size()                      | Number of elements stored                                             | stack **(Time Complexity = O(1))**                                                               | `stack<int> st; st.push(1); cout<<st.size();` Output: 1                                                       |
| size()                      | Number of elements stored                                             | queue **(Time Complexity = O(1))**                                                               | `queue<int> q; q.push(1); q.push(2); cout<<q.size();` Output: 2                                               |
| empty()                     | True if string has no characters                                      | string **(Time Complexity = O(1))**                                                              | `string s="a"; cout<<s.empty();` Output: 0                                                                    |
| empty()                     | True if container has no elements                                     | array **(Time Complexity = O(1))**                                                               | `array<int,3> a={1,2,3}; cout<<a.empty();` Output: 0                                                          |
| empty()                     | True if container has no elements                                     | vector **(Time Complexity = O(1))**                                                              | `vector<int> v; cout<<v.empty();` Output: 1                                                                   |
| empty()                     | True if container has no elements                                     | map **(Time Complexity = O(1))**                                                                 | `map<int,int> mp; cout<<mp.empty();` Output: 1                                                                |
| empty()                     | True if container has no elements                                     | unordered\_map **(Time Complexity = O(1))**                                                      | `unordered_map<int,int> um; cout<<um.empty();` Output: 1                                                      |
| empty()                     | True if container has no elements                                     | set **(Time Complexity = O(1))**                                                                 | `set<int> s; cout<<s.empty();` Output: 1                                                                      |
| empty()                     | True if container has no elements                                     | stack **(Time Complexity = O(1))**                                                               | `stack<int> s; cout<<(s.empty()?"Yes":"No");` Output: Yes                                                     |
| empty()                     | True if container has no elements                                     | queue **(Time Complexity = O(1))**                                                               | `queue<int> q; q.push(1); cout<<q.empty();` Output: 0                                                         |
| insert()                    | Inserts text at an index                                              | string **(Time Complexity = O(N))**                                                              | `string s="ac"; s.insert(1,"b"); cout<<s;` Output: abc                                                        |
| insert()                    | Inserts value at an iterator position                                 | vector **(Time Complexity = O(N))**                                                              | `vector<int> v={1,3}; v.insert(v.begin()+1,2); cout<<v[1];` Output: 2                                         |
| insert()                    | Inserts a key-value pair                                              | map **(Time Complexity = O(log N))**                                                             | `map<int,int> mp; mp.insert({1,10}); cout<<mp[1];` Output: 10                                                 |
| insert()                    | Inserts a key-value pair                                              | unordered\_map **(Time Complexity = O(1) average)**                                              | `unordered_map<int,int> um; um.insert({2,20}); cout<<um[2];` Output: 20                                       |
| insert()                    | Inserts a unique key                                                  | set **(Time Complexity = O(log N))**                                                             | `set<int> st; st.insert(10); cout<<st.count(10);` Output: 1                                                   |
| push\_back()                | Appends a character at the end                                        | string **(Time Complexity = O(1) amortized)**                                                    | `string s="ab"; s.push_back('c'); cout<<s;` Output: abc                                                       |
| push\_back()                | Appends an element at the end                                         | vector **(Time Complexity = O(1) amortized)**                                                    | `vector<int> v; v.push_back(5); cout<<v[0];` Output: 5                                                        |
| pop\_back()                 | Removes the last character                                            | string **(Time Complexity = O(1))**                                                              | `string s="abc"; s.pop_back(); cout<<s;` Output: ab                                                           |
| pop\_back()                 | Removes the last element                                              | vector **(Time Complexity = O(1))**                                                              | `vector<int> v={1,2}; v.pop_back(); cout<<v.size();` Output: 1                                                |
| push()                      | Pushes an element on top (LIFO)                                       | stack **(Time Complexity = O(1))**                                                               | `stack<int> s; s.push(1); s.push(2); cout<<s.top();` Output: 2                                                |
| push()                      | Adds an element at the back (FIFO)                                    | queue **(Time Complexity = O(1))**                                                               | `queue<int> q; q.push(10); q.push(20); cout<<q.back();` Output: 20                                            |
| pop()                       | Removes the top element                                               | stack **(Time Complexity = O(1))**                                                               | `stack<int> s; s.push(1); s.push(2); s.pop(); cout<<s.top();` Output: 1                                       |
| pop()                       | Removes the front element                                             | queue **(Time Complexity = O(1))**                                                               | `queue<int> q; q.push(10); q.push(20); q.pop(); cout<<q.front();` Output: 20                                  |
| erase()                     | Removes characters by index and count                                 | string **(Time Complexity = O(N))**                                                              | `string s="abc"; s.erase(1,1); cout<<s;` Output: ac                                                           |
| erase()                     | Removes element at an iterator                                        | vector **(Time Complexity = O(N))**                                                              | `vector<int> v={1,2,3}; v.erase(v.begin()+1); cout<<v[1];` Output: 3                                          |
| erase()                     | Removes a key and its value                                           | map **(Time Complexity = O(log N))**                                                             | `map<int,int> mp={{1,1},{2,2}}; mp.erase(1); cout<<mp.size();` Output: 1                                      |
| erase()                     | Removes a key and its value                                           | unordered\_map **(Time Complexity = O(1) average)**                                              | `unordered_map<int,int> um={{1,1}}; um.erase(1); cout<<um.size();` Output: 0                                  |
| erase()                     | Removes a key                                                         | set **(Time Complexity = O(log N))**                                                             | `set<int> st={1,2}; st.erase(1); cout<<st.size();` Output: 1                                                  |
| clear()                     | Removes all characters                                                | string **(Time Complexity = O(N))**                                                              | `string s="abc"; s.clear(); cout<<s.size();` Output: 0                                                        |
| clear()                     | Removes all elements                                                  | vector **(Time Complexity = O(N))**                                                              | `vector<int> v={1,2}; v.clear(); cout<<v.empty();` Output: 1                                                  |
| clear()                     | Removes all key-value pairs                                           | map **(Time Complexity = O(N))**                                                                 | `map<int,int> mp={{1,1}}; mp.clear(); cout<<mp.size();` Output: 0                                             |
| clear()                     | Removes all key-value pairs                                           | unordered\_map **(Time Complexity = O(N))**                                                      | `unordered_map<int,int> um={{1,1}}; um.clear(); cout<<um.empty();` Output: 1                                  |
| clear()                     | Removes all elements                                                  | set **(Time Complexity = O(N))**                                                                 | `set<int> s={1,2}; s.clear(); cout<<s.size();` Output: 0                                                      |
| front()                     | Reference to the first character                                      | string **(Time Complexity = O(1))**                                                              | `string s="hello"; cout<<s.front();` Output: h                                                                |
| front()                     | Reference to the first element                                        | array **(Time Complexity = O(1))**                                                               | `array<int,2> a={10,20}; cout<<a.front();` Output: 10                                                         |
| front()                     | Reference to the first element                                        | vector **(Time Complexity = O(1))**                                                              | `vector<int> v={10,20}; cout<<v.front();` Output: 10                                                          |
| front()                     | Reference to the oldest element                                       | queue **(Time Complexity = O(1))**                                                               | `queue<int> q; q.push(10); q.push(20); cout<<q.front();` Output: 10                                           |
| back()                      | Reference to the last character                                       | string **(Time Complexity = O(1))**                                                              | `string s="hello"; cout<<s.back();` Output: o                                                                 |
| back()                      | Reference to the last element                                         | array **(Time Complexity = O(1))**                                                               | `array<int,2> a={10,20}; cout<<a.back();` Output: 20                                                          |
| back()                      | Reference to the last element                                         | vector **(Time Complexity = O(1))**                                                              | `vector<int> v={10,20}; cout<<v.back();` Output: 20                                                           |
| back()                      | Reference to the newest element                                       | queue **(Time Complexity = O(1))**                                                               | `queue<int> q; q.push(10); q.push(20); cout<<q.back();` Output: 20                                            |
| top()                       | Reference to the top element                                          | stack **(Time Complexity = O(1))**                                                               | `stack<int> s; s.push(42); cout<<s.top();` Output: 42                                                         |
| at()                        | Character at index with bounds checking                               | string **(Time Complexity = O(1))**                                                              | `string s="abc"; cout<<s.at(2);` Output: c                                                                    |
| at()                        | Element at index or key with bounds checking (throws out\_of\_range)  | array **(Time Complexity = O(1))**                                                               | `array<int,2> a={10,20}; cout<<a.at(0);` Output: 10                                                           |
| at()                        | Element at index or key with bounds checking (throws out\_of\_range)  | vector **(Time Complexity = O(1))**                                                              | `vector<int> v={10,20}; cout<<v.at(1);` Output: 20                                                            |
| at()                        | Value for a key (throws if the key is missing)                        | map **(Time Complexity = O(log N))**                                                             | `map<string,int> mp={{"a",5}}; cout<<mp.at("a");` Output: 5                                                   |
| at()                        | Value for a key (throws if the key is missing)                        | unordered\_map **(Time Complexity = O(1) average)**                                              | `unordered_map<string,int> um={{"a",5}}; cout<<um.at("a");` Output: 5                                         |
| swap()                      | Exchanges contents of two containers                                  | string **(Time Complexity = O(1))**                                                              | `string a="x", b="y"; a.swap(b); cout<<a;` Output: y                                                          |
| swap()                      | Exchanges contents of two arrays (element-wise)                       | array **(Time Complexity = O(N))**                                                               | `array<int,1> a={1}, b={2}; a.swap(b); cout<<a[0];` Output: 2                                                 |
| swap()                      | Exchanges contents of two containers                                  | vector **(Time Complexity = O(1))**                                                              | `vector<int> a={1}, b={2}; a.swap(b); cout<<a[0];` Output: 2                                                  |
| swap()                      | Exchanges contents of two containers                                  | map **(Time Complexity = O(1))**                                                                 | `map<int,int> a={{1,1}}, b; a.swap(b); cout<<a.size();` Output: 0                                             |
| swap()                      | Exchanges contents of two containers                                  | unordered\_map **(Time Complexity = O(1))**                                                      | `unordered_map<int,int> a={{1,1}}, b; a.swap(b); cout<<a.size();` Output: 0                                   |
| swap()                      | Exchanges contents of two containers                                  | set **(Time Complexity = O(1))**                                                                 | `set<int> a={1}, b={2}; a.swap(b); cout<<*a.begin();` Output: 2                                               |
| swap()                      | Exchanges contents of two containers                                  | stack **(Time Complexity = O(1))**                                                               | `stack<int> a, b; b.push(9); a.swap(b); cout<<a.top();` Output: 9                                             |
| swap()                      | Exchanges contents of two containers                                  | queue **(Time Complexity = O(1))**                                                               | `queue<int> a, b; b.push(9); a.swap(b); cout<<a.front();` Output: 9                                           |
| std::equal                  | Compares two ranges element by element                                | string **(Time Complexity = O(N))**                                                              | `string a="abc", b="abc"; cout<<equal(a.begin(),a.end(),b.begin());` Output: 1                                |
| std::equal                  | Compares two ranges element by element                                | array **(Time Complexity = O(N))**                                                               | `array<int,2> a={1,2}, b={1,3}; cout<<equal(a.begin(),a.end(),b.begin());` Output: 0                          |
| std::equal                  | Compares two ranges element by element                                | vector **(Time Complexity = O(N))**                                                              | `vector<int> a={1,2}, b={1,2}; cout<<(equal(a.begin(),a.end(),b.begin())?"Equal":"Diff");` Output: Equal      |
| std::accumulate             | Sums elements starting from an initial value (numeric header)         | array **(Time Complexity = O(N))**                                                               | `array<int,3> a={1,2,3}; cout<<accumulate(a.begin(),a.end(),0);` Output: 6                                    |
| std::accumulate             | Sums elements starting from an initial value (numeric header)         | vector **(Time Complexity = O(N))**                                                              | `vector<int> v={1,2,3}; cout<<accumulate(v.begin(),v.end(),0);` Output: 6                                     |
| std::accumulate (long long) | Sums into long long to avoid overflow                                 | vector **(Time Complexity = O(N))**                                                              | `vector<int> v={2000000000,2000000000}; cout<<accumulate(v.begin(),v.end(),0LL);` Output: 4000000000          |
| std::accumulate (product)   | Product using multiplies (functional header)                          | vector **(Time Complexity = O(N))**                                                              | `vector<int> v={2,3,4}; cout<<accumulate(v.begin(),v.end(),1,multiplies<int>());` Output: 24                  |
| std::accumulate             | Sums elements starting from an initial value (numeric header)         | set **(Time Complexity = O(N))**                                                                 | `set<int> s={1,2,3}; cout<<accumulate(s.begin(),s.end(),0);` Output: 6                                        |
| mp\[key\]                   | Accesses or inserts a key (default-initializes the value if missing)  | map **(Time Complexity = O(log N))**                                                             | `map<string,int> mp; mp["score"]=95; cout<<mp["score"];` Output: 95                                           |
| mp\[key\]                   | Accesses or inserts a key (default-initializes the value if missing)  | unordered\_map **(Time Complexity = O(1) average)**                                              | `unordered_map<string,int> um; um["a"]++; cout<<um["a"];` Output: 1                                           |
| contains()                  | Checks if a key exists (C++20)                                        | map **(Time Complexity = O(log N))**                                                             | `map<int,int> mp={{1,1}}; cout<<mp.contains(5);` Output: 0                                                    |
| contains()                  | Checks if a key exists (C++20)                                        | unordered\_map **(Time Complexity = O(1) average)**                                              | `unordered_map<int,int> um={{1,1}}; cout<<um.contains(1);` Output: 1                                          |
| contains()                  | Checks if a key exists (C++20)                                        | set **(Time Complexity = O(log N))**                                                             | `set<int> s={1,2}; cout<<(s.contains(2)?"Yes":"No");` Output: Yes                                             |
| std::for\_each              | Applies a function to every element in a range                        | string **(Time Complexity = O(N))**                                                              | `string s="ab"; for_each(s.begin(),s.end(),[](char c){cout<<c<<" ";});` Output: a b                           |
| std::for\_each              | Applies a function to every element in a range                        | array **(Time Complexity = O(N))**                                                               | `array<int,2> a={3,4}; for_each(a.begin(),a.end(),[](int x){cout<<x<<" ";});` Output: 3 4                     |
| std::for\_each              | Applies a function to every element in a range                        | vector **(Time Complexity = O(N))**                                                              | `vector<int> v={1,2}; for_each(v.begin(),v.end(),[](int x){cout<<x<<" ";});` Output: 1 2                      |
| std::for\_each              | Applies a function to every element in a range                        | set **(Time Complexity = O(N))**                                                                 | `set<int> s={5,6}; for_each(s.begin(),s.end(),[](int x){cout<<x<<" ";});` Output: 5 6                         |
| std::copy                   | Copies a range into a destination                                     | string **(Time Complexity = O(N))**                                                              | `string s="ab", d(2,'x'); copy(s.begin(),s.end(),d.begin()); cout<<d;` Output: ab                             |
| std::copy                   | Copies a range into a destination                                     | array **(Time Complexity = O(N))**                                                               | `array<int,2> s={1,2}, d; copy(s.begin(),s.end(),d.begin()); cout<<d[0];` Output: 1                           |
| std::copy                   | Copies a range into a destination                                     | vector **(Time Complexity = O(N))**                                                              | `vector<int> s={1,2}, d(2); copy(s.begin(),s.end(),d.begin()); cout<<d[1];` Output: 2                         |
| std::copy                   | Copies a range into a destination                                     | set **(Time Complexity = O(N))**                                                                 | `set<int> s={1,2}; vector<int> d(2); copy(s.begin(),s.end(),d.begin()); cout<<d[1];` Output: 2                |
| std::find\_if               | Finds first element satisfying a predicate                            | set **(Time Complexity = O(N))**                                                                 | `set<int> s={1,5,8}; cout<<*find_if(s.begin(),s.end(),[](int x){return x>4;});` Output: 5                     |
| std::min\_element           | Iterator to smallest element in a range                               | set **(Time Complexity = O(N))**                                                                 | `set<int> s={5,2,9}; cout<<*min_element(s.begin(),s.end());` Output: 2                                        |
| std::max\_element           | Iterator to largest element in a range                                | set **(Time Complexity = O(N))**                                                                 | `set<int> s={5,2,9}; cout<<*max_element(s.begin(),s.end());` Output: 9                                        |
| std::is\_sorted             | Checks if a range is in non-decreasing order (a set is always sorted) | set **(Time Complexity = O(N))**                                                                 | `set<int> s={3,1,2}; cout<<is_sorted(s.begin(),s.end());` Output: 1                                           |
| std::equal                  | Compares two ranges element by element                                | set **(Time Complexity = O(N))**                                                                 | `set<int> a={1,2}, b={1,2}; cout<<equal(a.begin(),a.end(),b.begin());` Output: 1                              |
| std::count\_if              | Counts elements satisfying a predicate                                | string **(Time Complexity = O(N))**                                                              | `string s="aBcD"; cout<<count_if(s.begin(),s.end(),[](char c){return isupper(c);});` Output: 2                |
| std::count\_if              | Counts elements satisfying a predicate                                | array **(Time Complexity = O(N))**                                                               | `array<int,4> a={1,2,3,4}; cout<<count_if(a.begin(),a.end(),[](int x){return x%2==0;});` Output: 2            |
| std::count\_if              | Counts elements satisfying a predicate                                | vector **(Time Complexity = O(N))**                                                              | `vector<int> v={1,5,8,10}; cout<<count_if(v.begin(),v.end(),[](int x){return x>4;});` Output: 3               |
| std::all\_of                | True if every element satisfies a predicate                           | vector **(Time Complexity = O(N))**                                                              | `vector<int> v={2,4,6}; cout<<all_of(v.begin(),v.end(),[](int x){return x%2==0;});` Output: 1                 |
| std::any\_of                | True if at least one element satisfies a predicate                    | vector **(Time Complexity = O(N))**                                                              | `vector<int> v={1,3,4}; cout<<any_of(v.begin(),v.end(),[](int x){return x%2==0;});` Output: 1                 |
| std::none\_of               | True if no element satisfies a predicate                              | vector **(Time Complexity = O(N))**                                                              | `vector<int> v={1,3,5}; cout<<none_of(v.begin(),v.end(),[](int x){return x%2==0;});` Output: 1                |
| std::fill                   | Assigns a value to every element in a range                           | string **(Time Complexity = O(N))**                                                              | `string s="abc"; fill(s.begin(),s.end(),'x'); cout<<s;` Output: xxx                                           |
| std::fill                   | Assigns a value to every element in a range                           | array **(Time Complexity = O(N))**                                                               | `array<int,3> a; fill(a.begin(),a.end(),7); cout<<a[2];` Output: 7                                            |
| std::fill                   | Assigns a value to every element in a range                           | vector **(Time Complexity = O(N))**                                                              | `vector<int> v(3); fill(v.begin(),v.end(),7); cout<<v[0];` Output: 7                                          |
| std::iota                   | Fills a range with increasing values (numeric header)                 | vector **(Time Complexity = O(N))**                                                              | `vector<int> v(3); iota(v.begin(),v.end(),1); cout<<v[2];` Output: 3                                          |
| std::transform              | Applies a function to each element and stores the result              | vector **(Time Complexity = O(N))**                                                              | `vector<int> v={1,2,3}; transform(v.begin(),v.end(),v.begin(),[](int x){return x*2;}); cout<<v[2];` Output: 6 |
| std::unique (with erase)    | Removes consecutive duplicates (sort first to remove all duplicates)  | string **(Time Complexity = O(N))**                                                              | `string s="aabbc"; s.erase(unique(s.begin(),s.end()),s.end()); cout<<s;` Output: abc                          |
| std::unique (with erase)    | Removes consecutive duplicates (sort first to remove all duplicates)  | vector **(Time Complexity = O(N))**                                                              | `vector<int> v={1,1,2,2,3}; v.erase(unique(v.begin(),v.end()),v.end()); cout<<v.size();` Output: 3            |
| std::remove (erase-remove)  | Removes all elements equal to a value                                 | vector **(Time Complexity = O(N))**                                                              | `vector<int> v={1,2,3,2}; v.erase(remove(v.begin(),v.end(),2),v.end()); cout<<v.size();` Output: 2            |
| std::next\_permutation      | Rearranges to the next lexicographic permutation                      | string **(Time Complexity = O(N))**                                                              | `string s="abc"; next_permutation(s.begin(),s.end()); cout<<s;` Output: acb                                   |
| emplace\_back()             | Constructs an element in place at the end                             | vector **(Time Complexity = O(1) amortized)**                                                    | `vector<pair<int,int>> v; v.emplace_back(1,2); cout<<v[0].second;` Output: 2                                  |
| resize()                    | Changes the number of elements (new ones are default-initialized)     | vector **(Time Complexity = O(N))**                                                              | `vector<int> v={1,2}; v.resize(4); cout<<v.size();` Output: 4                                                 |
| find() member               | Iterator to a key, or end() if missing                                | unordered\_set **(Time Complexity = O(1) average)**                                              | `unordered_set<int> us={1,2}; cout<<(us.find(2)!=us.end()?"Found":"Missing");` Output: Found                  |
| count() member              | Returns number of elements matching a key (0 or 1)                    | unordered\_set **(Time Complexity = O(1) average)**                                              | `unordered_set<int> us={1,2}; cout<<us.count(2);` Output: 1                                                   |
| insert()                    | Inserts a unique key                                                  | unordered\_set **(Time Complexity = O(1) average)**                                              | `unordered_set<int> us; us.insert(5); cout<<us.count(5);` Output: 1                                           |
| erase()                     | Removes a key                                                         | unordered\_set **(Time Complexity = O(1) average)**                                              | `unordered_set<int> us={1,2}; us.erase(1); cout<<us.size();` Output: 1                                        |
| size()                      | Number of unique elements                                             | unordered\_set **(Time Complexity = O(1))**                                                      | `unordered_set<int> us={1,2,2}; cout<<us.size();` Output: 2                                                   |
| empty()                     | True if container has no elements                                     | unordered\_set **(Time Complexity = O(1))**                                                      | `unordered_set<int> us; cout<<us.empty();` Output: 1                                                          |
| clear()                     | Removes all elements                                                  | unordered\_set **(Time Complexity = O(N))**                                                      | `unordered_set<int> us={1,2}; us.clear(); cout<<us.size();` Output: 0                                         |
| contains()                  | Checks if a key exists (C++20)                                        | unordered\_set **(Time Complexity = O(1) average)**                                              | `unordered_set<int> us={1,2}; cout<<us.contains(3);` Output: 0                                                |
| swap()                      | Exchanges contents of two containers                                  | unordered\_set **(Time Complexity = O(1))**                                                      | `unordered_set<int> a={1}, b={2}; a.swap(b); cout<<*a.begin();` Output: 2                                     |
| push\_back()                | Appends an element at the back                                        | deque **(Time Complexity = O(1))**                                                               | `deque<int> d; d.push_back(5); cout<<d.back();` Output: 5                                                     |
| push\_front()               | Inserts an element at the front                                       | deque **(Time Complexity = O(1))**                                                               | `deque<int> d; d.push_back(2); d.push_front(1); cout<<d.front();` Output: 1                                   |
| pop\_back()                 | Removes the last element                                              | deque **(Time Complexity = O(1))**                                                               | `deque<int> d={1,2}; d.pop_back(); cout<<d.back();` Output: 1                                                 |
| pop\_front()                | Removes the first element                                             | deque **(Time Complexity = O(1))**                                                               | `deque<int> d={1,2}; d.pop_front(); cout<<d.front();` Output: 2                                               |
| d\[i\]                      | Element at index (no bounds checking)                                 | deque **(Time Complexity = O(1))**                                                               | `deque<int> d={10,20,30}; cout<<d[1];` Output: 20                                                             |
| size()                      | Number of elements stored                                             | deque **(Time Complexity = O(1))**                                                               | `deque<int> d={1,2,3}; cout<<d.size();` Output: 3                                                             |
| empty()                     | True if container has no elements                                     | deque **(Time Complexity = O(1))**                                                               | `deque<int> d; cout<<d.empty();` Output: 1                                                                    |
| push()                      | Inserts an element and restores heap order (max-heap by default)      | priority\_queue **(Time Complexity = O(log N))**                                                 | `priority_queue<int> pq; pq.push(3); pq.push(9); cout<<pq.top();` Output: 9                                   |
| top()                       | Reference to the highest-priority element                             | priority\_queue **(Time Complexity = O(1))**                                                     | `priority_queue<int> pq; pq.push(4); pq.push(7); cout<<pq.top();` Output: 7                                   |
| pop()                       | Removes the highest-priority element                                  | priority\_queue **(Time Complexity = O(log N))**                                                 | `priority_queue<int> pq; pq.push(3); pq.push(9); pq.pop(); cout<<pq.top();` Output: 3                         |
| push() (min-heap)           | Min-heap using greater comparator                                     | priority\_queue **(Time Complexity = O(log N))**                                                 | `priority_queue<int,vector<int>,greater<int>> pq; pq.push(5); pq.push(2); cout<<pq.top();` Output: 2          |
| size()                      | Number of elements stored                                             | priority\_queue **(Time Complexity = O(1))**                                                     | `priority_queue<int> pq; pq.push(1); pq.push(2); cout<<pq.size();` Output: 2                                  |
| empty()                     | True if container has no elements                                     | priority\_queue **(Time Complexity = O(1))**                                                     | `priority_queue<int> pq; cout<<pq.empty();` Output: 1                                                         |
