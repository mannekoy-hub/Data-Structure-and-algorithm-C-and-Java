# 📚 Complete Data Structures & Algorithms (DSA) Study Guide

> C++ and Java • Explanations • Core code structures • Examples • 3 practice problems per topic (with solutions)

**Conventions used in all code**
- **C++** snippets assume `#include <bits/stdc++.h>` and `using namespace std;`
- **Java** snippets assume `import java.util.*;`
- Every problem has a collapsible **Solution** (try it yourself first!).

---

## 🗂️ Table of Contents

| # | Topic | # | Topic |
|---|-------|---|-------|
| 1 | Complexity Analysis (Big-O) | 18 | Graphs (BFS / DFS) |
| 2 | Arrays | 19 | Shortest Path Algorithms |
| 3 | Strings | 20 | Topological Sort |
| 4 | Recursion | 21 | Disjoint Set Union & MST |
| 5 | Math & Bit Manipulation | 22 | Segment Tree & Fenwick Tree |
| 6 | Linked List | 23 | Backtracking |
| 7 | Stack | 24 | Greedy Algorithms |
| 8 | Queue / Deque | 25 | Dynamic Programming |
| 9 | Hashing | 26 | Divide and Conquer |
| 10 | Searching | 27 | String Algorithms (KMP, Rabin-Karp, Z) |
| 11 | Sorting | 28 | Monotonic Stack & Queue |
| 12 | Two Pointers & Sliding Window | 29 | Advanced Trees (AVL, Red-Black, B-Tree, Skip List) |
| 13 | Prefix Sum & Difference Array | 30 | Study Roadmap & Cheat Sheet |
| 14 | Binary Trees | | |
| 15 | Binary Search Tree | | |
| 16 | Heap / Priority Queue | | |
| 17 | Trie | | |

---

# 1. Complexity Analysis (Big-O)

## Explanation
Complexity analysis measures how an algorithm's **time** and **memory** grow as the input size `n` grows, ignoring machine-specific constants.

- **Big-O (O)** – upper bound (worst case). "At most this slow."
- **Big-Omega (Ω)** – lower bound (best case).
- **Big-Theta (Θ)** – tight bound (exact growth rate).
- **Amortized** – average cost per operation over a sequence (e.g., `vector.push_back` is O(1) amortized even though occasional resizes cost O(n)).

**Rules**
1. Drop constants: `O(3n) → O(n)`.
2. Drop lower-order terms: `O(n² + n) → O(n²)`.
3. Sequential blocks add: `O(a) + O(b) = O(a + b)`.
4. Nested blocks multiply: loop of `n` containing loop of `m` → `O(n·m)`.
5. Halving the problem each step → `O(log n)`.

| Class | Name | Example |
|-------|------|---------|
| O(1) | Constant | array index, hash lookup |
| O(log n) | Logarithmic | binary search |
| O(n) | Linear | single loop |
| O(n log n) | Linearithmic | merge sort, heap sort |
| O(n²) | Quadratic | bubble sort, double loop |
| O(n³) | Cubic | Floyd–Warshall, naive matrix multiply |
| O(2ⁿ) | Exponential | subsets, naive Fibonacci |
| O(n!) | Factorial | permutations, brute-force TSP |

**Rough limits** (about 10⁸ simple operations/second): `n ≤ 10` → O(n!), `n ≤ 20` → O(2ⁿ), `n ≤ 500` → O(n³), `n ≤ 5000` → O(n²), `n ≤ 10⁶` → O(n log n), `n ≤ 10⁸` → O(n).

## Core Structure / Examples

**C++**
```cpp
// O(1)
int first(vector<int>& a) { return a[0]; }

// O(n)
int sum(vector<int>& a) { int s = 0; for (int x : a) s += x; return s; }

// O(log n): i doubles each time
void logLoop(int n) { for (int i = 1; i < n; i *= 2) { /* work */ } }

// O(n^2)
void pairs(vector<int>& a) {
    for (int i = 0; i < a.size(); i++)
        for (int j = i + 1; j < a.size(); j++) { /* work */ }
}

// O(2^n): naive fibonacci
int fib(int n) { return n < 2 ? n : fib(n - 1) + fib(n - 2); }
```

**Java**
```java
// O(1)
static int first(int[] a) { return a[0]; }

// O(n)
static int sum(int[] a) { int s = 0; for (int x : a) s += x; return s; }

// O(log n)
static void logLoop(int n) { for (int i = 1; i < n; i *= 2) { /* work */ } }

// O(n^2)
static void pairs(int[] a) {
    for (int i = 0; i < a.length; i++)
        for (int j = i + 1; j < a.length; j++) { /* work */ }
}

// O(2^n)
static int fib(int n) { return n < 2 ? n : fib(n - 1) + fib(n - 2); }
```

**Space complexity:** counts *extra* memory. Recursion depth counts too (recursive DFS on a path of `n` nodes uses O(n) stack).

## Practice Problems

### 1.1 Prime Check in O(√n)
Given `n`, return whether it is prime. **Example:** `n = 29 → true`, `n = 30 → false`.
**Idea:** if `n` has a divisor, one divisor is ≤ √n.

<details><summary>Solution</summary>

```cpp
bool isPrime(long long n) {
    if (n < 2) return false;
    for (long long i = 2; i * i <= n; i++)
        if (n % i == 0) return false;
    return true;
}
```
```java
static boolean isPrime(long n) {
    if (n < 2) return false;
    for (long i = 2; i * i <= n; i++)
        if (n % i == 0) return false;
    return true;
}
```
</details>

### 1.2 Fast Exponentiation (x^n mod m) in O(log n)
**Example:** `2^10 mod 1000 = 24`. **Idea:** square the base, halve the exponent.

<details><summary>Solution</summary>

```cpp
long long power(long long x, long long n, long long m) {
    long long res = 1; x %= m;
    while (n > 0) {
        if (n & 1) res = res * x % m;
        x = x * x % m;
        n >>= 1;
    }
    return res;
}
```
```java
static long power(long x, long n, long m) {
    long res = 1; x %= m;
    while (n > 0) {
        if ((n & 1) == 1) res = res * x % m;
        x = x * x % m;
        n >>= 1;
    }
    return res;
}
```
</details>

### 1.3 GCD with Euclid's Algorithm (O(log min(a,b)))
**Example:** `gcd(48, 18) = 6`.

<details><summary>Solution</summary>

```cpp
int gcd(int a, int b) { return b == 0 ? a : gcd(b, a % b); }
```
```java
static int gcd(int a, int b) { return b == 0 ? a : gcd(b, a % b); }
```
</details>

---

# 2. Arrays

## Explanation
An **array** stores elements in **contiguous memory**, so index access is O(1). Size is fixed (static array); dynamic arrays (`vector` / `ArrayList`) grow by doubling capacity when full → amortized O(1) append.

| Operation | Time |
|-----------|------|
| Access by index | O(1) |
| Search (unsorted) | O(n) |
| Insert/Delete at end | O(1) amortized |
| Insert/Delete in middle | O(n) (shifting) |

**2D arrays** are arrays of arrays (matrices). Row-major traversal is cache-friendly.

**Key patterns:** Kadane's algorithm, in-place reversal, prefix sums, two pointers, sorting + scan, hashing.

## Core Structure

**C++**
```cpp
int arr[5] = {1, 2, 3, 4, 5};              // static
vector<int> v = {1, 2, 3};                 // dynamic
v.push_back(4);                            // append
v.insert(v.begin() + 1, 99);               // insert at index 1  -> O(n)
v.erase(v.begin());                        // remove first       -> O(n)
sort(v.begin(), v.end());                  // O(n log n)
reverse(v.begin(), v.end());               // O(n)

vector<vector<int>> grid(3, vector<int>(4, 0));   // 3x4 matrix of zeros
```

**Java**
```java
int[] arr = {1, 2, 3, 4, 5};               // static
ArrayList<Integer> list = new ArrayList<>(List.of(1, 2, 3));
list.add(4);                               // append
list.add(1, 99);                           // insert at index 1  -> O(n)
list.remove(0);                            // remove first       -> O(n)
Arrays.sort(arr);                          // O(n log n)
Collections.reverse(list);

int[][] grid = new int[3][4];              // 3x4 matrix of zeros
```

## Example: Reverse an Array In-Place
```cpp
void reverseArr(vector<int>& a) {
    int l = 0, r = a.size() - 1;
    while (l < r) swap(a[l++], a[r--]);
}
```
```java
static void reverseArr(int[] a) {
    int l = 0, r = a.length - 1;
    while (l < r) { int t = a[l]; a[l++] = a[r]; a[r--] = t; }
}
```

## Practice Problems

### 2.1 Maximum Subarray (Kadane's Algorithm)
Find the contiguous subarray with the largest sum. **Example:** `[-2,1,-3,4,-1,2,1,-5,4] → 6` (subarray `[4,-1,2,1]`).
**Idea:** `cur = max(x, cur + x)`; track the best.

<details><summary>Solution (O(n) time, O(1) space)</summary>

```cpp
int maxSubArray(vector<int>& a) {
    int cur = a[0], best = a[0];
    for (int i = 1; i < a.size(); i++) {
        cur = max(a[i], cur + a[i]);
        best = max(best, cur);
    }
    return best;
}
```
```java
static int maxSubArray(int[] a) {
    int cur = a[0], best = a[0];
    for (int i = 1; i < a.length; i++) {
        cur = Math.max(a[i], cur + a[i]);
        best = Math.max(best, cur);
    }
    return best;
}
```
</details>

### 2.2 Rotate Array Right by k
**Example:** `[1,2,3,4,5,6,7], k=3 → [5,6,7,1,2,3,4]`.
**Idea:** reverse whole array, then reverse first `k`, then the rest.

<details><summary>Solution (O(n) time, O(1) space)</summary>

```cpp
void rotate(vector<int>& a, int k) {
    int n = a.size(); k %= n;
    reverse(a.begin(), a.end());
    reverse(a.begin(), a.begin() + k);
    reverse(a.begin() + k, a.end());
}
```
```java
static void rev(int[] a, int l, int r) {
    while (l < r) { int t = a[l]; a[l++] = a[r]; a[r--] = t; }
}
static void rotate(int[] a, int k) {
    int n = a.length; k %= n;
    rev(a, 0, n - 1); rev(a, 0, k - 1); rev(a, k, n - 1);
}
```
</details>

### 2.3 Move Zeroes to End (keep order)
**Example:** `[0,1,0,3,12] → [1,3,12,0,0]`.

<details><summary>Solution (O(n), O(1))</summary>

```cpp
void moveZeroes(vector<int>& a) {
    int pos = 0;
    for (int i = 0; i < a.size(); i++)
        if (a[i] != 0) swap(a[pos++], a[i]);
}
```
```java
static void moveZeroes(int[] a) {
    int pos = 0;
    for (int i = 0; i < a.length; i++)
        if (a[i] != 0) { int t = a[pos]; a[pos++] = a[i]; a[i] = t; }
}
```
</details>

---

# 3. Strings

## Explanation
A string is a sequence of characters. 
- **C++:** `std::string` is **mutable**.
- **Java:** `String` is **immutable** — every modification creates a new object. Use `StringBuilder` for repeated edits (otherwise `s += c` in a loop is O(n²)).

Common techniques: frequency arrays (`int cnt[26]`), two pointers, sliding window, hashing, KMP (see topic 27).

## Core Structure

**C++**
```cpp
string s = "hello";
s += " world";                         // append
int n = s.size();
char c = s[0];
string sub = s.substr(1, 3);           // "ell" (start, length)
size_t pos = s.find("lo");             // index or string::npos
reverse(s.begin(), s.end());
sort(s.begin(), s.end());
int x = stoi("123");  string t = to_string(456);
```

**Java**
```java
String s = "hello";
int n = s.length();
char c = s.charAt(0);
String sub = s.substring(1, 4);        // "ell" (start, end-exclusive)
int pos = s.indexOf("lo");             // -1 if not found
char[] arr = s.toCharArray(); Arrays.sort(arr);
String sorted = new String(arr);
StringBuilder sb = new StringBuilder(s);
sb.append(" world").reverse();
int x = Integer.parseInt("123");  String t = String.valueOf(456);
boolean eq = s.equals("hello");        // NEVER use == for content
```

## Example: Count Character Frequency
```cpp
int cnt[26] = {0};
for (char c : s) cnt[c - 'a']++;
```
```java
int[] cnt = new int[26];
for (char c : s.toCharArray()) cnt[c - 'a']++;
```

## Practice Problems

### 3.1 Valid Palindrome
Ignore non-alphanumeric chars and case. **Example:** `"A man, a plan, a canal: Panama" → true`.

<details><summary>Solution (O(n), O(1))</summary>

```cpp
bool isPalindrome(string s) {
    int l = 0, r = s.size() - 1;
    while (l < r) {
        while (l < r && !isalnum(s[l])) l++;
        while (l < r && !isalnum(s[r])) r--;
        if (tolower(s[l++]) != tolower(s[r--])) return false;
    }
    return true;
}
```
```java
static boolean isPalindrome(String s) {
    int l = 0, r = s.length() - 1;
    while (l < r) {
        while (l < r && !Character.isLetterOrDigit(s.charAt(l))) l++;
        while (l < r && !Character.isLetterOrDigit(s.charAt(r))) r--;
        if (Character.toLowerCase(s.charAt(l++)) != Character.toLowerCase(s.charAt(r--))) return false;
    }
    return true;
}
```
</details>

### 3.2 Longest Common Prefix
**Example:** `["flower","flow","flight"] → "fl"`.

<details><summary>Solution (O(total chars))</summary>

```cpp
string longestCommonPrefix(vector<string>& strs) {
    string p = strs[0];
    for (auto& s : strs)
        while (s.find(p) != 0) p.pop_back();   // shrink until p is a prefix
    return p;
}
```
```java
static String longestCommonPrefix(String[] strs) {
    String p = strs[0];
    for (String s : strs)
        while (!s.startsWith(p)) p = p.substring(0, p.length() - 1);
    return p;
}
```
</details>

### 3.3 Valid Anagram
**Example:** `"anagram","nagaram" → true`.

<details><summary>Solution (O(n), O(1))</summary>

