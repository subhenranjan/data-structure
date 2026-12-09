# Assignment 5: Smart Restaurant Order Management System

## 1. Name

**Name:** YOUR NAME HERE
**Assignment No.:** 5
**Title:** Smart Restaurant Order Management System

## 2. Problem Statement

A restaurant requires a system to manage customer orders efficiently. Orders should be processed in the order they are received using a Queue, while VIP orders should be handled with higher priority. The system should maintain a history of recently cancelled orders using a Stack and support menu navigation using recursion.

## 3. Theory

### Queue for regular orders
A FIFO circular queue guarantees that normal orders are cooked in the order in which they were placed. Cancelling an order that is not at the front is done by rebuilding the queue without that order, which keeps FIFO order intact.

### Priority queue for VIP orders
VIP orders go to a **binary max-heap** (priority 1-3). The kitchen always takes a VIP order first, highest level first, and equal levels are served in arrival order. Operations are O(log n).

### Stack for cancelled orders
Every cancelled order is pushed on a stack so that the most recently cancelled order is shown first (LIFO).

### Recursion for menu navigation
The restaurant menu is a tree (Main Menu > category > sub-category > dish). Two recursive functions are used:
* `printMenu` - displays the whole tree with indentation, one level deeper per recursive call;
* `findPath` - searches a dish recursively and builds the path from the root to it (backtracking when a branch fails).

## 4. Code

Language: C++ (compile with `g++ -std=c++17 main.cpp -o main`)

```cpp
#include <iostream>
#include <vector>
using namespace std;

struct Order { int id; string customer, item; int priority; int seq; };   // priority: 0 normal, 1-3 VIP levels

class Queue {
    static const int N = 30;
    Order a[N]; int front = 0, cnt = 0;
public:
    bool enqueue(const Order& o) { if (cnt == N) return false; a[(front + cnt) % N] = o; cnt++; return true; }
    bool dequeue(Order& o)       { if (!cnt) return false; o = a[front]; front = (front + 1) % N; cnt--; return true; }
    bool empty() const { return cnt == 0; }
    // remove an order by id (rebuild queue, keeps FIFO order)
    bool removeById(int id, Order& out) {
        bool found = false; int c = cnt;
        for (int i = 0; i < c; i++) {
            Order t; dequeue(t);
            if (t.id == id && !found) { out = t; found = true; } else enqueue(t);
        }
        return found;
    }
};

class VipHeap {                                   // binary max-heap on priority, FIFO on ties
    vector<Order> h;
    bool higher(const Order& x, const Order& y) const { return x.priority > y.priority || (x.priority == y.priority && x.seq < y.seq); }
    void up(int i)   { while (i > 0 && higher(h[i], h[(i-1)/2])) { swap(h[i], h[(i-1)/2]); i = (i-1)/2; } }
    void down(int i) {
        int n = h.size();
        while (true) {
            int l = 2*i+1, r = 2*i+2, b = i;
            if (l < n && higher(h[l], h[b])) b = l;
            if (r < n && higher(h[r], h[b])) b = r;
            if (b == i) break;
            swap(h[i], h[b]); i = b;
        }
    }
public:
    void push(const Order& o) { h.push_back(o); up(h.size() - 1); }
    bool pop(Order& o) { if (h.empty()) return false; o = h[0]; h[0] = h.back(); h.pop_back(); down(0); return true; }
    bool empty() const { return h.empty(); }
    bool removeById(int id, Order& out) {
        for (size_t i = 0; i < h.size(); i++) if (h[i].id == id) {
            out = h[i]; h[i] = h.back(); h.pop_back();
            for (int k = h.size() / 2 - 1; k >= 0; k--) down(k);    // re-heapify
            return true;
        }
        return false;
    }
};

class Stack {
    Order a[50]; int top = -1;
public:
    void push(const Order& o) { a[++top] = o; }
    bool pop(Order& o) { if (top < 0) return false; o = a[top--]; return true; }
    void show() const { for (int i = top; i >= 0; i--) cout << "  Order #" << a[i].id << " (" << a[i].customer << ", " << a[i].item << ")\n"; }
};

// ---------- Menu navigation with recursion ----------
struct MenuItem { string name; vector<MenuItem> sub; };

void printMenu(const MenuItem& m, int depth) {            // recursive display of the whole menu tree
    cout << string(depth * 3, ' ') << (depth ? "- " : "") << m.name << "\n";
    for (auto& s : m.sub) printMenu(s, depth + 1);
}
bool findPath(const MenuItem& m, const string& target, vector<string>& path) {   // recursive search
    path.push_back(m.name);
    if (m.name == target) return true;
    for (auto& s : m.sub) if (findPath(s, target, path)) return true;
    path.pop_back();
    return false;
}

int main() {
    Queue regular; VipHeap vip; Stack cancelled;
    int seq = 0;
    auto place = [&](int id, string c, string item, int pr) {
        Order o{id, c, item, pr, seq++};
        if (pr > 0) { vip.push(o); cout << "Order #" << id << " " << c << " (" << item << ") -> VIP priority " << pr << "\n"; }
        else        { regular.enqueue(o); cout << "Order #" << id << " " << c << " (" << item << ") -> regular queue\n"; }
    };

    cout << "=== Orders received ===\n";
    place(1, "Asha",   "Paneer Tikka", 0);
    place(2, "Mr. Shah", "Thali", 2);
    place(3, "Rahul",  "Veg Biryani", 0);
    place(4, "Ms. Iyer", "Pasta", 1);
    place(5, "Vikas",  "Dosa", 0);
    place(6, "Mr. Kapoor", "Steak", 3);

    cout << "\n=== Cancellations ===\n";
    Order o;
    if (regular.removeById(3, o)) { cancelled.push(o); cout << "Cancelled order #3 (regular)\n"; }
    if (vip.removeById(4, o))     { cancelled.push(o); cout << "Cancelled order #4 (VIP)\n"; }
    cout << "Cancel order #99: " << (regular.removeById(99, o) || vip.removeById(99, o) ? "done" : "not found") << "\n";

    cout << "\n=== Kitchen processing order (VIP first, then regular FIFO) ===\n";
    while (!vip.empty() || !regular.empty()) {
        if (!vip.empty()) { vip.pop(o); cout << "Preparing VIP(" << o.priority << ") order #" << o.id << " for " << o.customer << ": " << o.item << "\n"; }
        else { regular.dequeue(o); cout << "Preparing order #" << o.id << " for " << o.customer << ": " << o.item << "\n"; }
    }

    cout << "\n=== Recently cancelled orders (Stack, latest first) ===\n";
    cancelled.show();

    MenuItem menu{"Main Menu", {
        {"Starters", {{"Soup", {}}, {"Paneer Tikka", {}}}},
        {"Main Course", {{"Indian", {{"Thali", {}}, {"Veg Biryani", {}}}}, {"Italian", {{"Pasta", {}}, {"Pizza", {}}}}}},
        {"Desserts", {{"Ice Cream", {}}, {"Gulab Jamun", {}}}}}};

    cout << "\n=== Menu (recursive display) ===\n";
    printMenu(menu, 0);

    cout << "\n=== Menu navigation (recursive search) ===\n";
    for (string t : {"Pasta", "Gulab Jamun", "Sushi"}) {
        vector<string> path;
        if (findPath(menu, t, path)) { cout << t << " : "; for (size_t i = 0; i < path.size(); i++) cout << path[i] << (i + 1 < path.size() ? " > " : "\n"); }
        else cout << t << " : not on the menu\n";
    }
    return 0;
}
```

