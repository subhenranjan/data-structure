# Assignment 4: Smart Customer Service & Call Management System

## 1. Name

**Name:** YOUR NAME HERE
**Assignment No.:** 4
**Title:** Smart Customer Service & Call Management System

## 2. Problem Statement

A customer support center requires a system to efficiently manage customer service requests. Incoming customer calls should be processed in the order they are received using a Queue, while urgent customer requests should be handled using a Priority Queue. The system should maintain a history of recently resolved requests using a Stack, allowing support staff to review the latest interactions. Additionally, an automated Interactive Voice Response (IVR) system should guide customers through multiple support options using recursion. Students should implement appropriate Stack and Queue operations to simulate real-world customer service management.

## 3. Theory

### Queue (FIFO)
First-In-First-Out structure. `enqueue` adds at the rear, `dequeue` removes from the front, both O(1). Implemented here as a **circular array** so freed space is reused. Normal calls are served in arrival order.

### Priority Queue (Binary Heap)
Each element has a priority and the highest priority leaves first. A **binary max-heap** stored in an array gives O(log n) `push` (sift-up) and `pop` (sift-down). Ties are broken by arrival number so equal priorities remain first-come-first-served. Urgent calls use this structure.

### Stack (LIFO)
Last-In-First-Out structure with `push`, `pop` and `top` in O(1). Resolved requests are pushed on it, so the most recent interaction is always on top (history / undo).

### Recursion for IVR
An IVR menu is a tree: every menu has sub-options. A recursive function prints the menu, reads the caller's key, and calls itself for the chosen sub-menu. The **base case** is a leaf menu (no options) or the caller hanging up; an invalid key repeats the same menu.

## 4. Code

Language: C++ (compile with `g++ -std=c++17 main.cpp -o main`)

```cpp
#include <iostream>
#include <vector>
#include <iomanip>
using namespace std;

struct Request { int id; string customer, issue; int priority; int seq; };

// ---------- Circular Queue (FIFO) ----------
class Queue {
    static const int N = 20;
    Request a[N]; int front = 0, cnt = 0;
public:
    bool enqueue(const Request& r) { if (cnt == N) return false; a[(front + cnt) % N] = r; cnt++; return true; }
    bool dequeue(Request& r)       { if (!cnt) return false; r = a[front]; front = (front + 1) % N; cnt--; return true; }
    bool empty() const { return cnt == 0; }
    int size() const { return cnt; }
};

// ---------- Priority Queue (binary max-heap) ----------
class PriorityQueue {
    vector<Request> h;
    bool higher(const Request& x, const Request& y) const {       // x served before y ?
        return x.priority > y.priority || (x.priority == y.priority && x.seq < y.seq);
    }
public:
    void push(const Request& r) {
        h.push_back(r);
        int i = h.size() - 1;
        while (i > 0 && higher(h[i], h[(i - 1) / 2])) { swap(h[i], h[(i - 1) / 2]); i = (i - 1) / 2; }
    }
    bool pop(Request& r) {
        if (h.empty()) return false;
        r = h[0]; h[0] = h.back(); h.pop_back();
        int i = 0, n = h.size();
        while (true) {
            int l = 2 * i + 1, rr = 2 * i + 2, b = i;
            if (l < n && higher(h[l], h[b])) b = l;
            if (rr < n && higher(h[rr], h[b])) b = rr;
            if (b == i) break;
            swap(h[i], h[b]); i = b;
        }
        return true;
    }
    bool empty() const { return h.empty(); }
    int size() const { return h.size(); }
};

// ---------- Stack (LIFO) ----------
class Stack {
    static const int N = 50;
    Request a[N]; int top = -1;
public:
    bool push(const Request& r) { if (top == N - 1) return false; a[++top] = r; return true; }
    bool pop(Request& r)        { if (top < 0) return false; r = a[top--]; return true; }
    bool empty() const { return top < 0; }
    void showRecent(int k) const {
        for (int i = top, c = 0; i >= 0 && c < k; i--, c++)
            cout << "  #" << a[i].id << " " << a[i].customer << " - " << a[i].issue << "\n";
    }
};

// ---------- IVR using recursion ----------
struct Menu { string prompt; vector<Menu> options; };

void ivr(const Menu& m, const vector<int>& keys, size_t idx, int depth) {
    string ind(depth * 3, ' ');
    cout << ind << "IVR: \"" << m.prompt << "\"\n";
    if (m.options.empty()) { cout << ind << "-> End of menu: request routed / resolved.\n"; return; }
    for (size_t i = 0; i < m.options.size(); i++)
        cout << ind << "   Press " << i + 1 << " for " << m.options[i].prompt << "\n";
    if (idx >= keys.size()) { cout << ind << "(caller disconnected)\n"; return; }
    int k = keys[idx];
    if (k < 1 || k > (int)m.options.size()) {
        cout << ind << "Caller pressed " << k << " -> invalid option, repeating menu\n";
        ivr(m, keys, idx + 1, depth);             // recursion: same menu again
        return;
    }
    cout << ind << "Caller pressed " << k << "\n";
    ivr(m.options[k - 1], keys, idx + 1, depth + 1);   // recursion: go deeper
}

int main() {
    Queue normal; PriorityQueue urgent; Stack history;
    int seq = 0;
    auto incoming = [&](int id, string c, string issue, int pr) {
        Request r{id, c, issue, pr, seq++};
        if (pr > 0) { urgent.push(r); cout << "Urgent  request #" << id << " (" << c << ", priority " << pr << ") -> Priority Queue\n"; }
        else        { normal.enqueue(r); cout << "Normal  request #" << id << " (" << c << ") -> Queue\n"; }
    };

    cout << "=== Incoming calls ===\n";
    incoming(1, "Amit",   "Billing question", 0);
    incoming(2, "Neha",   "Internet down - business", 3);
    incoming(3, "Raj",    "Change address", 0);
    incoming(4, "Priya",  "Account hacked", 5);
    incoming(5, "Sameer", "Plan upgrade", 0);
    incoming(6, "Tina",   "Service outage in area", 3);

    cout << "\n=== Processing (urgent first by priority, then normal in arrival order) ===\n";
    Request r;
    while (!urgent.empty() || !normal.empty()) {
        bool u = false;
        if (!urgent.empty()) { urgent.pop(r); u = true; } else normal.dequeue(r);
        cout << "Resolved #" << r.id << " [" << (u ? "URGENT p" + to_string(r.priority) : string("NORMAL")) << "] "
             << r.customer << " - " << r.issue << "\n";
        history.push(r);
    }

    cout << "\n=== Recently resolved (Stack - latest first, top 3) ===\n";
    history.showRecent(3);

    cout << "\n=== Undo: reopen the latest resolved request ===\n";
    if (history.pop(r)) cout << "Reopened #" << r.id << " (" << r.customer << ")\n";

    Menu root{"Welcome to Smart Support", {
        {"Billing", {{"Check balance", {}}, {"Dispute a charge", {}}}},
        {"Technical Support", {{"Internet issue", {{"Restart router", {}}, {"Talk to an engineer", {}}}}, {"Mobile issue", {}}}},
        {"Talk to an agent", {}}}};

    cout << "\n=== IVR simulation 1 (keys: 2, 1, 2) ===\n";
    ivr(root, {2, 1, 2}, 0, 0);
    cout << "\n=== IVR simulation 2 (keys: 9, 1, 2) with an invalid key ===\n";
    ivr(root, {9, 1, 2}, 0, 0);
    return 0;
}
```