```cpp
bool isAnagram(string s, string t) {
    if (s.size() != t.size()) return false;
    int cnt[26] = {0};
    for (int i = 0; i < s.size(); i++) { cnt[s[i]-'a']++; cnt[t[i]-'a']--; }
    for (int c : cnt) if (c) return false;
    return true;
}
```
```java
static boolean isAnagram(String s, String t) {
    if (s.length() != t.length()) return false;
    int[] cnt = new int[26];
    for (int i = 0; i < s.length(); i++) { cnt[s.charAt(i)-'a']++; cnt[t.charAt(i)-'a']--; }
    for (int c : cnt) if (c != 0) return false;
    return true;
}
```
</details>

---

# 4. Recursion

## Explanation
A function that calls itself on a **smaller subproblem**. Every recursion needs:
1. **Base case** – stops recursion.
2. **Recursive case** – reduces the problem toward the base case.

Each call is pushed on the **call stack**; too deep → stack overflow. Recursion trees help analyze time: `T(n) = 2T(n-1) → O(2ⁿ)`, `T(n) = T(n/2) + O(1) → O(log n)`, `T(n) = 2T(n/2) + O(n) → O(n log n)` (Master Theorem).

**Master theorem** `T(n) = aT(n/b) + O(nᵈ)`: if `d > log_b a` → O(nᵈ); `d = log_b a` → O(nᵈ log n); `d < log_b a` → O(n^(log_b a)).

Recursion + **memoization** = top-down dynamic programming.

## Core Structure

**C++**
```cpp
int factorial(int n) {
    if (n <= 1) return 1;            // base case
    return n * factorial(n - 1);     // recursive case
}

// Fibonacci with memoization -> O(n)
long long memo[100];
long long fib(int n) {
    if (n < 2) return n;
    if (memo[n]) return memo[n];
    return memo[n] = fib(n - 1) + fib(n - 2);
}
```

**Java**
```java
static int factorial(int n) {
    if (n <= 1) return 1;
    return n * factorial(n - 1);
}

static long[] memo = new long[100];
static long fib(int n) {
    if (n < 2) return n;
    if (memo[n] != 0) return memo[n];
    return memo[n] = fib(n - 1) + fib(n - 2);
}
```

## Practice Problems

### 4.1 Sum of Digits
**Example:** `1234 → 10`.

<details><summary>Solution</summary>

```cpp
int digitSum(int n) { return n == 0 ? 0 : n % 10 + digitSum(n / 10); }
```
```java
static int digitSum(int n) { return n == 0 ? 0 : n % 10 + digitSum(n / 10); }
```
</details>

### 4.2 Reverse a String Recursively
**Example:** `"abc" → "cba"`.

<details><summary>Solution</summary>

```cpp
void rev(string& s, int l, int r) {
    if (l >= r) return;
    swap(s[l], s[r]);
    rev(s, l + 1, r - 1);
}
```
```java
static void rev(char[] s, int l, int r) {
    if (l >= r) return;
    char t = s[l]; s[l] = s[r]; s[r] = t;
    rev(s, l + 1, r - 1);
}
```
</details>

### 4.3 Tower of Hanoi
Move `n` disks from rod A to C using B. Print moves. **Example:** `n=2 → A→B, A→C, B→C`. Moves = 2ⁿ − 1.

<details><summary>Solution</summary>

```cpp
void hanoi(int n, char from, char to, char via) {
    if (n == 0) return;
    hanoi(n - 1, from, via, to);
    cout << from << " -> " << to << "\n";
    hanoi(n - 1, via, to, from);
}
```
```java
static void hanoi(int n, char from, char to, char via) {
    if (n == 0) return;
    hanoi(n - 1, from, via, to);
    System.out.println(from + " -> " + to);
    hanoi(n - 1, via, to, from);
}
```
</details>

---

# 5. Math & Bit Manipulation

## Explanation
**Bit operations** work on binary representations and run in O(1).

| Op | C++/Java | Meaning |
|----|----------|---------|
| AND | `a & b` | 1 if both 1 |
| OR | `a \| b` | 1 if either 1 |
| XOR | `a ^ b` | 1 if different |
| NOT | `~a` | flip bits |
| Left shift | `a << k` | multiply by 2ᵏ |
| Right shift | `a >> k` | divide by 2ᵏ |

**Useful tricks**
- Check i-th bit: `(n >> i) & 1`
- Set bit: `n | (1 << i)`; Clear: `n & ~(1 << i)`; Toggle: `n ^ (1 << i)`
- Power of two: `n > 0 && (n & (n-1)) == 0`
- Remove lowest set bit: `n & (n-1)`; Isolate lowest set bit: `n & -n`
- XOR properties: `a^a = 0`, `a^0 = a` (commutative/associative)
- Subsets of an n-element set: loop `mask` from `0` to `(1<<n)-1`.

**Math topics:** GCD/LCM, modular arithmetic `(a+b)%m`, `(a*b)%m`, modular inverse (Fermat: `a^(m-2) mod m` for prime m), **Sieve of Eratosthenes** (O(n log log n)), prime factorization, combinatorics `nCr`.

## Core Structure

**C++**
```cpp
int countBits(int n) { int c = 0; while (n) { n &= (n - 1); c++; } return c; }  // or __builtin_popcount(n)

// Sieve of Eratosthenes
vector<bool> sieve(int n) {
    vector<bool> isP(n + 1, true); isP[0] = isP[1] = false;
    for (int i = 2; (long long)i * i <= n; i++)
        if (isP[i]) for (int j = i * i; j <= n; j += i) isP[j] = false;
    return isP;
}
```
**Java**
```java
static int countBits(int n) { int c = 0; while (n != 0) { n &= (n - 1); c++; } return c; }  // or Integer.bitCount(n)

static boolean[] sieve(int n) {
    boolean[] isP = new boolean[n + 1];
    Arrays.fill(isP, true); isP[0] = false; if (n >= 1) isP[1] = false;
    for (int i = 2; (long) i * i <= n; i++)
        if (isP[i]) for (int j = i * i; j <= n; j += i) isP[j] = false;
    return isP;
}
```

## Practice Problems

### 5.1 Single Number
Every element appears twice except one. Find it. **Example:** `[4,1,2,1,2] → 4`.

<details><summary>Solution (XOR, O(n), O(1))</summary>

```cpp
int singleNumber(vector<int>& a) { int x = 0; for (int v : a) x ^= v; return x; }
```
```java
static int singleNumber(int[] a) { int x = 0; for (int v : a) x ^= v; return x; }
```
</details>

### 5.2 Power of Two & Count Set Bits
Return whether `n` is a power of two; also return the number of 1-bits. **Example:** `16 → true, 1 bit`; `18 → false, 2 bits`.

<details><summary>Solution</summary>

```cpp
bool isPow2(int n) { return n > 0 && (n & (n - 1)) == 0; }
```
```java
static boolean isPow2(int n) { return n > 0 && (n & (n - 1)) == 0; }
```
</details>

### 5.3 Count Primes Less Than n
**Example:** `n = 10 → 4` (2,3,5,7).

<details><summary>Solution (Sieve, O(n log log n))</summary>

```cpp
int countPrimes(int n) {
    if (n < 3) return 0;
    vector<bool> p(n, true); p[0] = p[1] = false;
    for (int i = 2; (long long)i * i < n; i++)
        if (p[i]) for (int j = i * i; j < n; j += i) p[j] = false;
    return count(p.begin(), p.end(), true);
}
```
```java
static int countPrimes(int n) {
    if (n < 3) return 0;
    boolean[] p = new boolean[n]; Arrays.fill(p, true); p[0] = p[1] = false;
    for (int i = 2; (long) i * i < n; i++)
        if (p[i]) for (int j = i * i; j < n; j += i) p[j] = false;
    int c = 0; for (boolean b : p) if (b) c++;
    return c;
}
```
</details>

---

# 6. Linked List

## Explanation
A linked list is a chain of **nodes**; each node holds data and a pointer/reference to the next node. Memory is **not contiguous**.

**Types:** Singly (next only) • Doubly (next + prev) • Circular (tail points to head).

| Operation | Singly LL |
|-----------|-----------|
| Access k-th | O(n) |
| Insert/Delete at head | O(1) |
| Insert/Delete at tail | O(n) (O(1) with tail pointer) |
| Insert/Delete after a known node | O(1) |
| Search | O(n) |

**Key techniques:** dummy (sentinel) head node, **fast & slow pointers** (find middle, detect cycle), in-place reversal, merging.

## Core Structure

**C++**
```cpp
struct ListNode {
    int val; ListNode* next;
    ListNode(int x) : val(x), next(nullptr) {}
};

ListNode* insertHead(ListNode* head, int v) {
    ListNode* n = new ListNode(v); n->next = head; return n;
}
ListNode* insertTail(ListNode* head, int v) {
    ListNode* n = new ListNode(v);
    if (!head) return n;
    ListNode* t = head; while (t->next) t = t->next;
    t->next = n; return head;
}
ListNode* deleteValue(ListNode* head, int v) {
    ListNode dummy(0); dummy.next = head;
    ListNode* p = &dummy;
    while (p->next) {
        if (p->next->val == v) { ListNode* d = p->next; p->next = d->next; delete d; break; }
        p = p->next;
    }
    return dummy.next;
}
void print(ListNode* h) { for (; h; h = h->next) cout << h->val << " -> "; cout << "null\n"; }

// Doubly linked node
struct DNode { int val; DNode *prev, *next; DNode(int x): val(x), prev(nullptr), next(nullptr) {} };
```

**Java**
```java
class ListNode {
    int val; ListNode next;
    ListNode(int x) { val = x; }
}

static ListNode insertHead(ListNode head, int v) {
    ListNode n = new ListNode(v); n.next = head; return n;
}
static ListNode insertTail(ListNode head, int v) {
    ListNode n = new ListNode(v);
    if (head == null) return n;
    ListNode t = head; while (t.next != null) t = t.next;
    t.next = n; return head;
}
static ListNode deleteValue(ListNode head, int v) {
    ListNode dummy = new ListNode(0); dummy.next = head;
    ListNode p = dummy;
    while (p.next != null) {
        if (p.next.val == v) { p.next = p.next.next; break; }
        p = p.next;
    }
    return dummy.next;
}
// Doubly linked node
class DNode { int val; DNode prev, next; DNode(int x) { val = x; } }
```
(Java also has `LinkedList<Integer>`; C++ has `list<int>` (doubly) and `forward_list<int>` (singly).)

## Practice Problems

### 6.1 Reverse a Linked List
**Example:** `1→2→3→4→5 → 5→4→3→2→1`.

<details><summary>Solution (O(n), O(1))</summary>

```cpp
ListNode* reverseList(ListNode* head) {
    ListNode *prev = nullptr, *cur = head;
    while (cur) {
        ListNode* nxt = cur->next;
        cur->next = prev; prev = cur; cur = nxt;
    }
    return prev;
}
```
```java
static ListNode reverseList(ListNode head) {
    ListNode prev = null, cur = head;
    while (cur != null) {
        ListNode nxt = cur.next;
        cur.next = prev; prev = cur; cur = nxt;
    }
    return prev;
}
```
</details>

### 6.2 Detect a Cycle (Floyd's Tortoise & Hare)
Return `true` if the list has a cycle. If slow and fast pointers meet, a cycle exists.

<details><summary>Solution (O(n), O(1))</summary>

```cpp
bool hasCycle(ListNode* head) {
    ListNode *slow = head, *fast = head;
    while (fast && fast->next) {
        slow = slow->next; fast = fast->next->next;
        if (slow == fast) return true;
    }
    return false;
}
```
```java
static boolean hasCycle(ListNode head) {
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next; fast = fast.next.next;
        if (slow == fast) return true;
    }
    return false;
}
```
</details>

### 6.3 Merge Two Sorted Lists
**Example:** `1→3→5` and `2→4→6` → `1→2→3→4→5→6`.

<details><summary>Solution (O(n+m), O(1))</summary>

```cpp
ListNode* mergeTwo(ListNode* a, ListNode* b) {
    ListNode dummy(0), *t = &dummy;
    while (a && b) {
        if (a->val <= b->val) { t->next = a; a = a->next; }
        else { t->next = b; b = b->next; }
        t = t->next;
    }
    t->next = a ? a : b;
    return dummy.next;
}
```
```java
static ListNode mergeTwo(ListNode a, ListNode b) {
    ListNode dummy = new ListNode(0), t = dummy;
    while (a != null && b != null) {
        if (a.val <= b.val) { t.next = a; a = a.next; }
        else { t.next = b; b = b.next; }
        t = t.next;
    }
    t.next = (a != null) ? a : b;
    return dummy.next;
}
```
</details>

---

# 7. Stack

## Explanation
**LIFO** (Last In, First Out). Operations `push`, `pop`, `top/peek`, `isEmpty` are all **O(1)**.

**Uses:** function call stack, undo/redo, expression evaluation, balanced brackets, DFS (iterative), monotonic-stack problems, backtracking.

## Core Structure

**C++**
```cpp
stack<int> st;
st.push(10); st.push(20);
int top = st.top();      // 20
st.pop();                // removes 20
bool e = st.empty();
int sz = st.size();

// Array-based stack
class MyStack {
    int arr[1000], topIdx = -1;
public:
    void push(int x) { arr[++topIdx] = x; }
    int pop() { return arr[topIdx--]; }
    int peek() { return arr[topIdx]; }
    bool empty() { return topIdx == -1; }
};
```

**Java**
```java
Deque<Integer> st = new ArrayDeque<>();   // preferred over legacy Stack class
st.push(10); st.push(20);
int top = st.peek();     // 20
st.pop();                // removes 20
boolean e = st.isEmpty();
int sz = st.size();
```

## Practice Problems

### 7.1 Valid Parentheses
String of `()[]{}`; return true if brackets close in the correct order. **Example:** `"({[]})" → true`, `"(]" → false`.

<details><summary>Solution (O(n))</summary>

```cpp
bool isValid(string s) {
    stack<char> st;
    for (char c : s) {
        if (c == '(' || c == '[' || c == '{') st.push(c);
        else {
            if (st.empty()) return false;
            char t = st.top(); st.pop();
            if ((c == ')' && t != '(') || (c == ']' && t != '[') || (c == '}' && t != '{')) return false;
        }
    }
    return st.empty();
}
```
```java
static boolean isValid(String s) {
    Deque<Character> st = new ArrayDeque<>();
    for (char c : s.toCharArray()) {
        if (c == '(' || c == '[' || c == '{') st.push(c);
        else {
            if (st.isEmpty()) return false;
            char t = st.pop();
            if ((c == ')' && t != '(') || (c == ']' && t != '[') || (c == '}' && t != '{')) return false;
        }
    }
    return st.isEmpty();
}
```
</details>

