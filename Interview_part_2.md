# SONAM NARULA — MOCK INTERVIEW PART 2
### DSA + Web Development + Git + Behavioral + HR + Pressure

---

# ═══════════════════════════════════════
# SECTION 7 — DSA: SEARCHING & SORTING
# ═══════════════════════════════════════

---

## Q7.1 — Implement Binary Search. Then tell me every edge case where it breaks.

**IDEAL ANSWER:**
```cpp
// Classic Binary Search — iterative (preferred over recursive)
int binarySearch(vector<int>& arr, int target) {
    int left = 0, right = arr.size() - 1;
    
    while (left <= right) {  // Note: <= not <
        int mid = left + (right - left) / 2;  // Avoid overflow: NOT (left+right)/2
        
        if (arr[mid] == target) return mid;
        else if (arr[mid] < target) left = mid + 1;
        else right = mid - 1;
    }
    return -1;  // Not found
}
```

**Edge Cases:**
```cpp
// Edge Case 1: Empty array
vector<int> empty = {};
binarySearch(empty, 5);  // right = -1, left = 0 → while fails immediately → -1 ✓

// Edge Case 2: Single element — target
vector<int> one = {5};
binarySearch(one, 5);    // left=0, right=0, mid=0, arr[0]=5 → return 0 ✓

// Edge Case 3: Single element — not target
binarySearch(one, 3);    // left=0, right=0, mid=0, arr[0]=5≠3, right=-1 → -1 ✓

// Edge Case 4: Target at start or end
vector<int> arr = {1,2,3,4,5};
binarySearch(arr, 1);  // Eventually right=0, left=0, found ✓
binarySearch(arr, 5);  // Eventually found ✓

// Edge Case 5: Overflow bug — WHY (left+right)/2 is wrong
// If left=2147483640, right=2147483647:
// left+right overflows INT_MAX → negative result → wrong mid
// Fix: mid = left + (right - left) / 2 — always safe

// Edge Case 6: Duplicate elements — which index is returned?
vector<int> dups = {1,2,2,2,3};
binarySearch(dups, 2);  // Returns SOME index of 2, not guaranteed leftmost or rightmost

// Find LEFTMOST occurrence of target:
int leftmostBinarySearch(vector<int>& arr, int target) {
    int left = 0, right = arr.size() - 1, result = -1;
    while (left <= right) {
        int mid = left + (right - left) / 2;
        if (arr[mid] == target) {
            result = mid;
            right = mid - 1;  // Don't stop — keep searching left
        }
        else if (arr[mid] < target) left = mid + 1;
        else right = mid - 1;
    }
    return result;
}
```

---

**INTERVIEWER CROSS-QUESTION 1:** Binary search on a rotated sorted array. Classic LC problem. Explain your approach before coding.

**IDEAL ANSWER (explain first, then code):**
> "Key insight: even though the array is rotated, at least ONE half is always sorted. I can use this to eliminate half the search space.
>
> Strategy: Find the mid. Determine which half is sorted (by comparing arr[left] with arr[mid]). Check if target lies within the sorted half. Narrow accordingly."
```cpp
int searchRotated(vector<int>& nums, int target) {
    int left = 0, right = nums.size() - 1;
    
    while (left <= right) {
        int mid = left + (right - left) / 2;
        
        if (nums[mid] == target) return mid;
        
        // Left half is sorted
        if (nums[left] <= nums[mid]) {
            if (nums[left] <= target && target < nums[mid]) {
                right = mid - 1;  // Target in left sorted half
            } else {
                left = mid + 1;   // Target in right half (has the pivot)
            }
        }
        // Right half is sorted
        else {
            if (nums[mid] < target && target <= nums[right]) {
                left = mid + 1;   // Target in right sorted half
            } else {
                right = mid - 1;  // Target in left half (has the pivot)
            }
        }
    }
    return -1;
}

// Dry run: nums=[4,5,6,7,0,1,2], target=0
// left=0, right=6, mid=3, nums[3]=7
// nums[0]=4 <= nums[3]=7 → left half sorted [4,5,6,7]
// target=0 NOT in [4,7] → left = mid+1 = 4
// left=4, right=6, mid=5, nums[5]=1
// nums[4]=0 > nums[5]=1 → right half sorted [1,2]
// target=0 NOT in [1,2] → right = mid-1 = 4
// left=4, right=4, mid=4, nums[4]=0 == target → return 4 ✓
```

---

**INTERVIEWER CROSS-QUESTION 2:** Merge sort vs quicksort — implement merge sort and tell me why quicksort is usually faster in practice despite O(n²) worst case.

**IDEAL ANSWER:**
```cpp
// Merge Sort — always O(n log n), but O(n) extra space
void merge(vector<int>& arr, int left, int mid, int right) {
    vector<int> temp(right - left + 1);
    int i = left, j = mid + 1, k = 0;
    
    while (i <= mid && j <= right) {
        if (arr[i] <= arr[j]) temp[k++] = arr[i++];  // <= preserves stability
        else temp[k++] = arr[j++];
    }
    while (i <= mid) temp[k++] = arr[i++];
    while (j <= right) temp[k++] = arr[j++];
    
    for (int x = 0; x < temp.size(); x++) arr[left + x] = temp[x];
}

void mergeSort(vector<int>& arr, int left, int right) {
    if (left >= right) return;
    int mid = left + (right - left) / 2;
    mergeSort(arr, left, mid);
    mergeSort(arr, mid + 1, right);
    merge(arr, left, mid, right);
}
```
> "**Why quicksort is faster in practice:**
>
> 1. **Cache locality:** Quicksort operates IN-PLACE — it accesses elements near each other in memory. Modern CPUs load cache lines of ~64 bytes. Accessing arr[i] likely loads arr[i+1..i+7] into cache too — next access is free. Merge sort uses an auxiliary array — writes go to a different memory region → more cache misses.
>
> 2. **No extra allocation:** Merge sort allocates O(n) memory. Memory allocation is slow. Quicksort uses O(log n) stack space only.
>
> 3. **Good average case:** With random data and good pivot selection (median-of-three), quicksort's average is O(n log n) with smaller constants than merge sort.
>
> **Why C++ std::sort uses Introsort:**
> Introsort = Quicksort + Heapsort + Insertion sort.
> - Starts as Quicksort
> - If recursion depth exceeds 2*log(n), switches to Heapsort (guarantees O(n log n) even on adversarial input)
> - For small subarrays (<16 elements), uses Insertion sort (better cache behavior for tiny arrays)"

