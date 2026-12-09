# Assignment 11: AI-Based Job Recruitment Platform

## 1. Name

**Name:** YOUR NAME HERE
**Assignment No.:** 11
**Title:** AI-Based Job Recruitment Platform

## 2. Problem Statement

A recruitment company requires a system to efficiently manage candidate profiles and the hiring process. The system should allow recruiters to add, update, remove, and search candidate records based on a unique Candidate ID. Candidate record should be organized using a Binary Search Tree (BST) to enable efficient searching. The system should generate candidate reports using Preorder, Inorder, Postorder, and Level-order tree traversals. To assist recruiters in selecting the most suitable candidates, applicants should be ranked according to their skill scores and interview performance using a Binary Heap.

## 3. Theory

### BST keyed by Candidate ID
Every candidate is a BST node. Add, search, update and remove all follow the BST ordering rule in O(h). Deleting a node with two children copies its inorder successor into it and deletes that successor.

### Reports using traversals
| Traversal | Order | Use in this system |
|---|---|---|
| Inorder | L, Root, R | Candidates sorted by ID |
| Preorder | Root, L, R | Shows how the tree was built / backup |
| Postorder | L, R, Root | Processing children before parents |
| Level-order | Level by level (queue) | Shows tree shape from top to bottom |

### Ranking with a Binary Heap
A **max-heap** keyed on a combined score:

`score = 0.6 x skill score + 0.4 x interview score`

All candidates are pushed into the heap (O(log n) each). Repeated `pop` returns candidates from best to worst, so the top recruiter choice is always available in O(1) and the full ranking costs O(n log n) (heap sort idea).

## 4. Code

Language: C++ (compile with `g++ -std=c++17 main.cpp -o main`)