### 7.2 Min Stack (getMin in O(1))
Design a stack supporting push, pop, top, getMin all in O(1).

<details><summary>Solution (store pair: value + min so far)</summary>

```cpp
class MinStack {
    stack<pair<int,int>> st;   // {value, minSoFar}
public:
    void push(int x) { st.push({x, st.empty() ? x : min(x, st.top().second)}); }
    void pop() { st.pop(); }
    int top() { return st.top().first; }
    int getMin() { return st.top().second; }
};
```
```java
class MinStack {
    Deque<int[]> st = new ArrayDeque<>();   // {value, minSoFar}
    void push(int x) { st.push(new int[]{x, st.isEmpty() ? x : Math.min(x, st.peek()[1])}); }
    void pop() { st.pop(); }
    int top() { return st.peek()[0]; }
    int getMin() { return st.peek()[1]; }
}
```
</details>

### 7.3 Evaluate Reverse Polish Notation
**Example:** `["2","1","+","3","*"] → 9`.

<details><summary>Solution (O(n))</summary>

```cpp
int evalRPN(vector<string>& t) {
    stack<int> st;
    for (auto& s : t) {
        if (s == "+" || s == "-" || s == "*" || s == "/") {
            int b = st.top(); st.pop(); int a = st.top(); st.pop();
            if (s == "+") st.push(a + b); else if (s == "-") st.push(a - b);
            else if (s == "*") st.push(a * b); else st.push(a / b);
        } else st.push(stoi(s));
    }
    return st.top();
}
```
```java
static int evalRPN(String[] t) {
    Deque<Integer> st = new ArrayDeque<>();
    for (String s : t) {
        if (s.equals("+") || s.equals("-") || s.equals("*") || s.equals("/")) {
            int b = st.pop(), a = st.pop();
            switch (s) {
                case "+": st.push(a + b); break;
                case "-": st.push(a - b); break;
                case "*": st.push(a * b); break;
                default:  st.push(a / b);
            }
        } else st.push(Integer.parseInt(s));
    }
    return st.pop();
}
```
</details>

---

# 8. Queue / Deque

## Explanation
**FIFO** (First In, First Out). `enqueue`, `dequeue`, `front` are O(1).

**Variants**
- **Circular queue:** array with wrap-around indexes `(i+1) % cap` — reuses freed space.
- **Deque:** insert/remove at both ends in O(1) — key to the sliding-window maximum.
- **Priority queue:** see Heap (topic 16).

**Uses:** BFS, scheduling, buffering, level-order traversal, sliding window.

## Core Structure

**C++**
```cpp
queue<int> q;
q.push(1); q.push(2);
int f = q.front(); q.pop();

deque<int> dq;
dq.push_back(1); dq.push_front(0);
dq.pop_back(); dq.pop_front();

// Circular queue
class CircularQueue {
    vector<int> a; int head = 0, cnt = 0, cap;
public:
    CircularQueue(int k) : a(k), cap(k) {}
    bool enqueue(int x) { if (cnt == cap) return false; a[(head + cnt) % cap] = x; cnt++; return true; }
    bool dequeue() { if (!cnt) return false; head = (head + 1) % cap; cnt--; return true; }
    int front() { return cnt ? a[head] : -1; }
};
```

**Java**
```java
Queue<Integer> q = new LinkedList<>();     // or ArrayDeque
q.offer(1); q.offer(2);
int f = q.peek(); q.poll();

Deque<Integer> dq = new ArrayDeque<>();
dq.offerFirst(0); dq.offerLast(1);
dq.pollFirst(); dq.pollLast();

// Circular queue
class CircularQueue {
    int[] a; int head = 0, cnt = 0, cap;
    CircularQueue(int k) { a = new int[k]; cap = k; }
    boolean enqueue(int x) { if (cnt == cap) return false; a[(head + cnt) % cap] = x; cnt++; return true; }
    boolean dequeue() { if (cnt == 0) return false; head = (head + 1) % cap; cnt--; return true; }
    int front() { return cnt > 0 ? a[head] : -1; }
}
```

## Practice Problems

### 8.1 Implement Queue Using Two Stacks
Amortized O(1) per operation.

<details><summary>Solution</summary>

```cpp
class MyQueue {
    stack<int> in, out;
    void move() { if (out.empty()) while (!in.empty()) { out.push(in.top()); in.pop(); } }
public:
    void push(int x) { in.push(x); }
    int pop() { move(); int v = out.top(); out.pop(); return v; }
    int peek() { move(); return out.top(); }
    bool empty() { return in.empty() && out.empty(); }
};
```
```java
class MyQueue {
    Deque<Integer> in = new ArrayDeque<>(), out = new ArrayDeque<>();
    void move() { if (out.isEmpty()) while (!in.isEmpty()) out.push(in.pop()); }
    void push(int x) { in.push(x); }
    int pop() { move(); return out.pop(); }
    int peek() { move(); return out.peek(); }
    boolean empty() { return in.isEmpty() && out.isEmpty(); }
}
```
</details>

### 8.2 Sliding Window Maximum
**Example:** `nums=[1,3,-1,-3,5,3,6,7], k=3 → [3,3,5,5,6,7]`.
**Idea:** keep indices in a deque with decreasing values; front is the max.

<details><summary>Solution (O(n))</summary>

```cpp
vector<int> maxSlidingWindow(vector<int>& a, int k) {
    deque<int> dq; vector<int> res;
    for (int i = 0; i < a.size(); i++) {
        if (!dq.empty() && dq.front() <= i - k) dq.pop_front();
        while (!dq.empty() && a[dq.back()] < a[i]) dq.pop_back();
        dq.push_back(i);
        if (i >= k - 1) res.push_back(a[dq.front()]);
    }
    return res;
}
```
```java
static int[] maxSlidingWindow(int[] a, int k) {
    Deque<Integer> dq = new ArrayDeque<>();
    int[] res = new int[a.length - k + 1];
    for (int i = 0; i < a.length; i++) {
        if (!dq.isEmpty() && dq.peekFirst() <= i - k) dq.pollFirst();
        while (!dq.isEmpty() && a[dq.peekLast()] < a[i]) dq.pollLast();
        dq.offerLast(i);
        if (i >= k - 1) res[i - k + 1] = a[dq.peekFirst()];
    }
    return res;
}
```
</details>

### 8.3 Generate Binary Numbers from 1 to n
**Example:** `n=5 → 1,10,11,100,101`.

<details><summary>Solution (O(n))</summary>

```cpp
vector<string> genBinary(int n) {
    vector<string> res; queue<string> q; q.push("1");
    while (n--) {
        string s = q.front(); q.pop(); res.push_back(s);
        q.push(s + "0"); q.push(s + "1");
    }
    return res;
}
```
```java
static List<String> genBinary(int n) {
    List<String> res = new ArrayList<>(); Queue<String> q = new LinkedList<>(); q.offer("1");
    while (n-- > 0) {
        String s = q.poll(); res.add(s);
        q.offer(s + "0"); q.offer(s + "1");
    }
    return res;
}
```
</details>

---

# 9. Hashing

## Explanation
A **hash table** maps keys to values using a **hash function** that converts a key into an array index. Average **O(1)** insert/search/delete; worst case O(n) if many collisions.

**Collision handling**
- **Chaining:** each bucket holds a linked list (or tree) of entries.
- **Open addressing:** probe for the next free slot — linear, quadratic, double hashing.
- **Load factor** = entries / buckets; rehash (resize) when it gets high (Java default 0.75).

| Structure | C++ | Java | Ordered? |
|-----------|-----|------|----------|
| Hash map | `unordered_map` | `HashMap` | No |
| Hash set | `unordered_set` | `HashSet` | No |
| Sorted map/set | `map`, `set` (O(log n)) | `TreeMap`, `TreeSet` | Yes |

**Patterns:** frequency counting, "complement" lookup (Two Sum), grouping by a canonical key, prefix-sum + hashmap, sets for duplicates/visited.

## Core Structure

**C++**
```cpp
unordered_map<string, int> mp;
mp["apple"] = 3;
mp["apple"]++;
if (mp.count("apple")) cout << mp["apple"];
mp.erase("apple");
for (auto& [key, val] : mp) cout << key << " " << val << "\n";

unordered_set<int> st;  st.insert(5);  bool has = st.count(5);

// Simple chaining hash table
class HashTable {
    vector<list<pair<int,int>>> table; int size;
public:
    HashTable(int n = 101) : table(n), size(n) {}
    int h(int k) { return k % size; }
    void put(int k, int v) {
        for (auto& p : table[h(k)]) if (p.first == k) { p.second = v; return; }
        table[h(k)].push_back({k, v});
    }
    int get(int k) { for (auto& p : table[h(k)]) if (p.first == k) return p.second; return -1; }
};
```

**Java**
```java
Map<String, Integer> mp = new HashMap<>();
mp.put("apple", 3);
mp.put("apple", mp.getOrDefault("apple", 0) + 1);
mp.merge("pear", 1, Integer::sum);          // counting shortcut
if (mp.containsKey("apple")) System.out.println(mp.get("apple"));
mp.remove("apple");
for (Map.Entry<String,Integer> e : mp.entrySet()) System.out.println(e.getKey() + " " + e.getValue());

Set<Integer> st = new HashSet<>();  st.add(5);  boolean has = st.contains(5);
```

## Practice Problems

### 9.1 Two Sum
Return indices of two numbers adding to `target`. **Example:** `[2,7,11,15], 9 → [0,1]`.

<details><summary>Solution (O(n))</summary>

```cpp
vector<int> twoSum(vector<int>& a, int target) {
    unordered_map<int,int> seen;
    for (int i = 0; i < a.size(); i++) {
        if (seen.count(target - a[i])) return {seen[target - a[i]], i};
        seen[a[i]] = i;
    }
    return {};
}
```
```java
static int[] twoSum(int[] a, int target) {
    Map<Integer,Integer> seen = new HashMap<>();
    for (int i = 0; i < a.length; i++) {
        if (seen.containsKey(target - a[i])) return new int[]{seen.get(target - a[i]), i};
        seen.put(a[i], i);
    }
    return new int[]{};
}
```
</details>

### 9.2 Group Anagrams
**Example:** `["eat","tea","tan","ate","nat","bat"] → [["eat","tea","ate"],["tan","nat"],["bat"]]`.
**Idea:** sorted word is the key.

<details><summary>Solution (O(n·k log k))</summary>

```cpp
vector<vector<string>> groupAnagrams(vector<string>& strs) {
    unordered_map<string, vector<string>> mp;
    for (auto& s : strs) { string k = s; sort(k.begin(), k.end()); mp[k].push_back(s); }
    vector<vector<string>> res;
    for (auto& [k, v] : mp) res.push_back(v);
    return res;
}
```
```java
static List<List<String>> groupAnagrams(String[] strs) {
    Map<String, List<String>> mp = new HashMap<>();
    for (String s : strs) {
        char[] c = s.toCharArray(); Arrays.sort(c);
        mp.computeIfAbsent(new String(c), k -> new ArrayList<>()).add(s);
    }
    return new ArrayList<>(mp.values());
}
```
</details>

### 9.3 Longest Consecutive Sequence
**Example:** `[100,4,200,1,3,2] → 4` (1,2,3,4). Must be O(n).

<details><summary>Solution</summary>

```cpp
int longestConsecutive(vector<int>& a) {
    unordered_set<int> st(a.begin(), a.end()); int best = 0;
    for (int x : st) {
        if (st.count(x - 1)) continue;          // only start at sequence beginnings
        int cur = x, len = 1;
        while (st.count(cur + 1)) { cur++; len++; }
        best = max(best, len);
    }
    return best;
}
```
```java
static int longestConsecutive(int[] a) {
    Set<Integer> st = new HashSet<>(); for (int x : a) st.add(x);
    int best = 0;
    for (int x : st) {
        if (st.contains(x - 1)) continue;
        int cur = x, len = 1;
        while (st.contains(cur + 1)) { cur++; len++; }
        best = Math.max(best, len);
    }
    return best;
}
```
</details>

---

# 10. Searching

## Explanation
- **Linear search:** scan each element — O(n); works on any data.
- **Binary search:** on **sorted** (or monotonic) data, halve the range each step — **O(log n)**.
- **Binary search on the answer:** if a yes/no predicate is monotonic (`false…false true…true`), binary search the answer space (e.g., min speed, max capacity).
- Other: **Jump search** O(√n), **Interpolation search** O(log log n) on uniformly distributed data, **Exponential search** for unbounded arrays.

Avoid overflow: `mid = lo + (hi - lo) / 2`.

## Core Structure

**C++**
```cpp
int binarySearch(vector<int>& a, int target) {
    int lo = 0, hi = a.size() - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        if (a[mid] == target) return mid;
        else if (a[mid] < target) lo = mid + 1;
        else hi = mid - 1;
    }
    return -1;
}
// STL: lower_bound (first >= x), upper_bound (first > x), binary_search
auto it = lower_bound(a.begin(), a.end(), 5);

// Template: first index where predicate true
int firstTrue(int lo, int hi) {           // search in [lo, hi]
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (/* predicate(mid) */ true) hi = mid; else lo = mid + 1;
    }
    return lo;
}
```

**Java**
```java
static int binarySearch(int[] a, int target) {
    int lo = 0, hi = a.length - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        if (a[mid] == target) return mid;
        else if (a[mid] < target) lo = mid + 1;
        else hi = mid - 1;
    }
    return -1;
}
// Built-in: Arrays.binarySearch(a, key), Collections.binarySearch(list, key)
```

## Practice Problems

### 10.1 First and Last Position of Target
**Example:** `[5,7,7,8,8,10], 8 → [3,4]`.

<details><summary>Solution (O(log n))</summary>

```cpp
vector<int> searchRange(vector<int>& a, int t) {
    auto lo = lower_bound(a.begin(), a.end(), t);
    if (lo == a.end() || *lo != t) return {-1, -1};
    auto hi = upper_bound(a.begin(), a.end(), t);
    return {(int)(lo - a.begin()), (int)(hi - a.begin()) - 1};
}
```
```java
static int bound(int[] a, int t, boolean first) {
    int lo = 0, hi = a.length - 1, ans = -1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        if (a[mid] == t) { ans = mid; if (first) hi = mid - 1; else lo = mid + 1; }
        else if (a[mid] < t) lo = mid + 1; else hi = mid - 1;
    }
    return ans;
}
static int[] searchRange(int[] a, int t) { return new int[]{bound(a, t, true), bound(a, t, false)}; }
```
</details>