---

## Q7.2 — What's the most optimal sorting algorithm for each scenario?

**IDEAL ANSWER:**
```
Scenario                              → Algorithm           → Reason
─────────────────────────────────────────────────────────────────────
General purpose, unknown data         → std::sort (Introsort)→ Best average + guaranteed worst case
Mostly sorted data                    → TimSort / Insertion  → Nearly sorted: O(n) insertion sort
Integers in range [0, 10000]          → Counting Sort        → O(n + k), k=10000, faster than comparison sort
Large objects, stability needed       → Merge Sort           → Stable, O(n log n) guaranteed
Linked list                           → Merge Sort           → Random access impossible; merge works naturally
External sort (data doesn't fit RAM)  → External Merge Sort  → Sort chunks, merge from disk
Real-time stream, find k-th largest   → Heap (min-heap)      → O(n log k), maintain k largest seen so far
Strings with common prefixes          → Radix Sort           → O(n × avg_length), leverages shared prefixes
```

---

## Q7.3 — Find the Kth largest element in an unsorted array. Give 3 approaches with complexity.

**IDEAL ANSWER:**
```cpp
// ═══ APPROACH 1: Sort — O(n log n) time, O(1) space ═══
int kthLargest_sort(vector<int>& arr, int k) {
    sort(arr.begin(), arr.end(), greater<int>()); // descending
    return arr[k-1];
}

// ═══ APPROACH 2: Min-Heap — O(n log k) time, O(k) space ═══
// Best when k << n (e.g., find 3rd largest in 1M elements)
int kthLargest_heap(vector<int>& arr, int k) {
    priority_queue<int, vector<int>, greater<int>> minHeap; // min at top
    
    for (int num : arr) {
        minHeap.push(num);
        if (minHeap.size() > k) {
            minHeap.pop(); // Remove smallest — keep only k largest
        }
    }
    return minHeap.top(); // Smallest of the k largest = kth largest
}
// Example: arr=[3,2,1,5,6,4], k=2
// After processing: heap contains [5,6], top=5 → 2nd largest ✓

// ═══ APPROACH 3: QuickSelect — O(n) average, O(n²) worst ═══
// Best average case. No extra space.
int partition(vector<int>& arr, int left, int right) {
    int pivot = arr[right];
    int i = left;
    for (int j = left; j < right; j++) {
        if (arr[j] >= pivot) { // Descending partition for kth largest
            swap(arr[i++], arr[j]);
        }
    }
    swap(arr[i], arr[right]);
    return i;
}

int quickSelect(vector<int>& arr, int left, int right, int k) {
    if (left == right) return arr[left];
    
    int pivotIdx = partition(arr, left, right);
    
    if (pivotIdx == k - 1) return arr[pivotIdx];      // Found it
    else if (pivotIdx < k - 1) return quickSelect(arr, pivotIdx + 1, right, k);
    else return quickSelect(arr, left, pivotIdx - 1, k);
}
```
> "**Interview answer:** Use the min-heap approach in an interview — it's cleaner to explain, handles streaming data (you don't need all data upfront), and O(n log k) is optimal for most real-world k values. QuickSelect is faster on average but O(n²) worst case and harder to explain under pressure."

---

# ═══════════════════════════════════════
# SECTION 8 — DSA: LINKED LIST (DEEP)
# ═══════════════════════════════════════

---

## Q8.1 — Merge two sorted linked lists. Dry run on paper.

**IDEAL ANSWER:**
```cpp
ListNode* mergeTwoSortedLists(ListNode* l1, ListNode* l2) {
    // Dummy node trick — avoids special-casing the head
    ListNode dummy(0);
    ListNode* curr = &dummy;
    
    while (l1 && l2) {
        if (l1->val <= l2->val) {
            curr->next = l1;
            l1 = l1->next;
        } else {
            curr->next = l2;
            l2 = l2->next;
        }
        curr = curr->next;
    }
    
    // Attach remaining nodes (at most one list has remaining)
    curr->next = l1 ? l1 : l2;
    
    return dummy.next;
}

// DRY RUN:
// l1: 1→3→5→null
// l2: 2→4→6→null
// dummy→ (curr points here)
//
// Iter 1: l1.val=1 <= l2.val=2 → dummy→1, l1=3, curr=1
// Iter 2: l1.val=3 > l2.val=2  → 1→2, l2=4, curr=2
// Iter 3: l1.val=3 <= l2.val=4 → 2→3, l1=5, curr=3
// Iter 4: l1.val=5 > l2.val=4  → 3→4, l2=6, curr=4
// Iter 5: l1.val=5 <= l2.val=6 → 4→5, l1=null, curr=5
// l1=null → exit loop
// curr->next = l2 (6→null)
// Result: 1→2→3→4→5→6→null ✓
// Time: O(n+m), Space: O(1)
```