```cpp
#include <iostream>
#include <vector>
#include <queue>
#include <iomanip>
using namespace std;

struct Candidate { int id; string name, role; double skill, interview; };
double score(const Candidate& c) { return 0.6 * c.skill + 0.4 * c.interview; }   // weighted rank score

struct Node { Candidate c; Node *l = nullptr, *r = nullptr; Node(Candidate x) : c(x) {} };

class CandidateBST {
    Node* root = nullptr;
    Node* ins(Node* n, const Candidate& c, bool& ok) {
        if (!n) { ok = true; return new Node(c); }
        if (c.id < n->c.id) n->l = ins(n->l, c, ok); else if (c.id > n->c.id) n->r = ins(n->r, c, ok);
        return n;
    }
    Node* mn(Node* n) { while (n->l) n = n->l; return n; }
    Node* del(Node* n, int id, bool& ok) {
        if (!n) return nullptr;
        if (id < n->c.id) n->l = del(n->l, id, ok);
        else if (id > n->c.id) n->r = del(n->r, id, ok);
        else {
            ok = true;
            if (!n->l) { Node* t = n->r; delete n; return t; }
            if (!n->r) { Node* t = n->l; delete n; return t; }
            Node* s = mn(n->r); n->c = s->c; bool d; n->r = del(n->r, s->c.id, d);
        }
        return n;
    }
    void pre(Node* n, vector<Candidate>& o)  { if (n) { o.push_back(n->c); pre(n->l, o); pre(n->r, o); } }
    void in(Node* n, vector<Candidate>& o)   { if (n) { in(n->l, o); o.push_back(n->c); in(n->r, o); } }
    void post(Node* n, vector<Candidate>& o) { if (n) { post(n->l, o); post(n->r, o); o.push_back(n->c); } }
public:
    bool add(const Candidate& c) { bool ok = false; root = ins(root, c, ok); return ok; }
    bool remove(int id) { bool ok = false; root = del(root, id, ok); return ok; }
    Node* search(int id) { Node* c = root; while (c && c->c.id != id) c = id < c->c.id ? c->l : c->r; return c; }
    bool update(int id, double skill, double interview) { Node* n = search(id); if (!n) return false; n->c.skill = skill; n->c.interview = interview; return true; }
    vector<Candidate> preorder()  { vector<Candidate> o; pre(root, o);  return o; }
    vector<Candidate> inorder()   { vector<Candidate> o; in(root, o);   return o; }
    vector<Candidate> postorder() { vector<Candidate> o; post(root, o); return o; }
    vector<Candidate> levelorder() {
        vector<Candidate> o; queue<Node*> q; if (root) q.push(root);
        while (!q.empty()) { Node* c = q.front(); q.pop(); o.push_back(c->c); if (c->l) q.push(c->l); if (c->r) q.push(c->r); }
        return o;
    }
};

class MaxHeap {                                       // ranks by combined score
    vector<Candidate> h;
public:
    void push(const Candidate& c) {
        h.push_back(c); int i = h.size() - 1;
        while (i > 0 && score(h[i]) > score(h[(i-1)/2])) { swap(h[i], h[(i-1)/2]); i = (i-1)/2; }
    }
    bool pop(Candidate& c) {
        if (h.empty()) return false;
        c = h[0]; h[0] = h.back(); h.pop_back();
        int i = 0, n = h.size();
        while (true) {
            int l = 2*i+1, r = 2*i+2, b = i;
            if (l < n && score(h[l]) > score(h[b])) b = l;
            if (r < n && score(h[r]) > score(h[b])) b = r;
            if (b == i) break;
            swap(h[i], h[b]); i = b;
        }
        return true;
    }
};

void print(const string& title, const vector<Candidate>& v) {
    cout << fixed << setprecision(1);
    cout << "\n--- " << title << " ---\n";
    cout << left << setw(6) << "ID" << setw(12) << "Name" << setw(16) << "Role" << setw(8) << "Skill" << setw(11) << "Interview" << "Score\n";
    for (auto& c : v)
        cout << left << setw(6) << c.id << setw(12) << c.name << setw(16) << c.role << setw(8) << c.skill << setw(11) << c.interview
             << score(c) << "\n";
}

int main() {
    CandidateBST bst;
    vector<Candidate> in = {
        {50, "Aditi",  "ML Engineer",  88, 82}, {30, "Rohit",  "Data Analyst", 75, 90},
        {70, "Sanya",  "ML Engineer",  92, 85}, {20, "Vivek",  "Backend Dev",  60, 70},
        {40, "Pooja",  "Data Analyst", 81, 78}, {60, "Yash",   "Backend Dev",  70, 65},
        {80, "Neelam", "ML Engineer",  95, 91}};
    cout << "=== Add candidates ===\n";
    for (auto& c : in) cout << "Add " << c.id << " " << c.name << " : " << (bst.add(c) ? "ok" : "duplicate") << "\n";
    cout << "Add 50 again : " << (bst.add({50, "Dup", "X", 1, 1}) ? "ok" : "duplicate rejected") << "\n";

    print("Inorder report (sorted by Candidate ID)", bst.inorder());
    print("Preorder report", bst.preorder());
    print("Postorder report", bst.postorder());
    print("Level-order report", bst.levelorder());

    cout << "\n=== Search ===\n";
    for (int id : {60, 99}) { Node* n = bst.search(id); cout << "ID " << id << " : " << (n ? n->c.name + " (" + n->c.role + ")" : string("not found")) << "\n"; }

    cout << "\n=== Update and remove ===\n";
    cout << "Update 20 (skill 72, interview 80): " << (bst.update(20, 72, 80) ? "done" : "not found") << "\n";
    cout << "Remove 30: " << (bst.remove(30) ? "done" : "not found") << "\n";
    cout << "Remove 55: " << (bst.remove(55) ? "done" : "not found") << "\n";
    print("Inorder report after changes", bst.inorder());

    cout << "\n=== Ranking with Binary Heap (score = 0.6*skill + 0.4*interview) ===\n";
    MaxHeap heap;
    for (auto& c : bst.inorder()) heap.push(c);
    Candidate c; int rank = 1;
    while (heap.pop(c)) cout << "Rank " << rank++ << ": " << c.name << " (" << c.role << ") score " << fixed << setprecision(1) << score(c) << "\n";
    return 0;
}
```