### 10.2 Search in Rotated Sorted Array
**Example:** `[4,5,6,7,0,1,2], 0 → 4`. **Idea:** one half is always sorted.

<details><summary>Solution (O(log n))</summary>

```cpp
int search(vector<int>& a, int t) {
    int lo = 0, hi = a.size() - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        if (a[mid] == t) return mid;
        if (a[lo] <= a[mid]) {                       // left half sorted
            if (a[lo] <= t && t < a[mid]) hi = mid - 1; else lo = mid + 1;
        } else {                                     // right half sorted
            if (a[mid] < t && t <= a[hi]) lo = mid + 1; else hi = mid - 1;
        }
    }
    return -1;
}
```
```java
static int search(int[] a, int t) {
    int lo = 0, hi = a.length - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        if (a[mid] == t) return mid;
        if (a[lo] <= a[mid]) {
            if (a[lo] <= t && t < a[mid]) hi = mid - 1; else lo = mid + 1;
        } else {
            if (a[mid] < t && t <= a[hi]) lo = mid + 1; else hi = mid - 1;
        }
    }
    return -1;
}
```
</details>

### 10.3 Integer Square Root (Binary Search on Answer)
**Example:** `x=8 → 2`.

<details><summary>Solution (O(log x))</summary>

```cpp
int mySqrt(int x) {
    long long lo = 0, hi = x, ans = 0;
    while (lo <= hi) {
        long long mid = lo + (hi - lo) / 2;
        if (mid * mid <= x) { ans = mid; lo = mid + 1; } else hi = mid - 1;
    }
    return (int)ans;
}
```
```java
static int mySqrt(int x) {
    long lo = 0, hi = x, ans = 0;
    while (lo <= hi) {
        long mid = lo + (hi - lo) / 2;
        if (mid * mid <= x) { ans = mid; lo = mid + 1; } else hi = mid - 1;
    }
    return (int) ans;
}
```
</details>

---

# 11. Sorting

## Explanation

| Algorithm | Best | Average | Worst | Space | Stable? |
|-----------|------|---------|-------|-------|---------|
| Bubble | O(n) | O(n²) | O(n²) | O(1) | Yes |
| Selection | O(n²) | O(n²) | O(n²) | O(1) | No |
| Insertion | O(n) | O(n²) | O(n²) | O(1) | Yes |
| Merge | O(n log n) | O(n log n) | O(n log n) | O(n) | Yes |
| Quick | O(n log n) | O(n log n) | O(n²) | O(log n) | No |
| Heap | O(n log n) | O(n log n) | O(n log n) | O(1) | No |
| Counting | O(n+k) | O(n+k) | O(n+k) | O(k) | Yes |
| Radix | O(d(n+k)) | | | O(n+k) | Yes |

- **Stable:** equal elements keep their original relative order.
- **Merge sort:** divide, sort halves, merge. **Quick sort:** pick pivot, partition, recurse. **Insertion sort** is great for small/nearly-sorted data.
- Built-ins: C++ `sort()` (introsort), Java `Arrays.sort(int[])` (dual-pivot quicksort), `Arrays.sort(Object[])`/`Collections.sort` (TimSort, stable).

## Core Structure

**C++**
```cpp
void insertionSort(vector<int>& a) {
    for (int i = 1; i < a.size(); i++) {
        int key = a[i], j = i - 1;
        while (j >= 0 && a[j] > key) { a[j + 1] = a[j]; j--; }
        a[j + 1] = key;
    }
}

void merge(vector<int>& a, int l, int m, int r) {
    vector<int> tmp; int i = l, j = m + 1;
    while (i <= m && j <= r) tmp.push_back(a[i] <= a[j] ? a[i++] : a[j++]);
    while (i <= m) tmp.push_back(a[i++]);
    while (j <= r) tmp.push_back(a[j++]);
    for (int k = 0; k < tmp.size(); k++) a[l + k] = tmp[k];
}
void mergeSort(vector<int>& a, int l, int r) {
    if (l >= r) return;
    int m = l + (r - l) / 2;
    mergeSort(a, l, m); mergeSort(a, m + 1, r); merge(a, l, m, r);
}

int partition(vector<int>& a, int lo, int hi) {      // Lomuto
    int pivot = a[hi], i = lo - 1;
    for (int j = lo; j < hi; j++) if (a[j] < pivot) swap(a[++i], a[j]);
    swap(a[i + 1], a[hi]);
    return i + 1;
}
void quickSort(vector<int>& a, int lo, int hi) {
    if (lo >= hi) return;
    int p = partition(a, lo, hi);
    quickSort(a, lo, p - 1); quickSort(a, p + 1, hi);
}

// Custom comparator
sort(v.begin(), v.end(), [](auto& x, auto& y) { return x > y; });   // descending
```

**Java**
```java
static void insertionSort(int[] a) {
    for (int i = 1; i < a.length; i++) {
        int key = a[i], j = i - 1;
        while (j >= 0 && a[j] > key) { a[j + 1] = a[j]; j--; }
        a[j + 1] = key;
    }
}

static void merge(int[] a, int l, int m, int r) {
    int[] tmp = new int[r - l + 1]; int i = l, j = m + 1, k = 0;
    while (i <= m && j <= r) tmp[k++] = a[i] <= a[j] ? a[i++] : a[j++];
    while (i <= m) tmp[k++] = a[i++];
    while (j <= r) tmp[k++] = a[j++];
    System.arraycopy(tmp, 0, a, l, tmp.length);
}
static void mergeSort(int[] a, int l, int r) {
    if (l >= r) return;
    int m = l + (r - l) / 2;
    mergeSort(a, l, m); mergeSort(a, m + 1, r); merge(a, l, m, r);
}

static int partition(int[] a, int lo, int hi) {
    int pivot = a[hi], i = lo - 1;
    for (int j = lo; j < hi; j++) if (a[j] < pivot) { i++; int t = a[i]; a[i] = a[j]; a[j] = t; }
    int t = a[i + 1]; a[i + 1] = a[hi]; a[hi] = t;
    return i + 1;
}
static void quickSort(int[] a, int lo, int hi) {
    if (lo >= hi) return;
    int p = partition(a, lo, hi);
    quickSort(a, lo, p - 1); quickSort(a, p + 1, hi);
}

// Custom comparator
Integer[] b = {3, 1, 2};
Arrays.sort(b, (x, y) -> y - x);          // descending (use Integer.compare to avoid overflow)
```

## Practice Problems

### 11.1 Merge Intervals
**Example:** `[[1,3],[2,6],[8,10],[15,18]] → [[1,6],[8,10],[15,18]]`.

<details><summary>Solution (O(n log n))</summary>

```cpp
vector<vector<int>> mergeIntervals(vector<vector<int>>& iv) {
    sort(iv.begin(), iv.end());
    vector<vector<int>> res;
    for (auto& cur : iv) {
        if (res.empty() || res.back()[1] < cur[0]) res.push_back(cur);
        else res.back()[1] = max(res.back()[1], cur[1]);
    }
    return res;
}
```
```java
static int[][] mergeIntervals(int[][] iv) {
    Arrays.sort(iv, (a, b) -> Integer.compare(a[0], b[0]));
    List<int[]> res = new ArrayList<>();
    for (int[] cur : iv) {
        if (res.isEmpty() || res.get(res.size() - 1)[1] < cur[0]) res.add(cur);
        else res.get(res.size() - 1)[1] = Math.max(res.get(res.size() - 1)[1], cur[1]);
    }
    return res.toArray(new int[0][]);
}
```
</details>

### 11.2 Sort Colors (Dutch National Flag)
Sort array of 0s, 1s, 2s in one pass. **Example:** `[2,0,2,1,1,0] → [0,0,1,1,2,2]`.

<details><summary>Solution (O(n), O(1))</summary>

```cpp
void sortColors(vector<int>& a) {
    int lo = 0, mid = 0, hi = a.size() - 1;
    while (mid <= hi) {
        if (a[mid] == 0) swap(a[lo++], a[mid++]);
        else if (a[mid] == 1) mid++;
        else swap(a[mid], a[hi--]);
    }
}
```
```java
static void sortColors(int[] a) {
    int lo = 0, mid = 0, hi = a.length - 1;
    while (mid <= hi) {
        if (a[mid] == 0) { int t = a[lo]; a[lo++] = a[mid]; a[mid++] = t; }
        else if (a[mid] == 1) mid++;
        else { int t = a[mid]; a[mid] = a[hi]; a[hi--] = t; }
    }
}
```
</details>

### 11.3 Count Inversions (merge sort)
Pairs `i<j` with `a[i] > a[j]`. **Example:** `[2,4,1,3,5] → 3`.

<details><summary>Solution (O(n log n))</summary>

```cpp
long long mergeCount(vector<int>& a, int l, int r) {
    if (l >= r) return 0;
    int m = l + (r - l) / 2;
    long long cnt = mergeCount(a, l, m) + mergeCount(a, m + 1, r);
    vector<int> tmp; int i = l, j = m + 1;
    while (i <= m && j <= r) {
        if (a[i] <= a[j]) tmp.push_back(a[i++]);
        else { tmp.push_back(a[j++]); cnt += m - i + 1; }   // all left remaining > a[j]
    }
    while (i <= m) tmp.push_back(a[i++]);
    while (j <= r) tmp.push_back(a[j++]);
    for (int k = 0; k < tmp.size(); k++) a[l + k] = tmp[k];
    return cnt;
}
```
```java
static long mergeCount(int[] a, int l, int r) {
    if (l >= r) return 0;
    int m = l + (r - l) / 2;
    long cnt = mergeCount(a, l, m) + mergeCount(a, m + 1, r);
    int[] tmp = new int[r - l + 1]; int i = l, j = m + 1, k = 0;
    while (i <= m && j <= r) {
        if (a[i] <= a[j]) tmp[k++] = a[i++];
        else { tmp[k++] = a[j++]; cnt += m - i + 1; }
    }
    while (i <= m) tmp[k++] = a[i++];
    while (j <= r) tmp[k++] = a[j++];
    System.arraycopy(tmp, 0, a, l, tmp.length);
    return cnt;
}
```
</details>

---

# 12. Two Pointers & Sliding Window

## Explanation
**Two pointers:** two indices move through data (from both ends, or one fast/one slow) to avoid O(n²) nested loops. Works well on **sorted** arrays, palindromes, partitioning, linked lists.

**Sliding window:** maintain a window `[l, r]` over an array/string and update the answer incrementally.
- **Fixed-size window:** add `a[r]`, remove `a[r-k]`.
- **Variable-size window:** expand `r`; while the window is invalid, shrink `l`.

## Core Structure

**C++**
```cpp
// Opposite-end two pointers (sorted array, pair with sum)
bool pairSum(vector<int>& a, int target) {
    int l = 0, r = a.size() - 1;
    while (l < r) {
        int s = a[l] + a[r];
        if (s == target) return true;
        s < target ? l++ : r--;
    }
    return false;
}

// Variable sliding window template
int slidingTemplate(vector<int>& a) {
    int l = 0, best = 0;
    for (int r = 0; r < a.size(); r++) {
        // add a[r] to window state
        while (/* window invalid */ false) { /* remove a[l] */ l++; }
        best = max(best, r - l + 1);
    }
    return best;
}
```
**Java**
```java
static boolean pairSum(int[] a, int target) {
    int l = 0, r = a.length - 1;
    while (l < r) {
        int s = a[l] + a[r];
        if (s == target) return true;
        if (s < target) l++; else r--;
    }
    return false;
}
```

## Practice Problems

### 12.1 Container With Most Water
`height[i]` are vertical lines; find two that hold the most water. **Example:** `[1,8,6,2,5,4,8,3,7] → 49`.

<details><summary>Solution (O(n))</summary>

```cpp
int maxArea(vector<int>& h) {
    int l = 0, r = h.size() - 1, best = 0;
    while (l < r) {
        best = max(best, min(h[l], h[r]) * (r - l));
        h[l] < h[r] ? l++ : r--;       // move the shorter wall
    }
    return best;
}
```
```java
static int maxArea(int[] h) {
    int l = 0, r = h.length - 1, best = 0;
    while (l < r) {
        best = Math.max(best, Math.min(h[l], h[r]) * (r - l));
        if (h[l] < h[r]) l++; else r--;
    }
    return best;
}
```
</details>

### 12.2 Longest Substring Without Repeating Characters
**Example:** `"abcabcbb" → 3` (`"abc"`).

<details><summary>Solution (O(n))</summary>

```cpp
int lengthOfLongestSubstring(string s) {
    vector<int> last(256, -1); int l = 0, best = 0;
    for (int r = 0; r < s.size(); r++) {
        if (last[s[r]] >= l) l = last[s[r]] + 1;
        last[s[r]] = r;
        best = max(best, r - l + 1);
    }
    return best;
}
```
```java
static int lengthOfLongestSubstring(String s) {
    int[] last = new int[256]; Arrays.fill(last, -1);
    int l = 0, best = 0;
    for (int r = 0; r < s.length(); r++) {
        char c = s.charAt(r);
        if (last[c] >= l) l = last[c] + 1;
        last[c] = r;
        best = Math.max(best, r - l + 1);
    }
    return best;
}
```
</details>

### 12.3 Minimum Size Subarray Sum
Shortest subarray (positive ints) with sum ≥ `target`. **Example:** `target=7, [2,3,1,2,4,3] → 2` (`[4,3]`).

<details><summary>Solution (O(n))</summary>

```cpp
int minSubArrayLen(int target, vector<int>& a) {
    int l = 0, sum = 0, best = INT_MAX;
    for (int r = 0; r < a.size(); r++) {
        sum += a[r];
        while (sum >= target) { best = min(best, r - l + 1); sum -= a[l++]; }
    }
    return best == INT_MAX ? 0 : best;
}
```
```java
static int minSubArrayLen(int target, int[] a) {
    int l = 0, sum = 0, best = Integer.MAX_VALUE;
    for (int r = 0; r < a.length; r++) {
        sum += a[r];
        while (sum >= target) { best = Math.min(best, r - l + 1); sum -= a[l++]; }
    }
    return best == Integer.MAX_VALUE ? 0 : best;
}
```
</details>