---

**INTERVIEWER CROSS-QUESTION 1:** Find the intersection node of two linked lists. Do it in O(n+m) time and O(1) space.

**IDEAL ANSWER:**
```cpp
// Key insight: Two pointers travel equal total distances if they switch lists
// pA: traverses list A, then list B
// pB: traverses list B, then list A
// When they meet: they've both traveled (lenA + lenB - overlap) steps
// If no intersection: both become null simultaneously

ListNode* getIntersectionNode(ListNode* headA, ListNode* headB) {
    if (!headA || !headB) return nullptr;
    
    ListNode* pA = headA;
    ListNode* pB = headB;
    
    // When a pointer reaches the end, redirect to the other head
    while (pA != pB) {
        pA = pA ? pA->next : headB;
        pB = pB ? pB->next : headA;
    }
    
    return pA; // Either the intersection node or null
}

// WHY it works:
// List A: a1→a2→c1→c2→c3 (length=5, shared=3)
// List B:     b1→c1→c2→c3 (length=4, shared=3)
// pA travels: a1,a2,c1,c2,c3,null→b1,c1  ← meets here (7 steps)
// pB travels: b1,c1,c2,c3,null→a1,a2,c1  ← meets here (7 steps)
// Both traveled (5 + 4 - 3) = 6 steps before meeting at c1 ✓
```

---

**INTERVIEWER CROSS-QUESTION 2:** Remove the Nth node from the end of a linked list in ONE PASS.

**IDEAL ANSWER:**
```cpp
// Two-pointer technique — one pass, no need to know length first
ListNode* removeNthFromEnd(ListNode* head, int n) {
    ListNode dummy(0, head); // Dummy before head handles edge case of removing head
    ListNode* fast = &dummy;
    ListNode* slow = &dummy;
    
    // Advance fast pointer n+1 steps ahead
    for (int i = 0; i <= n; i++) {
        fast = fast->next;
    }
    
    // Move both until fast hits end
    while (fast) {
        fast = fast->next;
        slow = slow->next;
    }
    
    // slow is now at the node BEFORE the one to delete
    ListNode* toDelete = slow->next;
    slow->next = slow->next->next;
    delete toDelete;
    
    return dummy.next;
}

// DRY RUN: 1→2→3→4→5, n=2 (remove 2nd from end = node 4)
// fast advances n+1=3 steps: dummy→1→2→3
// slow=dummy, fast=3
// Move both: slow=1,fast=4 | slow=2,fast=5 | slow=3,fast=null
// slow=3 is before node 4 (2nd from end)
// slow.next = slow.next.next → 3→5 (node 4 deleted) ✓
```

---

## Q8.2 — Implement LRU Cache using a doubly linked list + hashmap.

**IDEAL ANSWER:**
```cpp
// LRU Cache: O(1) get and put
// Key insight: Doubly linked list maintains access order (most recent at head)
//              HashMap gives O(1) access to any node

class LRUCache {
private:
    int capacity;
    
    struct Node {
        int key, value;
        Node* prev, *next;
        Node(int k, int v) : key(k), value(v), prev(nullptr), next(nullptr) {}
    };
    
    unordered_map<int, Node*> cache; // key → node
    Node* head; // dummy head (most recently used end)
    Node* tail; // dummy tail (least recently used end)
    
    void removeNode(Node* node) {
        node->prev->next = node->next;
        node->next->prev = node->prev;
    }
    
    void insertFront(Node* node) { // Insert after dummy head = most recent
        node->next = head->next;
        node->prev = head;
        head->next->prev = node;
        head->next = node;
    }

public:
    LRUCache(int cap) : capacity(cap) {
        head = new Node(0, 0); // dummy
        tail = new Node(0, 0); // dummy
        head->next = tail;
        tail->prev = head;
    }
    
    int get(int key) {
        if (cache.find(key) == cache.end()) return -1;
        Node* node = cache[key];
        removeNode(node);
        insertFront(node); // Mark as most recently used
        return node->value;
    }
    
    void put(int key, int value) {
        if (cache.count(key)) {
            removeNode(cache[key]);
            delete cache[key];
            cache.erase(key);
        }
        
        if (cache.size() == capacity) {
            // Evict LRU: node before dummy tail
            Node* lru = tail->prev;
            removeNode(lru);
            cache.erase(lru->key);
            delete lru;
        }
        
        Node* newNode = new Node(key, value);
        cache[key] = newNode;
        insertFront(newNode);
    }
};
```
> "This is a VERY common interview question. The insight is that you need O(1) for BOTH random access (hashmap) AND ordered eviction (doubly linked list). A singly linked list doesn't work because removing a node requires O(n) to find the previous node."

---

# ═══════════════════════════════════════
# SECTION 9 — DSA: STACK & QUEUE (DEEP)
# ═══════════════════════════════════════

---

## Q9.1 — Implement a queue using two stacks. Explain time complexity of each operation.

**IDEAL ANSWER:**
```cpp
class MyQueue {
private:
    stack<int> inbox;   // For push operations
    stack<int> outbox;  // For pop/peek operations
    
    void transfer() {
        if (outbox.empty()) {
            while (!inbox.empty()) {
                outbox.push(inbox.top());
                inbox.pop();
            }
        }
    }

public:
    void push(int val) {
        inbox.push(val); // O(1) always
    }
    
    int pop() {
        transfer(); // Move from inbox to outbox IF outbox is empty
        int val = outbox.top();
        outbox.pop();
        return val;
    }
    
    int peek() {
        transfer();
        return outbox.top();
    }
    
    bool empty() {
        return inbox.empty() && outbox.empty();
    }
};

// AMORTIZED ANALYSIS:
// Each element is pushed to inbox once O(1)
// Each element is transferred to outbox at most once O(1) amortized
// Each element is popped from outbox once O(1)
// Total: O(1) amortized per operation, O(n) worst case for a single pop
```