## 5. Output

```text
=== Incoming calls ===
Normal  request #1 (Amit) -> Queue
Urgent  request #2 (Neha, priority 3) -> Priority Queue
Normal  request #3 (Raj) -> Queue
Urgent  request #4 (Priya, priority 5) -> Priority Queue
Normal  request #5 (Sameer) -> Queue
Urgent  request #6 (Tina, priority 3) -> Priority Queue

=== Processing (urgent first by priority, then normal in arrival order) ===
Resolved #4 [URGENT p5] Priya - Account hacked
Resolved #2 [URGENT p3] Neha - Internet down - business
Resolved #6 [URGENT p3] Tina - Service outage in area
Resolved #1 [NORMAL] Amit - Billing question
Resolved #3 [NORMAL] Raj - Change address
Resolved #5 [NORMAL] Sameer - Plan upgrade

=== Recently resolved (Stack - latest first, top 3) ===
  #5 Sameer - Plan upgrade
  #3 Raj - Change address
  #1 Amit - Billing question

=== Undo: reopen the latest resolved request ===
Reopened #5 (Sameer)

=== IVR simulation 1 (keys: 2, 1, 2) ===
IVR: "Welcome to Smart Support"
   Press 1 for Billing
   Press 2 for Technical Support
   Press 3 for Talk to an agent
Caller pressed 2
   IVR: "Technical Support"
      Press 1 for Internet issue
      Press 2 for Mobile issue
   Caller pressed 1
      IVR: "Internet issue"
         Press 1 for Restart router
         Press 2 for Talk to an engineer
      Caller pressed 2
         IVR: "Talk to an engineer"
         -> End of menu: request routed / resolved.

=== IVR simulation 2 (keys: 9, 1, 2) with an invalid key ===
IVR: "Welcome to Smart Support"
   Press 1 for Billing
   Press 2 for Technical Support
   Press 3 for Talk to an agent
Caller pressed 9 -> invalid option, repeating menu
IVR: "Welcome to Smart Support"
   Press 1 for Billing
   Press 2 for Technical Support
   Press 3 for Talk to an agent
Caller pressed 1
   IVR: "Billing"
      Press 1 for Check balance
      Press 2 for Dispute a charge
   Caller pressed 2
      IVR: "Dispute a charge"
      -> End of menu: request routed / resolved.
```