---

# 13. Prefix Sum & Difference Array

## Explanation
**Prefix sum:** `pre[i] = a[0] + … + a[i-1]`. Then sum of `[l, r]` = `pre[r+1] − pre[l]` in **O(1)** after O(n) preprocessing.
**2D prefix sum:** sum of a rectangle in O(1).
**Difference array:** to add `v` to range `[l, r]` in O(1): `diff[l] += v; diff[r+1] -= v`; rebuild with a prefix sum at the end.
**Prefix + HashMap:** count subarrays with a given sum.

## Core Structure

**C++**
```cpp
vector<int> pre(n + 1, 0);
for (int i = 0; i < n; i++) pre[i + 1] = pre[i] + a[i];
int rangeSum = pre[r + 1] - pre[l];

// Difference array: range update
vector<int> diff(n + 1, 0);
diff[l] += v; diff[r + 1] -= v;
for (int i = 1; i < n; i++) diff[i] += diff[i - 1];   // final values

// 2D prefix: P[i+1][j+1] = a[i][j] + P[i][j+1] + P[i+1][j] - P[i][j]
```
**Java**
```java
int[] pre = new int[n + 1];
for (int i = 0; i < n; i++) pre[i + 1] = pre[i] + a[i];
int rangeSum = pre[r + 1] - pre[l];

int[] diff = new int[n + 1];
diff[l] += v; diff[r + 1] -= v;
for (int i = 1; i < n; i++) diff[i] += diff[i - 1];
```

## Practice Problems

### 13.1 Range Sum Query (immutable)
Support many `sum(l, r)` queries. **Example:** `[-2,0,3,-5,2,-1], sum(0,2)=1, sum(2,5)=-1`.

<details><summary>Solution (O(n) build, O(1) query)</summary>

```cpp
class NumArray {
    vector<int> pre;
public:
    NumArray(vector<int>& a) : pre(a.size() + 1, 0) { for (int i = 0; i < a.size(); i++) pre[i+1] = pre[i] + a[i]; }
    int sumRange(int l, int r) { return pre[r + 1] - pre[l]; }
};
```
```java
class NumArray {
    int[] pre;
    NumArray(int[] a) { pre = new int[a.length + 1]; for (int i = 0; i < a.length; i++) pre[i+1] = pre[i] + a[i]; }
    int sumRange(int l, int r) { return pre[r + 1] - pre[l]; }
}
```
</details>

### 13.2 Subarray Sum Equals K
Count subarrays with sum `k` (negatives allowed). **Example:** `[1,1,1], k=2 → 2`.

<details><summary>Solution (O(n))</summary>

```cpp
int subarraySum(vector<int>& a, int k) {
    unordered_map<int,int> cnt; cnt[0] = 1;
    int sum = 0, res = 0;
    for (int x : a) {
        sum += x;
        if (cnt.count(sum - k)) res += cnt[sum - k];
        cnt[sum]++;
    }
    return res;
}
```
```java
static int subarraySum(int[] a, int k) {
    Map<Integer,Integer> cnt = new HashMap<>(); cnt.put(0, 1);
    int sum = 0, res = 0;
    for (int x : a) {
        sum += x;
        res += cnt.getOrDefault(sum - k, 0);
        cnt.merge(sum, 1, Integer::sum);
    }
    return res;
}
```
</details>

### 13.3 Product of Array Except Self (no division)
**Example:** `[1,2,3,4] → [24,12,8,6]`.

<details><summary>Solution (prefix × suffix, O(n))</summary>

```cpp
vector<int> productExceptSelf(vector<int>& a) {
    int n = a.size(); vector<int> res(n, 1);
    for (int i = 1; i < n; i++) res[i] = res[i-1] * a[i-1];     // prefix products
    int suf = 1;
    for (int i = n - 1; i >= 0; i--) { res[i] *= suf; suf *= a[i]; }
    return res;
}
```
```java
static int[] productExceptSelf(int[] a) {
    int n = a.length; int[] res = new int[n]; res[0] = 1;
    for (int i = 1; i < n; i++) res[i] = res[i-1] * a[i-1];
    int suf = 1;
    for (int i = n - 1; i >= 0; i--) { res[i] *= suf; suf *= a[i]; }
    return res;
}
```
</details>

---

# 14. Binary Trees

## Explanation
A **tree** is a hierarchical structure: one **root**, each node has children, no cycles. In a **binary tree** each node has at most 2 children (left, right).

**Terms:** root, leaf, parent/child, depth (root→node), height (node→deepest leaf), level, subtree.
**Types:** Full (0 or 2 children) • Complete (all levels filled except last, filled left→right; used in heaps) • Perfect • Balanced (height O(log n)) • Skewed.

**Traversals**
- **DFS:** Preorder (Root, L, R) • Inorder (L, Root, R) • Postorder (L, R, Root)
- **BFS:** Level order (queue)

All traversals are O(n) time; O(h) space (h = height).

## Core Structure

**C++**
```cpp
struct TreeNode {
    int val; TreeNode *left, *right;
    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
};

void preorder(TreeNode* r)  { if (!r) return; cout << r->val << " "; preorder(r->left); preorder(r->right); }
void inorder(TreeNode* r)   { if (!r) return; inorder(r->left); cout << r->val << " "; inorder(r->right); }
void postorder(TreeNode* r) { if (!r) return; postorder(r->left); postorder(r->right); cout << r->val << " "; }

vector<vector<int>> levelOrder(TreeNode* root) {
    vector<vector<int>> res; if (!root) return res;
    queue<TreeNode*> q; q.push(root);
    while (!q.empty()) {
        int sz = q.size(); vector<int> level;
        while (sz--) {
            TreeNode* n = q.front(); q.pop(); level.push_back(n->val);
            if (n->left) q.push(n->left);
            if (n->right) q.push(n->right);
        }
        res.push_back(level);
    }
    return res;
}

int height(TreeNode* r) { return r ? 1 + max(height(r->left), height(r->right)) : 0; }

// Iterative inorder
vector<int> inorderIter(TreeNode* root) {
    vector<int> res; stack<TreeNode*> st; TreeNode* cur = root;
    while (cur || !st.empty()) {
        while (cur) { st.push(cur); cur = cur->left; }
        cur = st.top(); st.pop(); res.push_back(cur->val); cur = cur->right;
    }
    return res;
}
```

**Java**
```java
class TreeNode {
    int val; TreeNode left, right;
    TreeNode(int x) { val = x; }
}

static void inorder(TreeNode r) { if (r == null) return; inorder(r.left); System.out.print(r.val + " "); inorder(r.right); }

static List<List<Integer>> levelOrder(TreeNode root) {
    List<List<Integer>> res = new ArrayList<>(); if (root == null) return res;
    Queue<TreeNode> q = new LinkedList<>(); q.offer(root);
    while (!q.isEmpty()) {
        int sz = q.size(); List<Integer> level = new ArrayList<>();
        while (sz-- > 0) {
            TreeNode n = q.poll(); level.add(n.val);
            if (n.left != null) q.offer(n.left);
            if (n.right != null) q.offer(n.right);
        }
        res.add(level);
    }
    return res;
}

static int height(TreeNode r) { return r == null ? 0 : 1 + Math.max(height(r.left), height(r.right)); }

static List<Integer> inorderIter(TreeNode root) {
    List<Integer> res = new ArrayList<>(); Deque<TreeNode> st = new ArrayDeque<>(); TreeNode cur = root;
    while (cur != null || !st.isEmpty()) {
        while (cur != null) { st.push(cur); cur = cur.left; }
        cur = st.pop(); res.add(cur.val); cur = cur.right;
    }
    return res;
}
```

## Practice Problems

### 14.1 Diameter of Binary Tree
Longest path (in edges) between any two nodes. **Example:** tree `[1,2,3,4,5] → 3`.

<details><summary>Solution (O(n))</summary>

```cpp
int best = 0;
int depth(TreeNode* r) {
    if (!r) return 0;
    int l = depth(r->left), rt = depth(r->right);
    best = max(best, l + rt);
    return 1 + max(l, rt);
}
int diameter(TreeNode* root) { best = 0; depth(root); return best; }
```
```java
static int best = 0;
static int depth(TreeNode r) {
    if (r == null) return 0;
    int l = depth(r.left), rt = depth(r.right);
    best = Math.max(best, l + rt);
    return 1 + Math.max(l, rt);
}
static int diameter(TreeNode root) { best = 0; depth(root); return best; }
```
</details>

### 14.2 Binary Tree Level Order / Right Side View
Return the nodes visible from the right side. **Example:** `[1,2,3,null,5,null,4] → [1,3,4]`.

<details><summary>Solution (BFS, last node per level)</summary>

```cpp
vector<int> rightSideView(TreeNode* root) {
    vector<int> res; if (!root) return res;
    queue<TreeNode*> q; q.push(root);
    while (!q.empty()) {
        int sz = q.size();
        for (int i = 0; i < sz; i++) {
            TreeNode* n = q.front(); q.pop();
            if (i == sz - 1) res.push_back(n->val);
            if (n->left) q.push(n->left);
            if (n->right) q.push(n->right);
        }
    }
    return res;
}
```
```java
static List<Integer> rightSideView(TreeNode root) {
    List<Integer> res = new ArrayList<>(); if (root == null) return res;
    Queue<TreeNode> q = new LinkedList<>(); q.offer(root);
    while (!q.isEmpty()) {
        int sz = q.size();
        for (int i = 0; i < sz; i++) {
            TreeNode n = q.poll();
            if (i == sz - 1) res.add(n.val);
            if (n.left != null) q.offer(n.left);
            if (n.right != null) q.offer(n.right);
        }
    }
    return res;
}
```
</details>

### 14.3 Lowest Common Ancestor (Binary Tree)
**Example:** tree `[3,5,1,6,2,0,8]`, p=5, q=1 → `3`.

<details><summary>Solution (O(n))</summary>

```cpp
TreeNode* lca(TreeNode* root, TreeNode* p, TreeNode* q) {
    if (!root || root == p || root == q) return root;
    TreeNode* L = lca(root->left, p, q);
    TreeNode* R = lca(root->right, p, q);
    if (L && R) return root;      // p and q on different sides
    return L ? L : R;
}
```
```java
static TreeNode lca(TreeNode root, TreeNode p, TreeNode q) {
    if (root == null || root == p || root == q) return root;
    TreeNode L = lca(root.left, p, q), R = lca(root.right, p, q);
    if (L != null && R != null) return root;
    return L != null ? L : R;
}
```
</details>

---

# 15. Binary Search Tree (BST)

## Explanation
A BST keeps the invariant: **all values in the left subtree < node < all values in the right subtree**. Inorder traversal gives sorted order.

| Operation | Average | Worst (skewed) |
|-----------|---------|----------------|
| Search / Insert / Delete | O(log n) | O(n) |

**Delete cases:** leaf → remove; one child → replace by the child; two children → replace value with **inorder successor** (min of right subtree), then delete the successor.
Self-balancing BSTs (AVL, Red-Black) guarantee O(log n) — see topic 29. C++ `set/map` and Java `TreeSet/TreeMap` are balanced BSTs.

## Core Structure

**C++**
```cpp
TreeNode* insert(TreeNode* root, int v) {
    if (!root) return new TreeNode(v);
    if (v < root->val) root->left = insert(root->left, v);
    else if (v > root->val) root->right = insert(root->right, v);
    return root;
}
bool search(TreeNode* root, int v) {
    if (!root) return false;
    if (root->val == v) return true;
    return v < root->val ? search(root->left, v) : search(root->right, v);
}
TreeNode* minNode(TreeNode* r) { while (r->left) r = r->left; return r; }
TreeNode* deleteNode(TreeNode* root, int key) {
    if (!root) return nullptr;
    if (key < root->val) root->left = deleteNode(root->left, key);
    else if (key > root->val) root->right = deleteNode(root->right, key);
    else {
        if (!root->left) return root->right;
        if (!root->right) return root->left;
        TreeNode* s = minNode(root->right);
        root->val = s->val;
        root->right = deleteNode(root->right, s->val);
    }
    return root;
}
```

**Java**
```java
static TreeNode insert(TreeNode root, int v) {
    if (root == null) return new TreeNode(v);
    if (v < root.val) root.left = insert(root.left, v);
    else if (v > root.val) root.right = insert(root.right, v);
    return root;
}
static boolean search(TreeNode root, int v) {
    if (root == null) return false;
    if (root.val == v) return true;
    return v < root.val ? search(root.left, v) : search(root.right, v);
}
static TreeNode minNode(TreeNode r) { while (r.left != null) r = r.left; return r; }
static TreeNode deleteNode(TreeNode root, int key) {
    if (root == null) return null;
    if (key < root.val) root.left = deleteNode(root.left, key);
    else if (key > root.val) root.right = deleteNode(root.right, key);
    else {
        if (root.left == null) return root.right;
        if (root.right == null) return root.left;
        TreeNode s = minNode(root.right);
        root.val = s.val;
        root.right = deleteNode(root.right, s.val);
    }
    return root;
}
```

## Practice Problems

### 15.1 Validate Binary Search Tree
**Example:** `[2,1,3] → true`, `[5,1,4,null,null,3,6] → false`.

<details><summary>Solution (min/max bounds, O(n))</summary>

```cpp
bool valid(TreeNode* r, long long lo, long long hi) {
    if (!r) return true;
    if (r->val <= lo || r->val >= hi) return false;
    return valid(r->left, lo, r->val) && valid(r->right, r->val, hi);
}
bool isValidBST(TreeNode* root) { return valid(root, LLONG_MIN, LLONG_MAX); }
```
```java
static boolean valid(TreeNode r, long lo, long hi) {
    if (r == null) return true;
    if (r.val <= lo || r.val >= hi) return false;
    return valid(r.left, lo, r.val) && valid(r.right, r.val, hi);
}
static boolean isValidBST(TreeNode root) { return valid(root, Long.MIN_VALUE, Long.MAX_VALUE); }
```
</details>

### 15.2 Kth Smallest Element in a BST
**Example:** `[3,1,4,null,2], k=1 → 1`.

<details><summary>Solution (iterative inorder, O(h + k))</summary>