---

**INTERVIEWER CROSS-QUESTION:** Monotonic Stack — what is it, and when do you use it?

**IDEAL ANSWER:**
```cpp
// Monotonic stack maintains elements in strictly increasing or decreasing order
// Classic use: "Next Greater Element" problem

vector<int> nextGreaterElement(vector<int>& arr) {
    int n = arr.size();
    vector<int> result(n, -1); // -1 if no greater element exists
    stack<int> st; // Stores INDICES, maintains values in DECREASING order (monotonic decreasing)
    
    for (int i = 0; i < n; i++) {
        // Pop all elements smaller than current — current is their "next greater"
        while (!st.empty() && arr[st.top()] < arr[i]) {
            result[st.top()] = arr[i]; // arr[i] is next greater for popped elements
            st.pop();
        }
        st.push(i);
    }
    return result;
}

// DRY RUN: arr = [2, 1, 2, 4, 3]
// i=0: stack empty, push 0.     stack=[0(val=2)]     result=[-1,-1,-1,-1,-1]
// i=1: arr[0]=2 > arr[1]=1, push 1. stack=[0,1]      result unchanged
// i=2: arr[1]=1 < arr[2]=2, pop 1, result[1]=2. 
//       arr[0]=2 == arr[2]=2 (not <), stop. push 2.   result=[-1,2,-1,-1,-1]
// i=3: arr[2]=2 < arr[3]=4, pop 2, result[2]=4.
//       arr[0]=2 < arr[3]=4, pop 0, result[0]=4. push 3. result=[4,2,4,-1,-1]
// i=4: arr[3]=4 > arr[4]=3, push 4.                   result=[4,2,4,-1,-1]
// End: stack=[3,4] → result[3]=-1, result[4]=-1 (no next greater)
// Final: [4, 2, 4, -1, -1] ✓

// Time: O(n) — each element pushed and popped at most once
// Space: O(n) for the stack
```
> "Monotonic stack is the key to solving: Next Greater/Smaller Element, Largest Rectangle in Histogram, Trapping Rainwater, Daily Temperatures. Anytime you need 'first element to the right/left that satisfies a condition' — think monotonic stack."

---

## Q9.2 — Largest Rectangle in Histogram. Dry run it completely.

**IDEAL ANSWER:**
```cpp
int largestRectangleArea(vector<int>& heights) {
    stack<int> st; // Monotonic increasing stack of indices
    int maxArea = 0;
    int n = heights.size();
    
    for (int i = 0; i <= n; i++) {
        int h = (i == n) ? 0 : heights[i]; // Sentinel 0 to flush the stack
        
        while (!st.empty() && heights[st.top()] > h) {
            int height = heights[st.top()]; st.pop();
            int width = st.empty() ? i : (i - st.top() - 1);
            maxArea = max(maxArea, height * width);
        }
        st.push(i);
    }
    return maxArea;
}

// DRY RUN: heights = [2, 1, 5, 6, 2, 3]
// i=0: h=2, stack empty, push 0. stack=[0]
// i=1: h=1, heights[0]=2 > 1 → pop 0
//       height=2, width=(stack empty ? 1 : ...) = 1, area=2*1=2. maxArea=2
//       h=1, stack empty, push 1. stack=[1]
// i=2: h=5, heights[1]=1 < 5, push 2. stack=[1,2]
// i=3: h=6, heights[2]=5 < 6, push 3. stack=[1,2,3]
// i=4: h=2, heights[3]=6 > 2 → pop 3
//       height=6, width=4-2-1=1, area=6. maxArea=6
//       heights[2]=5 > 2 → pop 2
//       height=5, width=4-1-1=2, area=10. maxArea=10
//       heights[1]=1 < 2, stop. push 4. stack=[1,4]
// i=5: h=3, heights[4]=2 < 3, push 5. stack=[1,4,5]
// i=6: h=0 (sentinel), heights[5]=3 > 0 → pop 5
//       height=3, width=6-4-1=1, area=3
//       heights[4]=2 > 0 → pop 4
//       height=2, width=6-1-1=4, area=8
//       heights[1]=1 > 0 → pop 1
//       height=1, width=6 (stack empty), area=6
// maxArea = 10 ✓ (bar of height 5, width 2: indices 2-3)
```

---

# ═══════════════════════════════════════
# SECTION 10 — DSA: TREES (DEEP)
# ═══════════════════════════════════════

---

## Q10.1 — Find the Lowest Common Ancestor (LCA) of two nodes in a Binary Tree.

**IDEAL ANSWER:**
```cpp
// Key insight: LCA is the deepest node that has both p and q as descendants
// (a node counts as its own descendant)

TreeNode* lowestCommonAncestor(TreeNode* root, TreeNode* p, TreeNode* q) {
    // Base cases
    if (!root) return nullptr;
    if (root == p || root == q) return root; // Found one of them
    
    // Recurse on both sides
    TreeNode* left  = lowestCommonAncestor(root->left, p, q);
    TreeNode* right = lowestCommonAncestor(root->right, p, q);
    
    if (left && right) return root; // p on one side, q on other → root is LCA
    return left ? left : right;     // Both on same side → that side has the LCA
}

// DRY RUN on this tree:
//         3
//       /   \
//      5     1
//     / \   / \
//    6   2 0   8
//       / \
//      7   4
// Find LCA(5, 1):
// At 3: left=LCA(5,1) from subtree rooted at 5, right=LCA(5,1) from subtree rooted at 1
//   At 5: root==5==p → return 5
//   At 1: root==1==q → return 1
// Back at 3: left=5, right=1 → BOTH non-null → return 3 ✓

// Find LCA(5, 4):
// At 3: recurse left and right
//   At 5: root==5==p → return 5 (even though 4 is in its subtree)
//   At 1: no match anywhere → return null
// Back at 3: left=5, right=null → return left=5 ✓
// Time: O(n), Space: O(h) where h=height
```