## 5. Output

```text
=== Orders received ===
Order #1 Asha (Paneer Tikka) -> regular queue
Order #2 Mr. Shah (Thali) -> VIP priority 2
Order #3 Rahul (Veg Biryani) -> regular queue
Order #4 Ms. Iyer (Pasta) -> VIP priority 1
Order #5 Vikas (Dosa) -> regular queue
Order #6 Mr. Kapoor (Steak) -> VIP priority 3

=== Cancellations ===
Cancelled order #3 (regular)
Cancelled order #4 (VIP)
Cancel order #99: not found

=== Kitchen processing order (VIP first, then regular FIFO) ===
Preparing VIP(3) order #6 for Mr. Kapoor: Steak
Preparing VIP(2) order #2 for Mr. Shah: Thali
Preparing order #1 for Asha: Paneer Tikka
Preparing order #5 for Vikas: Dosa

=== Recently cancelled orders (Stack, latest first) ===
  Order #4 (Ms. Iyer, Pasta)
  Order #3 (Rahul, Veg Biryani)

=== Menu (recursive display) ===
Main Menu
   - Starters
      - Soup
      - Paneer Tikka
   - Main Course
      - Indian
         - Thali
         - Veg Biryani
      - Italian
         - Pasta
         - Pizza
   - Desserts
      - Ice Cream
      - Gulab Jamun

=== Menu navigation (recursive search) ===
Pasta : Main Menu > Main Course > Italian > Pasta
Gulab Jamun : Main Menu > Desserts > Gulab Jamun
Sushi : not on the menu
```