```cpp
int kthSmallest(TreeNode* root, int k) {
    stack<TreeNode*> st; TreeNode* cur = root;
    while (cur || !st.empty()) {
        while (cur) { st.push(cur); cur = cur->left; }
        cur = st.top(); st.pop();
        if (--k == 0) return cur->val;
        cur = cur->right;
    }
    return -1;
}
```
```java
static int kthSmallest(TreeNode root, int k) {
    Deque<TreeNode> st = new ArrayDeque<>(); TreeNode cur = root;
    while (cur != null || !st.isEmpty()) {
        while (cur != null) { st.push(cur); cur = cur.left; }
        cur = st.pop();
        if (--k == 0) return cur.val;
        cur = cur.right;
    }
    return -1;
}
```
</details>

### 15.3 Sorted Array to Height-Balanced BST
**Example:** `[-10,-3,0,5,9] → [0,-3,9,-10,null,5]`.

<details><summary>Solution (pick middle as root, O(n))</summary>

```cpp
TreeNode* build(vector<int>& a, int l, int r) {
    if (l > r) return nullptr;
    int m = l + (r - l) / 2;
    TreeNode* n = new TreeNode(a[m]);
    n->left = build(a, l, m - 1); n->right = build(a, m + 1, r);
    return n;
}
```
```java
static TreeNode build(int[] a, int l, int r) {
    if (l > r) return null;
    int m = l + (r - l) / 2;
    TreeNode n = new TreeNode(a[m]);
    n.left = build(a, l, m - 1); n.right = build(a, m + 1, r);
    return n;
}
```
</details>

---

# 16. Heap / Priority Queue

## Explanation
A **binary heap** is a **complete binary tree** stored in an array satisfying the heap property:
- **Min-heap:** parent ≤ children (root = minimum)
- **Max-heap:** parent ≥ children (root = maximum)

For index `i` (0-based): parent `(i-1)/2`, left `2i+1`, right `2i+2`.

| Operation | Time |
|-----------|------|
| Peek top | O(1) |
| Insert (sift up) | O(log n) |
| Remove top (sift down) | O(log n) |
| Build heap (heapify) | **O(n)** |
| Heap sort | O(n log n) |

**Patterns:** top-K elements, K-way merge, running median (two heaps), scheduling, Dijkstra, Huffman coding.

## Core Structure

**C++**
```cpp
priority_queue<int> maxH;                                  // max-heap by default
priority_queue<int, vector<int>, greater<int>> minH;       // min-heap
minH.push(5); int top = minH.top(); minH.pop();

// Custom comparator: pair<dist, node>, smallest dist first
priority_queue<pair<int,int>, vector<pair<int,int>>, greater<>> pq;

// Manual min-heap
class MinHeap {
    vector<int> h;
    void up(int i) { while (i > 0 && h[(i-1)/2] > h[i]) { swap(h[(i-1)/2], h[i]); i = (i-1)/2; } }
    void down(int i) {
        int n = h.size();
        while (true) {
            int l = 2*i+1, r = 2*i+2, s = i;
            if (l < n && h[l] < h[s]) s = l;
            if (r < n && h[r] < h[s]) s = r;
            if (s == i) break;
            swap(h[i], h[s]); i = s;
        }
    }
public:
    void push(int x) { h.push_back(x); up(h.size() - 1); }
    int top() { return h[0]; }
    void pop() { h[0] = h.back(); h.pop_back(); if (!h.empty()) down(0); }
    bool empty() { return h.empty(); }
};
```

**Java**
```java
PriorityQueue<Integer> minH = new PriorityQueue<>();                          // min-heap
PriorityQueue<Integer> maxH = new PriorityQueue<>(Collections.reverseOrder()); // max-heap
minH.offer(5); int top = minH.peek(); minH.poll();

// Custom: int[]{dist, node}
PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> Integer.compare(a[0], b[0]));

// Manual min-heap
class MinHeap {
    int[] h = new int[1000]; int n = 0;
    void swap(int i, int j) { int t = h[i]; h[i] = h[j]; h[j] = t; }
    void push(int x) {
        h[n] = x; int i = n++;
        while (i > 0 && h[(i-1)/2] > h[i]) { swap(i, (i-1)/2); i = (i-1)/2; }
    }
    int pop() {
        int res = h[0]; h[0] = h[--n]; int i = 0;
        while (true) {
            int l = 2*i+1, r = 2*i+2, s = i;
            if (l < n && h[l] < h[s]) s = l;
            if (r < n && h[r] < h[s]) s = r;
            if (s == i) break;
            swap(i, s); i = s;
        }
        return res;
    }
}
```

## Practice Problems

### 16.1 Kth Largest Element in an Array
**Example:** `[3,2,1,5,6,4], k=2 → 5`.

<details><summary>Solution (min-heap of size k, O(n log k))</summary>

```cpp
int findKthLargest(vector<int>& a, int k) {
    priority_queue<int, vector<int>, greater<int>> pq;
    for (int x : a) { pq.push(x); if (pq.size() > k) pq.pop(); }
    return pq.top();
}
```
```java
static int findKthLargest(int[] a, int k) {
    PriorityQueue<Integer> pq = new PriorityQueue<>();
    for (int x : a) { pq.offer(x); if (pq.size() > k) pq.poll(); }
    return pq.peek();
}
```
</details>

### 16.2 Top K Frequent Elements
**Example:** `[1,1,1,2,2,3], k=2 → [1,2]`.

<details><summary>Solution (O(n log k))</summary>

```cpp
vector<int> topKFrequent(vector<int>& a, int k) {
    unordered_map<int,int> freq; for (int x : a) freq[x]++;
    priority_queue<pair<int,int>, vector<pair<int,int>>, greater<>> pq;   // {freq, value}
    for (auto& [v, f] : freq) { pq.push({f, v}); if (pq.size() > k) pq.pop(); }
    vector<int> res; while (!pq.empty()) { res.push_back(pq.top().second); pq.pop(); }
    return res;
}
```
```java
static int[] topKFrequent(int[] a, int k) {
    Map<Integer,Integer> freq = new HashMap<>();
    for (int x : a) freq.merge(x, 1, Integer::sum);
    PriorityQueue<int[]> pq = new PriorityQueue<>((x, y) -> x[0] - y[0]);   // {freq, value}
    for (var e : freq.entrySet()) { pq.offer(new int[]{e.getValue(), e.getKey()}); if (pq.size() > k) pq.poll(); }
    int[] res = new int[k]; for (int i = 0; i < k; i++) res[i] = pq.poll()[1];
    return res;
}
```
</details>

### 16.3 Merge K Sorted Lists
**Example:** `[[1,4,5],[1,3,4],[2,6]] → 1→1→2→3→4→4→5→6`.

<details><summary>Solution (O(N log k))</summary>

```cpp
ListNode* mergeKLists(vector<ListNode*>& lists) {
    auto cmp = [](ListNode* a, ListNode* b) { return a->val > b->val; };
    priority_queue<ListNode*, vector<ListNode*>, decltype(cmp)> pq(cmp);
    for (auto l : lists) if (l) pq.push(l);
    ListNode dummy(0), *t = &dummy;
    while (!pq.empty()) {
        ListNode* n = pq.top(); pq.pop();
        t->next = n; t = n;
        if (n->next) pq.push(n->next);
    }
    return dummy.next;
}
```
```java
static ListNode mergeKLists(ListNode[] lists) {
    PriorityQueue<ListNode> pq = new PriorityQueue<>((a, b) -> a.val - b.val);
    for (ListNode l : lists) if (l != null) pq.offer(l);
    ListNode dummy = new ListNode(0), t = dummy;
    while (!pq.isEmpty()) {
        ListNode n = pq.poll();
        t.next = n; t = n;
        if (n.next != null) pq.offer(n.next);
    }
    return dummy.next;
}
```
</details>

---

# 17. Trie (Prefix Tree)

## Explanation
A **trie** stores strings character by character along tree edges; each node has up to 26 (or alphabet-size) children and an `isEnd` flag. Insert/search/prefix lookup take **O(L)** where L = word length, independent of the number of words.

**Uses:** autocomplete, spell checker, prefix counting, longest common prefix, IP routing, word games, binary trie for max-XOR.
**Trade-off:** fast prefix operations, but memory O(total chars × alphabet).

## Core Structure

**C++**
```cpp
struct TrieNode {
    TrieNode* ch[26] = {};
    bool isEnd = false;
    int pass = 0;                 // how many words pass through this node (prefix count)
};
class Trie {
    TrieNode* root = new TrieNode();
public:
    void insert(const string& w) {
        TrieNode* cur = root;
        for (char c : w) {
            int i = c - 'a';
            if (!cur->ch[i]) cur->ch[i] = new TrieNode();
            cur = cur->ch[i]; cur->pass++;
        }
        cur->isEnd = true;
    }
    bool search(const string& w) { TrieNode* n = find(w); return n && n->isEnd; }
    bool startsWith(const string& p) { return find(p) != nullptr; }
    int countPrefix(const string& p) { TrieNode* n = find(p); return n ? n->pass : 0; }
private:
    TrieNode* find(const string& s) {
        TrieNode* cur = root;
        for (char c : s) { cur = cur->ch[c - 'a']; if (!cur) return nullptr; }
        return cur;
    }
};
```

**Java**
```java
class TrieNode {
    TrieNode[] ch = new TrieNode[26];
    boolean isEnd; int pass;
}
class Trie {
    TrieNode root = new TrieNode();
    void insert(String w) {
        TrieNode cur = root;
        for (char c : w.toCharArray()) {
            int i = c - 'a';
            if (cur.ch[i] == null) cur.ch[i] = new TrieNode();
            cur = cur.ch[i]; cur.pass++;
        }
        cur.isEnd = true;
    }
    TrieNode find(String s) {
        TrieNode cur = root;
        for (char c : s.toCharArray()) { cur = cur.ch[c - 'a']; if (cur == null) return null; }
        return cur;
    }
    boolean search(String w) { TrieNode n = find(w); return n != null && n.isEnd; }
    boolean startsWith(String p) { return find(p) != null; }
    int countPrefix(String p) { TrieNode n = find(p); return n == null ? 0 : n.pass; }
}
```

## Practice Problems

### 17.1 Count Words With a Given Prefix
**Example:** insert `apple, app, apply, bat`; `countPrefix("app") → 3`.

<details><summary>Solution (uses the `pass` counter above, O(L))</summary>

```cpp
// After inserting all words:  trie.countPrefix("app")  -> 3
```
```java
// After inserting all words:  trie.countPrefix("app")  -> 3
```
The `pass` counter is incremented on each node during `insert`, so the node reached by the prefix stores the answer.
</details>

### 17.2 Design Add and Search Words (supports `.` wildcard)
**Example:** add `bad, dad, mad`; `search("pad") → false`, `search(".ad") → true`, `search("b..") → true`.

<details><summary>Solution (DFS on '.' , worst O(26^L))</summary>

```cpp
bool dfs(TrieNode* n, const string& w, int i) {
    if (!n) return false;
    if (i == w.size()) return n->isEnd;
    if (w[i] == '.') {
        for (auto c : n->ch) if (c && dfs(c, w, i + 1)) return true;
        return false;
    }
    return dfs(n->ch[w[i] - 'a'], w, i + 1);
}
```
```java
static boolean dfs(TrieNode n, String w, int i) {
    if (n == null) return false;
    if (i == w.length()) return n.isEnd;
    if (w.charAt(i) == '.') {
        for (TrieNode c : n.ch) if (c != null && dfs(c, w, i + 1)) return true;
        return false;
    }
    return dfs(n.ch[w.charAt(i) - 'a'], w, i + 1);
}
```
</details>

### 17.3 Longest Common Prefix Using a Trie
**Example:** `["flower","flow","flight"] → "fl"`. Walk from the root while the node has exactly one child and is not a word end.

<details><summary>Solution (O(total chars))</summary>

```cpp
string lcp(vector<string>& strs) {
    Trie t; for (auto& s : strs) t.insert(s);          // use TrieNode from above (make root accessible)
    // Walk: while node has exactly 1 child and !isEnd, append that char.
    return "";                                          // see approach in comments / implement with root access
}
```
Standalone version:
```cpp
string lcp2(vector<string>& strs) {
    TrieNode* root = new TrieNode();
    for (auto& w : strs) {
        TrieNode* cur = root;
        for (char c : w) { int i = c - 'a'; if (!cur->ch[i]) cur->ch[i] = new TrieNode(); cur = cur->ch[i]; }
        cur->isEnd = true;
    }
    string res; TrieNode* cur = root;
    while (true) {
        int cnt = 0, idx = -1;
        for (int i = 0; i < 26; i++) if (cur->ch[i]) { cnt++; idx = i; }
        if (cnt != 1 || cur->isEnd) break;
        res += char('a' + idx); cur = cur->ch[idx];
    }
    return res;
}
```
```java
static String lcp(String[] strs) {
    TrieNode root = new TrieNode();
    for (String w : strs) {
        TrieNode cur = root;
        for (char c : w.toCharArray()) { int i = c - 'a'; if (cur.ch[i] == null) cur.ch[i] = new TrieNode(); cur = cur.ch[i]; }
        cur.isEnd = true;
    }
    StringBuilder res = new StringBuilder(); TrieNode cur = root;
    while (true) {
        int cnt = 0, idx = -1;
        for (int i = 0; i < 26; i++) if (cur.ch[i] != null) { cnt++; idx = i; }
        if (cnt != 1 || cur.isEnd) break;
        res.append((char) ('a' + idx)); cur = cur.ch[idx];
    }
    return res.toString();
}
```
</details>

---

# 18. Graphs (BFS / DFS)

## Explanation
A **graph** G = (V, E): vertices connected by edges. Edges can be **directed/undirected**, **weighted/unweighted**. Special graphs: tree, DAG (directed acyclic), complete, bipartite, connected/disconnected.

**Representations**
| | Adjacency Matrix | Adjacency List |
|---|---|---|
| Space | O(V²) | O(V + E) |
| Check edge (u,v) | O(1) | O(deg) |
| Iterate neighbors | O(V) | O(deg) |
| Best for | dense graphs | sparse graphs (most problems) |

**Traversals** (both O(V + E))
- **BFS** (queue): level by level → **shortest path in unweighted graphs**.
- **DFS** (stack/recursion): go deep first → cycles, components, topological sort, backtracking.

**Common problems:** connected components, cycle detection, bipartite check, flood fill / grid problems (4 or 8 directions), shortest path.

## Core Structure