---

**INTERVIEWER CROSS-QUESTION 1:** Check if a binary tree is a valid BST. The obvious recursive solution has a common bug — what is it?

**IDEAL ANSWER:**
```cpp
// WRONG APPROACH — only checks immediate parent-child:
bool isValidBST_wrong(TreeNode* root) {
    if (!root) return true;
    if (root->left && root->left->val >= root->val) return false;
    if (root->right && root->right->val <= root->val) return false;
    return isValidBST_wrong(root->left) && isValidBST_wrong(root->right);
}

// BUG: This tree passes the wrong approach but is NOT a valid BST:
//       5
//      / \
//     1   7
//          \
//           3   ← 3 < 5 (root), but it's in the right subtree → INVALID
// isValidBST_wrong returns true (only checks 7>3 locally) ← WRONG

// CORRECT APPROACH — pass min/max bounds down the recursion
bool isValidBST(TreeNode* root, long min = LONG_MIN, long max = LONG_MAX) {
    if (!root) return true;
    if (root->val <= min || root->val >= max) return false;
    return isValidBST(root->left, min, root->val) &&   // Left subtree: max becomes current val
           isValidBST(root->right, root->val, max);    // Right subtree: min becomes current val
}
// For node 3 (right child of 7, right child of 5):
// bounds become: min=5 (from root), max=7 (from 7's right)
// 3 <= min(5) → return false ✓ — correctly identified as invalid
```

---

**INTERVIEWER CROSS-QUESTION 2:** Serialize and deserialize a binary tree. How does LeetCode do it?

**IDEAL ANSWER:**
```cpp
// LeetCode format: level-order with "null" for missing nodes
// "1,2,3,null,null,4,5"

class Codec {
public:
    // Serialize: BFS level-order
    string serialize(TreeNode* root) {
        if (!root) return "null";
        
        string result = "";
        queue<TreeNode*> q;
        q.push(root);
        
        while (!q.empty()) {
            TreeNode* node = q.front(); q.pop();
            
            if (!node) {
                result += "null,";
                continue;
            }
            
            result += to_string(node->val) + ",";
            q.push(node->left);   // Push even if null — important for structure
            q.push(node->right);
        }
        
        return result;
    }
    
    // Deserialize: rebuild from level-order string
    TreeNode* deserialize(string data) {
        if (data == "null") return nullptr;
        
        istringstream ss(data);
        string token;
        getline(ss, token, ',');
        
        TreeNode* root = new TreeNode(stoi(token));
        queue<TreeNode*> q;
        q.push(root);
        
        while (!q.empty() && getline(ss, token, ',')) {
            TreeNode* node = q.front(); q.pop();
            
            // Left child
            if (token != "null") {
                node->left = new TreeNode(stoi(token));
                q.push(node->left);
            }
            
            // Right child
            if (getline(ss, token, ',') && token != "null") {
                node->right = new TreeNode(stoi(token));
                q.push(node->right);
            }
        }
        
        return root;
    }
};
```

---

# ═══════════════════════════════════════
# SECTION 11 — DSA: RECURSION & DP (DEEP)
# ═══════════════════════════════════════

---

## Q11.1 — Coin Change problem. Brute force → optimized. Dry run.

**IDEAL ANSWER:**
```cpp
// Problem: Given coins=[1,5,10,25] and amount=30, find minimum coins needed

// ═══ APPROACH 1: Brute Force Recursion — O(S^n) time ═══
int coinChange_brute(vector<int>& coins, int amount) {
    if (amount == 0) return 0;
    if (amount < 0) return INT_MAX;
    
    int minCoins = INT_MAX;
    for (int coin : coins) {
        int sub = coinChange_brute(coins, amount - coin);
        if (sub != INT_MAX) {
            minCoins = min(minCoins, sub + 1);
        }
    }
    return minCoins;
}
// Problem: computes same subproblems millions of times

// ═══ APPROACH 2: Memoization (Top-Down DP) — O(S*n) time ═══
unordered_map<int, int> memo;
int coinChange_memo(vector<int>& coins, int amount) {
    if (amount == 0) return 0;
    if (amount < 0) return INT_MAX;
    if (memo.count(amount)) return memo[amount];
    
    int minCoins = INT_MAX;
    for (int coin : coins) {
        int sub = coinChange_memo(coins, amount - coin);
        if (sub != INT_MAX) minCoins = min(minCoins, sub + 1);
    }
    return memo[amount] = minCoins;
}

// ═══ APPROACH 3: Bottom-Up DP — O(S*n) time, O(S) space ═══
int coinChange(vector<int>& coins, int amount) {
    vector<int> dp(amount + 1, INT_MAX); // dp[i] = min coins for amount i
    dp[0] = 0; // Base case: 0 coins for amount 0
    
    for (int i = 1; i <= amount; i++) {
        for (int coin : coins) {
            if (coin <= i && dp[i - coin] != INT_MAX) {
                dp[i] = min(dp[i], dp[i - coin] + 1);
            }
        }
    }
    
    return dp[amount] == INT_MAX ? -1 : dp[amount];
}

// DRY RUN: coins=[1,5], amount=6
// dp = [0, INF, INF, INF, INF, INF, INF]
// i=1: coin=1: dp[1]=min(INF, dp[0]+1)=1. coin=5: 5>1, skip. dp[1]=1
// i=2: coin=1: dp[2]=min(INF, dp[1]+1)=2. dp[2]=2
// i=3: dp[3]=3
// i=4: dp[4]=4
// i=5: coin=1: dp[5]=min(INF, dp[4]+1)=5. coin=5: dp[5]=min(5,dp[0]+1)=1. dp[5]=1
// i=6: coin=1: dp[6]=min(INF, dp[5]+1)=2. coin=5: dp[6]=min(2,dp[1]+1)=2. dp[6]=2
// Answer: 2 coins (5+1) ✓
```