## 5. Output

```text
=== Add candidates ===
Add 50 Aditi : ok
Add 30 Rohit : ok
Add 70 Sanya : ok
Add 20 Vivek : ok
Add 40 Pooja : ok
Add 60 Yash : ok
Add 80 Neelam : ok
Add 50 again : duplicate rejected

--- Inorder report (sorted by Candidate ID) ---
ID    Name        Role            Skill   Interview  Score
20    Vivek       Backend Dev     60.0    70.0       64.0
30    Rohit       Data Analyst    75.0    90.0       81.0
40    Pooja       Data Analyst    81.0    78.0       79.8
50    Aditi       ML Engineer     88.0    82.0       85.6
60    Yash        Backend Dev     70.0    65.0       68.0
70    Sanya       ML Engineer     92.0    85.0       89.2
80    Neelam      ML Engineer     95.0    91.0       93.4

--- Preorder report ---
ID    Name        Role            Skill   Interview  Score
50    Aditi       ML Engineer     88.0    82.0       85.6
30    Rohit       Data Analyst    75.0    90.0       81.0
20    Vivek       Backend Dev     60.0    70.0       64.0
40    Pooja       Data Analyst    81.0    78.0       79.8
70    Sanya       ML Engineer     92.0    85.0       89.2
60    Yash        Backend Dev     70.0    65.0       68.0
80    Neelam      ML Engineer     95.0    91.0       93.4

--- Postorder report ---
ID    Name        Role            Skill   Interview  Score
20    Vivek       Backend Dev     60.0    70.0       64.0
40    Pooja       Data Analyst    81.0    78.0       79.8
30    Rohit       Data Analyst    75.0    90.0       81.0
60    Yash        Backend Dev     70.0    65.0       68.0
80    Neelam      ML Engineer     95.0    91.0       93.4
70    Sanya       ML Engineer     92.0    85.0       89.2
50    Aditi       ML Engineer     88.0    82.0       85.6

--- Level-order report ---
ID    Name        Role            Skill   Interview  Score
50    Aditi       ML Engineer     88.0    82.0       85.6
30    Rohit       Data Analyst    75.0    90.0       81.0
70    Sanya       ML Engineer     92.0    85.0       89.2
20    Vivek       Backend Dev     60.0    70.0       64.0
40    Pooja       Data Analyst    81.0    78.0       79.8
60    Yash        Backend Dev     70.0    65.0       68.0
80    Neelam      ML Engineer     95.0    91.0       93.4

=== Search ===
ID 60 : Yash (Backend Dev)
ID 99 : not found

=== Update and remove ===
Update 20 (skill 72, interview 80): done
Remove 30: done
Remove 55: not found

--- Inorder report after changes ---
ID    Name        Role            Skill   Interview  Score
20    Vivek       Backend Dev     72.0    80.0       75.2
40    Pooja       Data Analyst    81.0    78.0       79.8
50    Aditi       ML Engineer     88.0    82.0       85.6
60    Yash        Backend Dev     70.0    65.0       68.0
70    Sanya       ML Engineer     92.0    85.0       89.2
80    Neelam      ML Engineer     95.0    91.0       93.4

=== Ranking with Binary Heap (score = 0.6*skill + 0.4*interview) ===
Rank 1: Neelam (ML Engineer) score 93.4
Rank 2: Sanya (ML Engineer) score 89.2
Rank 3: Aditi (ML Engineer) score 85.6
Rank 4: Pooja (Data Analyst) score 79.8
Rank 5: Vivek (Backend Dev) score 75.2
Rank 6: Yash (Backend Dev) score 68.0
```