**C++**
```cpp
int n = 6;
vector<vector<int>> adj(n);
void addEdge(int u, int v) { adj[u].push_back(v); adj[v].push_back(u); }  // undirected
// Weighted: vector<vector<pair<int,int>>> adj; adj[u].push_back({v, w});

void bfs(int src) {
    vector<bool> vis(n, false); queue<int> q;
    vis[src] = true; q.push(src);
    while (!q.empty()) {
        int u = q.front(); q.pop();
        cout << u << " ";
        for (int v : adj[u]) if (!vis[v]) { vis[v] = true; q.push(v); }
    }
}

void dfs(int u, vector<bool>& vis) {
    vis[u] = true; cout << u << " ";
    for (int v : adj[u]) if (!vis[v]) dfs(v, vis);
}

// Grid directions
int dr[4] = {1, -1, 0, 0}, dc[4] = {0, 0, 1, -1};
```

**Java**
```java
static int n = 6;
static List<List<Integer>> adj = new ArrayList<>();
static void init() { for (int i = 0; i < n; i++) adj.add(new ArrayList<>()); }
static void addEdge(int u, int v) { adj.get(u).add(v); adj.get(v).add(u); }

static void bfs(int src) {
    boolean[] vis = new boolean[n]; Queue<Integer> q = new LinkedList<>();
    vis[src] = true; q.offer(src);
    while (!q.isEmpty()) {
        int u = q.poll(); System.out.print(u + " ");
        for (int v : adj.get(u)) if (!vis[v]) { vis[v] = true; q.offer(v); }
    }
}

static void dfs(int u, boolean[] vis) {
    vis[u] = true; System.out.print(u + " ");
    for (int v : adj.get(u)) if (!vis[v]) dfs(v, vis);
}

static int[] dr = {1, -1, 0, 0}, dc = {0, 0, 1, -1};
```

## Practice Problems

### 18.1 Number of Islands
Grid of `'1'` (land) and `'0'` (water); count islands (4-directional). **Example:** `11000/11000/00100/00011 → 3`.

<details><summary>Solution (DFS flood fill, O(R·C))</summary>

```cpp
void sink(vector<vector<char>>& g, int r, int c) {
    if (r < 0 || c < 0 || r >= g.size() || c >= g[0].size() || g[r][c] != '1') return;
    g[r][c] = '0';
    sink(g, r+1, c); sink(g, r-1, c); sink(g, r, c+1); sink(g, r, c-1);
}
int numIslands(vector<vector<char>>& g) {
    int cnt = 0;
    for (int i = 0; i < g.size(); i++)
        for (int j = 0; j < g[0].size(); j++)
            if (g[i][j] == '1') { cnt++; sink(g, i, j); }
    return cnt;
}
```
```java
static void sink(char[][] g, int r, int c) {
    if (r < 0 || c < 0 || r >= g.length || c >= g[0].length || g[r][c] != '1') return;
    g[r][c] = '0';
    sink(g, r+1, c); sink(g, r-1, c); sink(g, r, c+1); sink(g, r, c-1);
}
static int numIslands(char[][] g) {
    int cnt = 0;
    for (int i = 0; i < g.length; i++)
        for (int j = 0; j < g[0].length; j++)
            if (g[i][j] == '1') { cnt++; sink(g, i, j); }
    return cnt;
}
```
</details>

### 18.2 Rotting Oranges (Multi-source BFS)
Grid: 0 empty, 1 fresh, 2 rotten. Each minute rot spreads to 4-neighbors. Return minutes until none fresh (or -1). **Example:** `[[2,1,1],[1,1,0],[0,1,1]] → 4`.

<details><summary>Solution (O(R·C))</summary>

```cpp
int orangesRotting(vector<vector<int>>& g) {
    int R = g.size(), C = g[0].size(), fresh = 0, mins = 0;
    queue<pair<int,int>> q;
    for (int i = 0; i < R; i++) for (int j = 0; j < C; j++) {
        if (g[i][j] == 2) q.push({i, j}); else if (g[i][j] == 1) fresh++;
    }
    int dr[] = {1,-1,0,0}, dc[] = {0,0,1,-1};
    while (!q.empty() && fresh) {
        int sz = q.size(); mins++;
        while (sz--) {
            auto [r, c] = q.front(); q.pop();
            for (int d = 0; d < 4; d++) {
                int nr = r + dr[d], nc = c + dc[d];
                if (nr >= 0 && nc >= 0 && nr < R && nc < C && g[nr][nc] == 1) { g[nr][nc] = 2; fresh--; q.push({nr, nc}); }
            }
        }
    }
    return fresh ? -1 : mins;
}
```
```java
static int orangesRotting(int[][] g) {
    int R = g.length, C = g[0].length, fresh = 0, mins = 0;
    Queue<int[]> q = new LinkedList<>();
    for (int i = 0; i < R; i++) for (int j = 0; j < C; j++) {
        if (g[i][j] == 2) q.offer(new int[]{i, j}); else if (g[i][j] == 1) fresh++;
    }
    int[] dr = {1,-1,0,0}, dc = {0,0,1,-1};
    while (!q.isEmpty() && fresh > 0) {
        int sz = q.size(); mins++;
        while (sz-- > 0) {
            int[] cur = q.poll();
            for (int d = 0; d < 4; d++) {
                int nr = cur[0] + dr[d], nc = cur[1] + dc[d];
                if (nr >= 0 && nc >= 0 && nr < R && nc < C && g[nr][nc] == 1) { g[nr][nc] = 2; fresh--; q.offer(new int[]{nr, nc}); }
            }
        }
    }
    return fresh > 0 ? -1 : mins;
}
```
</details>

### 18.3 Detect Cycle in an Undirected Graph
**Example:** edges `0-1, 1-2, 2-0 → true`; `0-1, 1-2 → false`.

<details><summary>Solution (DFS with parent, O(V+E))</summary>

```cpp
bool dfsCycle(int u, int parent, vector<vector<int>>& adj, vector<bool>& vis) {
    vis[u] = true;
    for (int v : adj[u]) {
        if (!vis[v]) { if (dfsCycle(v, u, adj, vis)) return true; }
        else if (v != parent) return true;
    }
    return false;
}
bool hasCycle(int n, vector<vector<int>>& adj) {
    vector<bool> vis(n, false);
    for (int i = 0; i < n; i++) if (!vis[i] && dfsCycle(i, -1, adj, vis)) return true;
    return false;
}
```
```java
static boolean dfsCycle(int u, int parent, List<List<Integer>> adj, boolean[] vis) {
    vis[u] = true;
    for (int v : adj.get(u)) {
        if (!vis[v]) { if (dfsCycle(v, u, adj, vis)) return true; }
        else if (v != parent) return true;
    }
    return false;
}
static boolean hasCycle(int n, List<List<Integer>> adj) {
    boolean[] vis = new boolean[n];
    for (int i = 0; i < n; i++) if (!vis[i] && dfsCycle(i, -1, adj, vis)) return true;
    return false;
}
```
</details>

---

# 19. Shortest Path Algorithms

## Explanation

| Algorithm | Use case | Time |
|-----------|----------|------|
| **BFS** | unweighted graph | O(V+E) |
| **Dijkstra** | non-negative weights, single source | O((V+E) log V) with heap |
| **Bellman-Ford** | negative weights allowed; detects negative cycles | O(V·E) |
| **Floyd–Warshall** | all pairs shortest paths | O(V³) |
| **0-1 BFS** | weights only 0/1 | O(V+E) |
| **A\*** | single target with heuristic | depends |

**Dijkstra:** greedily finalize the closest unvisited vertex using a min-heap; relax its edges (`dist[v] = min(dist[v], dist[u] + w)`). Fails with negative edges.
**Bellman-Ford:** relax **all** edges V−1 times; one more pass that still relaxes ⇒ negative cycle.

## Core Structure

**C++**
```cpp
const int INF = 1e9;
vector<int> dijkstra(int n, vector<vector<pair<int,int>>>& adj, int src) {
    vector<int> dist(n, INF); dist[src] = 0;
    priority_queue<pair<int,int>, vector<pair<int,int>>, greater<>> pq;
    pq.push({0, src});
    while (!pq.empty()) {
        auto [d, u] = pq.top(); pq.pop();
        if (d > dist[u]) continue;
        for (auto [v, w] : adj[u])
            if (dist[u] + w < dist[v]) { dist[v] = dist[u] + w; pq.push({dist[v], v}); }
    }
    return dist;
}

vector<int> bellmanFord(int n, vector<array<int,3>>& edges, int src) {   // {u, v, w}
    vector<int> dist(n, INF); dist[src] = 0;
    for (int i = 0; i < n - 1; i++)
        for (auto& [u, v, w] : edges)
            if (dist[u] != INF && dist[u] + w < dist[v]) dist[v] = dist[u] + w;
    return dist;
}

void floyd(vector<vector<int>>& d, int n) {   // d[i][j] initialized to edge weights / INF, d[i][i]=0
    for (int k = 0; k < n; k++) for (int i = 0; i < n; i++) for (int j = 0; j < n; j++)
        if (d[i][k] < INF && d[k][j] < INF) d[i][j] = min(d[i][j], d[i][k] + d[k][j]);
}
```

**Java**
```java
static final int INF = (int) 1e9;
static int[] dijkstra(int n, List<List<int[]>> adj, int src) {      // int[]{v, w}
    int[] dist = new int[n]; Arrays.fill(dist, INF); dist[src] = 0;
    PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> a[0] - b[0]);   // {dist, node}
    pq.offer(new int[]{0, src});
    while (!pq.isEmpty()) {
        int[] cur = pq.poll(); int d = cur[0], u = cur[1];
        if (d > dist[u]) continue;
        for (int[] e : adj.get(u)) {
            int v = e[0], w = e[1];
            if (dist[u] + w < dist[v]) { dist[v] = dist[u] + w; pq.offer(new int[]{dist[v], v}); }
        }
    }
    return dist;
}

static int[] bellmanFord(int n, int[][] edges, int src) {           // {u, v, w}
    int[] dist = new int[n]; Arrays.fill(dist, INF); dist[src] = 0;
    for (int i = 0; i < n - 1; i++)
        for (int[] e : edges)
            if (dist[e[0]] != INF && dist[e[0]] + e[2] < dist[e[1]]) dist[e[1]] = dist[e[0]] + e[2];
    return dist;
}

static void floyd(int[][] d, int n) {
    for (int k = 0; k < n; k++) for (int i = 0; i < n; i++) for (int j = 0; j < n; j++)
        if (d[i][k] < INF && d[k][j] < INF) d[i][j] = Math.min(d[i][j], d[i][k] + d[k][j]);
}
```

## Practice Problems

### 19.1 Network Delay Time
`times[i] = {u, v, w}`; signal sent from node `k` (nodes 1..n). Return time for all nodes to receive it, or -1. **Example:** `[[2,1,1],[2,3,1],[3,4,1]], n=4, k=2 → 2`.

<details><summary>Solution (Dijkstra)</summary>

```cpp
int networkDelayTime(vector<vector<int>>& times, int n, int k) {
    vector<vector<pair<int,int>>> adj(n + 1);
    for (auto& t : times) adj[t[0]].push_back({t[1], t[2]});
    vector<int> dist(n + 1, INT_MAX); dist[k] = 0;
    priority_queue<pair<int,int>, vector<pair<int,int>>, greater<>> pq; pq.push({0, k});
    while (!pq.empty()) {
        auto [d, u] = pq.top(); pq.pop();
        if (d > dist[u]) continue;
        for (auto [v, w] : adj[u]) if (d + w < dist[v]) { dist[v] = d + w; pq.push({dist[v], v}); }
    }
    int ans = 0;
    for (int i = 1; i <= n; i++) { if (dist[i] == INT_MAX) return -1; ans = max(ans, dist[i]); }
    return ans;
}
```
```java
static int networkDelayTime(int[][] times, int n, int k) {
    List<List<int[]>> adj = new ArrayList<>();
    for (int i = 0; i <= n; i++) adj.add(new ArrayList<>());
    for (int[] t : times) adj.get(t[0]).add(new int[]{t[1], t[2]});
    int[] dist = new int[n + 1]; Arrays.fill(dist, Integer.MAX_VALUE); dist[k] = 0;
    PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> a[0] - b[0]); pq.offer(new int[]{0, k});
    while (!pq.isEmpty()) {
        int[] cur = pq.poll(); int d = cur[0], u = cur[1];
        if (d > dist[u]) continue;
        for (int[] e : adj.get(u)) if (d + e[1] < dist[e[0]]) { dist[e[0]] = d + e[1]; pq.offer(new int[]{dist[e[0]], e[0]}); }
    }
    int ans = 0;
    for (int i = 1; i <= n; i++) { if (dist[i] == Integer.MAX_VALUE) return -1; ans = Math.max(ans, dist[i]); }
    return ans;
}
```
</details>

### 19.2 Cheapest Flights Within K Stops
`flights[i] = {from, to, price}`; cheapest price from `src` to `dst` with at most `k` stops. **Example:** `n=4, [[0,1,100],[1,2,100],[2,0,100],[1,3,600],[2,3,200]], src=0, dst=3, k=1 → 700`.

<details><summary>Solution (Bellman-Ford limited to k+1 rounds, O(k·E))</summary>

```cpp
int findCheapestPrice(int n, vector<vector<int>>& flights, int src, int dst, int k) {
    vector<int> dist(n, INT_MAX); dist[src] = 0;
    for (int i = 0; i <= k; i++) {
        vector<int> tmp = dist;                    // use previous round's values only
        for (auto& f : flights)
            if (dist[f[0]] != INT_MAX && dist[f[0]] + f[2] < tmp[f[1]]) tmp[f[1]] = dist[f[0]] + f[2];
        dist = tmp;
    }
    return dist[dst] == INT_MAX ? -1 : dist[dst];
}
```
```java
static int findCheapestPrice(int n, int[][] flights, int src, int dst, int k) {
    int[] dist = new int[n]; Arrays.fill(dist, Integer.MAX_VALUE); dist[src] = 0;
    for (int i = 0; i <= k; i++) {
        int[] tmp = dist.clone();
        for (int[] f : flights)
            if (dist[f[0]] != Integer.MAX_VALUE && dist[f[0]] + f[2] < tmp[f[1]]) tmp[f[1]] = dist[f[0]] + f[2];
        dist = tmp;
    }
    return dist[dst] == Integer.MAX_VALUE ? -1 : dist[dst];
}
```
</details>