---

**INTERVIEWER CROSS-QUESTION:** What's the difference between Greedy and DP? Would greedy work for coin change?

**IDEAL ANSWER:**
> "**Greedy:** Makes the locally optimal choice at each step, hoping it leads to globally optimal. Fast: O(n log n) or O(n).
>
> **DP:** Breaks into overlapping subproblems, solves each once, combines. O(n*m) typically.
>
> **Greedy for Coin Change:** Works ONLY for specific coin systems (canonical systems — like US coins: 1,5,10,25). For US coins, always pick the largest denomination ≤ remaining amount. This gives optimal result.
>
> **Greedy FAILS for:** coins = [1, 3, 4], amount = 6.
> - Greedy: pick 4 (remaining=2), pick 1 (remaining=1), pick 1 → 3 coins
> - Optimal: pick 3 + 3 → 2 coins
>
> So always use DP unless you can prove the coin system is canonical. In interviews, default to DP."

---

# ═══════════════════════════════════════
# SECTION 12 — WEB DEVELOPMENT (DEEP)
# ═══════════════════════════════════════

---

## Q12.1 — What happens from URL entry to page render? Every step.

**IDEAL ANSWER:**
> "Complete flow for `https://codefusion-collaborative-editor.vercel.app`:
>
> **1. URL Parsing:** Browser identifies scheme (https), host (codefusion-collaborative-editor.vercel.app), path (/), port (443 default for https).
>
> **2. DNS Resolution:**
> - Check browser DNS cache → OS DNS cache → Router DNS cache → ISP DNS resolver
> - If none: recursive DNS query to root nameservers → TLD nameservers (.app) → Vercel's nameservers
> - Returns IP address of Vercel's edge server
>
> **3. TCP Connection:**
> - 3-way handshake: SYN → SYN-ACK → ACK
> - Establishes reliable connection to server on port 443
>
> **4. TLS Handshake (because HTTPS):**
> - Client: 'Hello, I support TLS 1.3, here are my cipher suites'
> - Server: 'Hello, here's my certificate (signed by Let's Encrypt CA), let's use AES-256'
> - Client verifies certificate against CA trust store
> - Key exchange (ECDHE) → both sides compute session key
> - Encrypted tunnel established
>
> **5. HTTP Request:**
> - `GET / HTTP/2` with headers: Host, Accept, Accept-Encoding, Cookie, etc.
>
> **6. Server Response:**
> - Vercel edge returns index.html (200 OK)
> - Also sends: Content-Type, Cache-Control, Content-Encoding (gzip)
>
> **7. HTML Parsing:**
> - Browser parses HTML token by token, builds DOM tree
> - Encounters `<link rel='stylesheet'>` → fetch CSS (blocks rendering)
> - Encounters `<script src>` → fetch JS (blocks parsing unless defer/async)
>
> **8. CSSOM Construction:**
> - CSS parsed into CSSOM (CSS Object Model)
>
> **9. Render Tree:** DOM + CSSOM combined into render tree (only visible elements)
>
> **10. Layout (Reflow):** Calculate position and size of every element
>
> **11. Paint:** Pixels drawn to screen layer by layer
>
> **12. Compositing:** Layers combined by GPU, displayed to screen
>
> **13. React hydration:** React JS downloads, React attaches event listeners to server-rendered HTML (or mounts fresh if CSR)"

---

**INTERVIEWER CROSS-QUESTION 1:** What's the difference between `defer` and `async` on a script tag? What would you use for CodeFusion?

**IDEAL ANSWER:**
```html
<!-- Normal: blocks HTML parsing while script is fetched AND executed -->
<script src="app.js"></script>

<!-- async: fetches in parallel with HTML parsing. 
     Executes IMMEDIATELY when downloaded — pauses HTML parsing.
     Order of execution: NOT guaranteed (whichever downloads first runs first) -->
<script async src="analytics.js"></script>

<!-- defer: fetches in parallel with HTML parsing.
     Executes AFTER HTML parsing is complete, BEFORE DOMContentLoaded.
     Order of execution: GUARANTEED (in document order) -->
<script defer src="app.js"></script>
```
> "For CodeFusion:
> - Main React bundle: `defer` — needs DOM to be ready, and order matters if there are multiple scripts
> - Analytics (e.g., Google Analytics): `async` — doesn't depend on DOM, we want it loaded ASAP, order doesn't matter
> - Critical polyfills: no defer/async — must run before everything else
>
> Vite automatically handles this in production — it generates `<script type='module'>` which behaves like defer by default in modern browsers."

---

**INTERVIEWER CROSS-QUESTION 2:** What is CORS? You're building CodeFusion's API. How do you configure it correctly?

**IDEAL ANSWER:**
> "CORS (Cross-Origin Resource Sharing): Browser security mechanism that blocks a web page from making requests to a different origin (domain + protocol + port) than the one that served the page.
>
> Example: `codefusion-app.vercel.app` (frontend) makes a fetch to `codefusion-api.railway.app` (backend) — different origins → browser blocks it by default.
>
> The browser sends a **preflight request** (OPTIONS) asking: 'Is this origin allowed?'
> The server must respond with appropriate CORS headers.
```javascript
// Express.js CORS configuration
const cors = require('cors');

app.use(cors({
  origin: [
    'https://codefusion-collaborative-editor.vercel.app', // Production frontend
    'http://localhost:5173',                               // Local dev (Vite default port)
  ],
  methods: ['GET', 'POST', 'PUT', 'DELETE', 'OPTIONS'],
  allowedHeaders: ['Content-Type', 'Authorization'],
  credentials: true,          // Allow cookies/auth headers
  maxAge: 86400               // Cache preflight for 24h — don't preflight every request
}));

// What happens if you set origin: '*' ?
// Allows ALL origins — fine for public APIs but DANGEROUS for authenticated routes
// If credentials: true, you CANNOT use origin: '*' — browser blocks it
```
> "Common mistake: Setting `origin: '*'` with `credentials: true` — browsers refuse this combination. You must specify exact origins when cookies or auth headers are involved."

---

**INTERVIEWER CROSS-QUESTION 3:** Explain event bubbling and event delegation. Use a CodeFusion example.

**IDEAL ANSWER:**
```javascript
// Event BUBBLING: Events propagate from target → parent → ... → document
// In CodeFusion's room list: clicking a room card
//
// HTML structure:
// <div id="rooms-container">
//   <div class="room-card" data-room-id="abc">
//     <span class="room-name">Room 1</span>   ← click happens here
//     <button class="join-btn">Join</button>
//   </div>
//   <div class="room-card" data-room-id="xyz">...
//   </div>
// </div>

// WITHOUT event delegation — one listener per room card:
document.querySelectorAll('.room-card').forEach(card => {
  card.addEventListener('click', (e) => {
    const roomId = card.dataset.roomId;
    joinRoom(roomId);
  });
});
// Problem: If 100 rooms dynamically added → 100 listeners in memory.
// Newly added rooms DON'T get listeners (they weren't there at querySelectorAll time)

// WITH event delegation — one listener on the container:
document.getElementById('rooms-container').addEventListener('click', (e) => {
  const card = e.target.closest('.room-card'); // Works even if clicked on <span> inside
  if (!card) return; // Clicked somewhere in container but not on a card
  
  const roomId = card.dataset.roomId;
  joinRoom(roomId);
});
// Benefits:
// - Only 1 event listener regardless of how many rooms
// - Works for dynamically added rooms automatically
// - Less memory, better performance

// STOP PROPAGATION:
joinBtn.addEventListener('click', (e) => {
  e.stopPropagation(); // Prevent the click from bubbling up to the container
  // This prevents the container's listener from also firing
});
```

---

# ═══════════════════════════════════════
# SECTION 13 — GIT / GITHUB (DEEP)
# ═══════════════════════════════════════

---

## Q13.1 — Explain git's internal object model. What actually IS a commit?

**IDEAL ANSWER:**
> "Git stores everything as objects in `.git/objects`. Four object types:
>
> **Blob:** Contents of a single file. No filename. Just data.
> **Tree:** A directory. Maps filenames → blob hashes. Like a directory listing.
> **Commit:** Points to a tree (snapshot of all files), parent commit(s), author, timestamp, message.
> **Tag:** Named reference to a specific commit.
>
> When you `git commit`:
> 1. Git hashes your file contents → creates blob objects
> 2. Creates a tree object mapping filenames to blob hashes
> 3. Creates a commit object pointing to that tree + parent commit
> 4. Moves HEAD to point to the new commit
>
> This is why git is so fast at branching: a branch is just a file containing a 40-character commit hash. Creating a branch = writing one file. Merging = creating a commit with two parents."

---

**INTERVIEWER CROSS-QUESTION 1:** What's `git stash`? You're mid-feature and a production hotfix is needed. Walk me through exactly what you'd do.

**IDEAL ANSWER:**
```bash
# Scenario: I'm working on 'feature/room-permissions', production hotfix needed

# Step 1: Stash my incomplete work
git stash push -m "WIP: room permissions UI — incomplete"
# Creates a stash entry: your working directory is now CLEAN

# Step 2: Switch to main and create hotfix branch
git checkout main
git pull origin main                    # Get latest production state
git checkout -b hotfix/websocket-crash  # Create hotfix branch

# Step 3: Fix the bug
# ... make changes ...
git add -A
git commit -m "fix: prevent WebSocket crash on room disconnect"

# Step 4: Merge to main AND deploy
git checkout main
git merge hotfix/websocket-crash
git push origin main                    # Triggers Vercel deployment

# Step 5: Merge hotfix into develop too (so it's not lost when develop is deployed)
git checkout develop
git merge hotfix/websocket-crash

# Step 6: Return to feature branch and restore stash
git checkout feature/room-permissions
git stash pop                           # Restores your incomplete work
# If conflict: resolve manually, then git stash drop

# Step 7: Clean up
git branch -d hotfix/websocket-crash

# BONUS: Git stash commands
git stash list                          # See all stashes
git stash show stash@{0} -p            # See diff of stash
git stash pop                          # Apply and remove stash
git stash apply stash@{0}             # Apply but KEEP the stash (for applying to multiple branches)
git stash drop stash@{0}              # Delete a stash
```

---

**INTERVIEWER CROSS-QUESTION 2:** What's the difference between `git reset` and `git revert`? When does each break team workflow?

**IDEAL ANSWER:**
```bash
# ═══ git reset — REWRITES HISTORY ═══
git reset --soft HEAD~1   # Undo last commit, keep changes STAGED
git reset --mixed HEAD~1  # Undo last commit, keep changes UNSTAGED (default)
git reset --hard HEAD~1   # Undo last commit, DISCARD changes entirely

# WHEN IT BREAKS THINGS:
# If you reset a commit that other team members have already pulled:
# Your history: A → B → C (you reset to B, C is gone)
# Their history: A → B → C → D (they built on C)
# On push: git push --force overwrites their C → D work. CATASTROPHIC.

# ═══ git revert — ADDS A NEW COMMIT ═══
git revert HEAD           # Creates NEW commit that undoes HEAD's changes
git revert abc123         # Undo any specific commit

# Output: new commit "Revert: 'your last commit message'"
# History remains: A → B → C → C' (C' undoes C)

# SAFE for shared branches — doesn't rewrite history others have
# Others can pull C' without conflict

# ═══ RULE ═══
# Local/private branch: git reset is fine
# Shared/public branch: ALWAYS use git revert
# Golden rule: Never --force push to main or develop
```

---

# ═══════════════════════════════════════
# SECTION 14 — DEBUGGING SCENARIOS
# ═══════════════════════════════════════

---

## Q14.1 — CodeFusion bug: Users in the same room are seeing different code after 10 minutes of collaboration. How do you debug this?

**IDEAL ANSWER (structured debugging approach):**
> "I'd follow a systematic approach:
>
> **Step 1: Reproduce deterministically**
> - Open two browser tabs, same room
> - Note exact conditions: both typing simultaneously? One idle? Network throttling?
> - Can I reproduce consistently or is it intermittent?
>
> **Step 2: Identify where divergence occurs**
> - Add server-side logging: on every `code-change` event, log `{socketId, roomId, codeLength, timestamp}`
> - Check logs: is the server receiving both users' events? Is it broadcasting to both?
> - Add client-side logging: on every `code-change` receive, log `{fromSocket, newCodeLength}`
>
> **Step 3: Hypothesis generation**
```
Hypotheses in order of likelihood:
1. Race condition: simultaneous edits, last-write-wins (most likely given the problem description)
2. One user's code-change events are being dropped (network issue)
3. Socket.io room membership is wrong — user joined different room IDs
4. useEffect cleanup is removing the event listener mid-session
5. Monaco Editor's onChange firing multiple times per edit (debouncing issue)
```
>
> **Step 4: Test hypothesis 1 (simultaneous edits)**
> - In browser console: `performance.now()` around emit and receive events
> - If timestamps show both users emitting within the same 50ms window → confirmed race condition
>
> **Step 5: Fix**
> - Short-term: debounce code-change events (only send if no new changes in 200ms)
> - Real fix: Implement Yjs CRDT for convergent replicated data
>
> **Step 6: Verify fix**
> - Test under artificial network latency (Chrome DevTools → Network → Slow 3G)
> - Automated test: puppeteer script with two simultaneous browser sessions"

---

## Q14.2 — Your Trackify app is slow. First load is 8 seconds. Production. How do you diagnose and fix it?

**IDEAL ANSWER:**
> "**Step 1: Measure, don't guess**
> - Chrome DevTools → Performance → Record page load
> - Lighthouse audit (F12 → Lighthouse) → gets LCP, FCP, TTI, bundle sizes
> - Network tab: which resources take longest? JS? CSS? API calls?
>
> **Step 2: Common culprits and their signatures**
```
Symptom: Large JS bundle (>500KB)
 → Check: Network tab → app.js size
 → Fix: Code splitting (dynamic imports), tree shaking, drop unused dependencies
    vite-bundle-visualizer: run and find the fat packages

Symptom: Long waterfall of requests
 → Check: Network tab → cascade of requests starting after HTML
 → Fix: Preload critical resources: <link rel='preload' href='main.js' as='script'>
    HTTP/2 multiplexing (Vercel does this automatically)

Symptom: Slow Chart.js initialization
 → Check: Performance tab → long JS execution time after bundle loads
 → Fix: Lazy load charts (only render when scrolled into view via IntersectionObserver)
    Use Web Workers for heavy data processing

Symptom: Uncompressed assets
 → Check: Response headers — Content-Encoding should be 'gzip' or 'br'
 → Fix: Vercel does this automatically; if custom server, enable compression middleware

Symptom: No caching
 → Check: Response headers — Cache-Control
 → Fix: Static assets (JS, CSS with content hashes): Cache-Control: max-age=31536000, immutable
    HTML: Cache-Control: no-cache (so users always get latest HTML with new asset hashes)
```
>
> **Concrete fixes for Trackify specifically:**
```javascript
// 1. Lazy load charts — only load Chart.js when component is visible
const StudyChart = lazy(() => import('./charts/StudyStreakChart'));

// 2. Virtualize long lists (if Trackify shows a student roster)
// React-window: only renders visible rows
import { FixedSizeList } from 'react-window';

// 3. Move data processing to Web Worker
const worker = new Worker('./dataProcessor.js');
worker.postMessage({ records, dateRange });
worker.onmessage = (e) => setProcessedData(e.data);

// 4. Check bundle: run this after build
// vite build && npx vite-bundle-visualizer
// Look for: lodash (replace with lodash-es for tree shaking), moment.js (replace with date-fns)
```"

---

*[Continued in Part 3: Behavioral + HR + Pressure + Rapid Fire + Final Prep]*