### 19.3 Shortest Path in Binary Matrix
Grid of 0/1; path from top-left to bottom-right through 0-cells with **8-directional** moves; return length (cells) or -1. **Example:** `[[0,1],[1,0]] → 2`.

<details><summary>Solution (BFS, O(N²))</summary>

```cpp
int shortestPathBinaryMatrix(vector<vector<int>>& g) {
    int n = g.size();
    if (g[0][0] || g[n-1][n-1]) return -1;
    queue<array<int,3>> q; q.push({0, 0, 1}); g[0][0] = 1;
    while (!q.empty()) {
        auto [r, c, d] = q.front(); q.pop();
        if (r == n-1 && c == n-1) return d;
        for (int dr = -1; dr <= 1; dr++) for (int dc = -1; dc <= 1; dc++) {
            int nr = r + dr, nc = c + dc;
            if (nr >= 0 && nc >= 0 && nr < n && nc < n && !g[nr][nc]) { g[nr][nc] = 1; q.push({nr, nc, d + 1}); }
        }
    }
    return -1;
}
```
```java
static int shortestPathBinaryMatrix(int[][] g) {
    int n = g.length;
    if (g[0][0] == 1 || g[n-1][n-1] == 1) return -1;
    Queue<int[]> q = new LinkedList<>(); q.offer(new int[]{0, 0, 1}); g[0][0] = 1;
    while (!q.isEmpty()) {
        int[] cur = q.poll();
        if (cur[0] == n-1 && cur[1] == n-1) return cur[2];
        for (int dr = -1; dr <= 1; dr++) for (int dc = -1; dc <= 1; dc++) {
            int nr = cur[0] + dr, nc = cur[1] + dc;
            if (nr >= 0 && nc >= 0 && nr < n && nc < n && g[nr][nc] == 0) { g[nr][nc] = 1; q.offer(new int[]{nr, nc, cur[2] + 1}); }
        }
    }
    return -1;
}
```
</details>

---

# 20. Topological Sort

## Explanation
A **topological ordering** of a **DAG** lists vertices so that for every edge `u → v`, `u` comes before `v`. It exists **iff** the graph has no cycle.

- **Kahn's algorithm (BFS):** compute in-degrees; queue all in-degree-0 nodes; pop, append to order, decrement neighbors' in-degree. If the order has fewer than V nodes → cycle.
- **DFS-based:** postorder DFS; reverse the finish order.

**Uses:** build/dependency ordering, course schedules, task scheduling, DP on DAGs (longest path).
Time O(V + E).

## Core Structure

**C++**
```cpp
vector<int> topoSort(int n, vector<vector<int>>& adj) {
    vector<int> indeg(n, 0), order;
    for (int u = 0; u < n; u++) for (int v : adj[u]) indeg[v]++;
    queue<int> q;
    for (int i = 0; i < n; i++) if (indeg[i] == 0) q.push(i);
    while (!q.empty()) {
        int u = q.front(); q.pop(); order.push_back(u);
        for (int v : adj[u]) if (--indeg[v] == 0) q.push(v);
    }
    return order;            // order.size() < n  => cycle
}
```
**Java**
```java
static List<Integer> topoSort(int n, List<List<Integer>> adj) {
    int[] indeg = new int[n]; List<Integer> order = new ArrayList<>();
    for (int u = 0; u < n; u++) for (int v : adj.get(u)) indeg[v]++;
    Queue<Integer> q = new LinkedList<>();
    for (int i = 0; i < n; i++) if (indeg[i] == 0) q.offer(i);
    while (!q.isEmpty()) {
        int u = q.poll(); order.add(u);
        for (int v : adj.get(u)) if (--indeg[v] == 0) q.offer(v);
    }
    return order;            // order.size() < n  => cycle
}
```

## Practice Problems

### 20.1 Course Schedule (can finish all courses?)
`prerequisites[i] = {a, b}` means take `b` before `a`. **Example:** `n=2, [[1,0]] → true`; `[[1,0],[0,1]] → false`.

<details><summary>Solution (Kahn, O(V+E))</summary>

```cpp
bool canFinish(int n, vector<vector<int>>& pre) {
    vector<vector<int>> adj(n); vector<int> indeg(n, 0);
    for (auto& p : pre) { adj[p[1]].push_back(p[0]); indeg[p[0]]++; }
    queue<int> q; for (int i = 0; i < n; i++) if (!indeg[i]) q.push(i);
    int done = 0;
    while (!q.empty()) { int u = q.front(); q.pop(); done++; for (int v : adj[u]) if (--indeg[v] == 0) q.push(v); }
    return done == n;
}
```
```java
static boolean canFinish(int n, int[][] pre) {
    List<List<Integer>> adj = new ArrayList<>(); int[] indeg = new int[n];
    for (int i = 0; i < n; i++) adj.add(new ArrayList<>());
    for (int[] p : pre) { adj.get(p[1]).add(p[0]); indeg[p[0]]++; }
    Queue<Integer> q = new LinkedList<>(); for (int i = 0; i < n; i++) if (indeg[i] == 0) q.offer(i);
    int done = 0;
    while (!q.isEmpty()) { int u = q.poll(); done++; for (int v : adj.get(u)) if (--indeg[v] == 0) q.offer(v); }
    return done == n;
}
```
</details>

### 20.2 Course Schedule II (return an order)
**Example:** `n=4, [[1,0],[2,0],[3,1],[3,2]] → [0,1,2,3]` (or `[0,2,1,3]`); return `[]` if impossible.

<details><summary>Solution</summary>

```cpp
vector<int> findOrder(int n, vector<vector<int>>& pre) {
    vector<vector<int>> adj(n); vector<int> indeg(n, 0), order;
    for (auto& p : pre) { adj[p[1]].push_back(p[0]); indeg[p[0]]++; }
    queue<int> q; for (int i = 0; i < n; i++) if (!indeg[i]) q.push(i);
    while (!q.empty()) { int u = q.front(); q.pop(); order.push_back(u); for (int v : adj[u]) if (--indeg[v] == 0) q.push(v); }
    return order.size() == n ? order : vector<int>{};
}
```
```java
static int[] findOrder(int n, int[][] pre) {
    List<List<Integer>> adj = new ArrayList<>(); int[] indeg = new int[n], order = new int[n]; int idx = 0;
    for (int i = 0; i < n; i++) adj.add(new ArrayList<>());
    for (int[] p : pre) { adj.get(p[1]).add(p[0]); indeg[p[0]]++; }
    Queue<Integer> q = new LinkedList<>(); for (int i = 0; i < n; i++) if (indeg[i] == 0) q.offer(i);
    while (!q.isEmpty()) { int u = q.poll(); order[idx++] = u; for (int v : adj.get(u)) if (--indeg[v] == 0) q.offer(v); }
    return idx == n ? order : new int[0];
}
```
</details>

### 20.3 Minimum Time to Complete All Tasks (Longest Path in DAG)
`time[i]` = duration of task `i`; `edges {u,v}` means `u` must finish before `v`. Tasks run in parallel when possible. **Example:** `time=[3,2,4], edges=[[0,2],[1,2]] → 8` (max(3,2)+4... = 3+4 = 7? Check: task 2 starts after both 0 and 1 end → max(3,2)=3, +4 = **7**).

<details><summary>Solution (Kahn + DP, O(V+E))</summary>

```cpp
int minTime(int n, vector<vector<int>>& edges, vector<int>& time) {
    vector<vector<int>> adj(n); vector<int> indeg(n, 0), finish(n, 0);
    for (auto& e : edges) { adj[e[0]].push_back(e[1]); indeg[e[1]]++; }
    queue<int> q;
    for (int i = 0; i < n; i++) { finish[i] = time[i]; if (!indeg[i]) q.push(i); }
    int ans = 0;
    while (!q.empty()) {
        int u = q.front(); q.pop(); ans = max(ans, finish[u]);
        for (int v : adj[u]) {
            finish[v] = max(finish[v], finish[u] + time[v]);
            if (--indeg[v] == 0) q.push(v);
        }
    }
    return ans;
}
```
```java
static int minTime(int n, int[][] edges, int[] time) {
    List<List<Integer>> adj = new ArrayList<>(); int[] indeg = new int[n], finish = new int[n];
    for (int i = 0; i < n; i++) adj.add(new ArrayList<>());
    for (int[] e : edges) { adj.get(e[0]).add(e[1]); indeg[e[1]]++; }
    Queue<Integer> q = new LinkedList<>();
    for (int i = 0; i < n; i++) { finish[i] = time[i]; if (indeg[i] == 0) q.offer(i); }
    int ans = 0;
    while (!q.isEmpty()) {
        int u = q.poll(); ans = Math.max(ans, finish[u]);
        for (int v : adj.get(u)) {
            finish[v] = Math.max(finish[v], finish[u] + time[v]);
            if (--indeg[v] == 0) q.offer(v);
        }
    }
    return ans;
}
```
</details>

---

# 21. Disjoint Set Union (Union-Find) & Minimum Spanning Tree

## Explanation
**DSU** tracks a partition of elements into disjoint sets with two operations:
- `find(x)`: representative (root) of x's set — with **path compression**.
- `union(a, b)`: merge the sets — with **union by rank/size**.
Both become nearly **O(α(n)) ≈ O(1)** amortized.

**Uses:** connected components, cycle detection in undirected graphs, Kruskal's MST, grouping/equivalence.

**Minimum Spanning Tree (MST):** a subset of edges connecting all vertices with minimum total weight and no cycles (V−1 edges).
- **Kruskal:** sort edges by weight; add an edge if it joins two different components (DSU). O(E log E).
- **Prim:** grow from a start vertex; always add the cheapest edge leaving the tree (min-heap). O(E log V).

## Core Structure

**C++**
```cpp
struct DSU {
    vector<int> parent, sz;
    DSU(int n) : parent(n), sz(n, 1) { iota(parent.begin(), parent.end(), 0); }
    int find(int x) { return parent[x] == x ? x : parent[x] = find(parent[x]); }
    bool unite(int a, int b) {
        a = find(a); b = find(b);
        if (a == b) return false;
        if (sz[a] < sz[b]) swap(a, b);
        parent[b] = a; sz[a] += sz[b];
        return true;
    }
};

// Kruskal: edges as {w, u, v}
int kruskal(int n, vector<array<int,3>>& edges) {
    sort(edges.begin(), edges.end());
    DSU d(n); int total = 0;
    for (auto& [w, u, v] : edges) if (d.unite(u, v)) total += w;
    return total;
}

// Prim
int prim(int n, vector<vector<pair<int,int>>>& adj) {
    vector<bool> inMST(n, false);
    priority_queue<pair<int,int>, vector<pair<int,int>>, greater<>> pq; pq.push({0, 0});
    int total = 0;
    while (!pq.empty()) {
        auto [w, u] = pq.top(); pq.pop();
        if (inMST[u]) continue;
        inMST[u] = true; total += w;
        for (auto [v, wt] : adj[u]) if (!inMST[v]) pq.push({wt, v});
    }
    return total;
}
```

**Java**
```java
class DSU {
    int[] parent, sz;
    DSU(int n) { parent = new int[n]; sz = new int[n]; for (int i = 0; i < n; i++) { parent[i] = i; sz[i] = 1; } }
    int find(int x) { return parent[x] == x ? x : (parent[x] = find(parent[x])); }
    boolean union(int a, int b) {
        a = find(a); b = find(b);
        if (a == b) return false;
        if (sz[a] < sz[b]) { int t = a; a = b; b = t; }
        parent[b] = a; sz[a] += sz[b];
        return true;
    }
}

static int kruskal(int n, int[][] edges) {                 // {u, v, w}
    Arrays.sort(edges, (a, b) -> a[2] - b[2]);
    DSU d = new DSU(n); int total = 0;
    for (int[] e : edges) if (d.union(e[0], e[1])) total += e[2];
    return total;
}
```

## Practice Problems

### 21.1 Number of Provinces
`isConnected[i][j] = 1` if cities i, j are directly connected. Count groups. **Example:** `[[1,1,0],[1,1,0],[0,0,1]] → 2`.

<details><summary>Solution (DSU)</summary>

```cpp
int findCircleNum(vector<vector<int>>& g) {
    int n = g.size(); DSU d(n); int comps = n;
    for (int i = 0; i < n; i++) for (int j = i + 1; j < n; j++)
        if (g[i][j] && d.unite(i, j)) comps--;
    return comps;
}
```
```java
static int findCircleNum(int[][] g) {
    int n = g.length; DSU d = new DSU(n); int comps = n;
    for (int i = 0; i < n; i++) for (int j = i + 1; j < n; j++)
        if (g[i][j] == 1 && d.union(i, j)) comps--;
    return comps;
}
```
</details>

### 21.2 Redundant Connection
Tree with one extra edge; return the edge that creates a cycle. **Example:** `[[1,2],[1,3],[2,3]] → [2,3]`.

<details><summary>Solution (first edge whose endpoints are already connected)</summary>

```cpp
vector<int> findRedundantConnection(vector<vector<int>>& edges) {
    DSU d(edges.size() + 1);
    for (auto& e : edges) if (!d.unite(e[0], e[1])) return e;
    return {};
}
```
```java
static int[] findRedundantConnection(int[][] edges) {
    DSU d = new DSU(edges.length + 1);
    for (int[] e : edges) if (!d.union(e[0], e[1])) return e;
    return new int[0];
}
```
</details>

### 21.3 Min Cost to Connect All Points
Points `[x,y]`; cost = Manhattan distance; connect all with minimum total cost. **Example:** `[[0,0],[2,2],[3,10],[5,2],[7,0]] → 20`.

<details><summary>Solution (Kruskal, O(n² log n))</summary>

```cpp
int minCostConnectPoints(vector<vector<int>>& p) {
    int n = p.size(); vector<array<int,3>> edges;
    for (int i = 0; i < n; i++) for (int j = i + 1; j < n; j++)
        edges.push_back({abs(p[i][0]-p[j][0]) + abs(p[i][1]-p[j][1]), i, j});
    return kruskal(n, edges);
}
```
```java
static int minCostConnectPoints(int[][] p) {
    int n = p.length; List<int[]> list = new ArrayList<>();
    for (int i = 0; i < n; i++) for (int j = i + 1; j < n; j++)
        list.add(new int[]{i, j, Math.abs(p[i][0]-p[j][0]) + Math.abs(p[i][1]-p[j][1])});
    return kruskal(n, list.toArray(new int[0][]));
}
```
</details>

---