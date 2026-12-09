# Assignment 10: Smart File and Folder Management System

## 1. Name

**Name:** YOUR NAME HERE
**Assignment No.:** 10
**Title:** Smart File and Folder Management System

## 2. Problem Statement

A computer operating system requires a system to organize files and folders in a hierarchical directory structure. The system should allow users to create, delete, search, and display files and folders efficiently. The directory structure should be represented using a Tree, while file records should be organized using a Binary Search Tree (BST) for faster searching. The system should support Preorder, Inorder, Postorder, and Level-order traversals to display the directory structure in different ways. Frequently accessed files or high-priority system tasks should be managed using a Binary Heap to ensure efficient task scheduling.

## 3. Theory

### General tree for directories
A directory structure is naturally a tree: the root folder has children (folders or files), and every folder can have more children. Each node stores its name, a type flag (folder/file), a list of children and a parent pointer (used to build the full path). Create = add a child; delete = remove the node and free its whole subtree recursively; search = depth-first search.

### Traversals
* **Preorder** - visit the folder, then its children: prints the usual indented directory listing.
* **Postorder** - children first, then the folder: the order needed to delete or to compute folder sizes.
* **Level-order (BFS)** - level by level using a queue.
* **Inorder** - defined for binary trees; used on the file-record BST below, where it gives file names in alphabetical order.

### BST of file records
File names are the keys, so a file can be found in O(h) time (O(log n) when balanced) instead of scanning the whole tree.

### Binary Heap for tasks
A max-heap kept in an array: the parent is always >= its children, so the highest priority task is at index 0. `push` (sift-up) and `pop` (sift-down) both take O(log n); peeking at the top is O(1). It models the scheduler picking the most important system task next.

## 4. Code

Language: C++ (compile with `g++ -std=c++17 main.cpp -o main`)

```cpp
#include <iostream>
#include <vector>
#include <queue>
using namespace std;

// ================= Directory tree (general tree) =================
struct DirNode {
    string name; bool isDir;
    vector<DirNode*> kids; DirNode* parent;
    DirNode(string n, bool d, DirNode* p) : name(n), isDir(d), kids(), parent(p) {}
};

DirNode* findNode(DirNode* r, const string& nm) {                 // DFS search
    if (r->name == nm) return r;
    for (auto k : r->kids) if (DirNode* f = findNode(k, nm)) return f;
    return nullptr;
}
string pathOf(DirNode* n) { return n->parent ? pathOf(n->parent) + "/" + n->name : n->name; }

bool createNode(DirNode* root, const string& parent, const string& name, bool isDir) {
    DirNode* p = findNode(root, parent);
    if (!p || !p->isDir || findNode(root, name)) return false;
    p->kids.push_back(new DirNode(name, isDir, p));
    return true;
}
void freeTree(DirNode* n) { for (auto k : n->kids) freeTree(k); delete n; }
bool deleteNode(DirNode* root, const string& name) {
    DirNode* n = findNode(root, name);
    if (!n || !n->parent) return false;
    auto& s = n->parent->kids;
    for (size_t i = 0; i < s.size(); i++) if (s[i] == n) { s.erase(s.begin() + i); break; }
    freeTree(n); return true;
}
void showTree(DirNode* n, int d) {                                // preorder display
    cout << string(d * 3, ' ') << (d ? "|- " : "") << n->name << (n->isDir ? "/" : "") << "\n";
    for (auto k : n->kids) showTree(k, d + 1);
}
void postorderTree(DirNode* n) { for (auto k : n->kids) postorderTree(k); cout << n->name << " "; }
void levelorderTree(DirNode* r) {
    queue<DirNode*> q; q.push(r);
    while (!q.empty()) {
        int sz = q.size(); cout << "  ";
        while (sz--) { DirNode* c = q.front(); q.pop(); cout << c->name << "  "; for (auto k : c->kids) q.push(k); }
        cout << "\n";
    }
}

// ================= BST of file records (key = file name) =================
struct FileRec { string name; int sizeKB; };
struct BNode { FileRec f; BNode *l = nullptr, *r = nullptr; BNode(FileRec x) : f(x) {} };

BNode* bstInsert(BNode* n, FileRec f) {
    if (!n) return new BNode(f);
    if (f.name < n->f.name) n->l = bstInsert(n->l, f); else if (f.name > n->f.name) n->r = bstInsert(n->r, f);
    return n;
}
BNode* bstSearch(BNode* n, const string& k) {
    while (n && n->f.name != k) n = (k < n->f.name) ? n->l : n->r;
    return n;
}
BNode* bstMin(BNode* n) { while (n->l) n = n->l; return n; }
BNode* bstDelete(BNode* n, const string& k) {
    if (!n) return nullptr;
    if (k < n->f.name) n->l = bstDelete(n->l, k);
    else if (k > n->f.name) n->r = bstDelete(n->r, k);
    else {
        if (!n->l) { BNode* t = n->r; delete n; return t; }
        if (!n->r) { BNode* t = n->l; delete n; return t; }
        BNode* s = bstMin(n->r); n->f = s->f; n->r = bstDelete(n->r, s->f.name);
    }
    return n;
}
void pre(BNode* n)  { if (n) { cout << n->f.name << " "; pre(n->l); pre(n->r); } }
void in(BNode* n)   { if (n) { in(n->l); cout << n->f.name << " "; in(n->r); } }
void post(BNode* n) { if (n) { post(n->l); post(n->r); cout << n->f.name << " "; } }
void level(BNode* r) {
    queue<BNode*> q; if (r) q.push(r);
    while (!q.empty()) { BNode* c = q.front(); q.pop(); cout << c->f.name << " "; if (c->l) q.push(c->l); if (c->r) q.push(c->r); }
}

// ================= Binary max-heap for task scheduling =================
struct Task { string name; int priority; };
class MaxHeap {
    vector<Task> h;
public:
    void push(Task t) {
        h.push_back(t); int i = h.size() - 1;
        while (i > 0 && h[i].priority > h[(i-1)/2].priority) { swap(h[i], h[(i-1)/2]); i = (i-1)/2; }
    }
    bool pop(Task& t) {
        if (h.empty()) return false;
        t = h[0]; h[0] = h.back(); h.pop_back();
        int i = 0, n = h.size();
        while (true) {
            int l = 2*i+1, r = 2*i+2, b = i;
            if (l < n && h[l].priority > h[b].priority) b = l;
            if (r < n && h[r].priority > h[b].priority) b = r;
            if (b == i) break;
            swap(h[i], h[b]); i = b;
        }
        return true;
    }
};

int main() {
    DirNode* root = new DirNode("root", true, nullptr);
    BNode* files = nullptr;

    auto mkdir = [&](string p, string n) { cout << "mkdir " << n << " in " << p << " : " << (createNode(root, p, n, true) ? "ok" : "failed") << "\n"; };
    auto mkfile = [&](string p, string n, int kb) {
        bool ok = createNode(root, p, n, false);
        if (ok) files = bstInsert(files, {n, kb});
        cout << "create file " << n << " in " << p << " : " << (ok ? "ok" : "failed") << "\n";
    };

    cout << "=== Create folders and files ===\n";
    mkdir("root", "Documents"); mkdir("root", "Pictures"); mkdir("root", "Projects");
    mkdir("Projects", "CppLab");
    mkfile("Documents", "resume.docx", 120); mkfile("Documents", "notes.txt", 15);
    mkfile("Pictures", "photo1.jpg", 2400); mkfile("Pictures", "logo.png", 310);
    mkfile("CppLab", "main.cpp", 8); mkfile("CppLab", "tree.cpp", 12);
    mkfile("Documents", "notes.txt", 1);     // duplicate name

    cout << "\n=== Directory structure (Preorder display) ===\n";
    showTree(root, 0);
    cout << "\n=== Level-order display of directory tree ===\n";
    levelorderTree(root);
    cout << "\n=== Postorder display of directory tree ===\n  ";
    postorderTree(root); cout << "\n";

    cout << "\n=== Search ===\n";
    for (string s : {"tree.cpp", "CppLab", "missing.txt"}) {
        DirNode* n = findNode(root, s);
        cout << s << " : " << (n ? "found at " + pathOf(n) : string("not found")) << "\n";
    }
    BNode* r = bstSearch(files, "logo.png");
    cout << "BST file record search 'logo.png' : " << (r ? to_string(r->f.sizeKB) + " KB" : string("not found")) << "\n";

    cout << "\n=== BST traversals of file records ===\n";
    cout << "Preorder  : "; pre(files);  cout << "\n";
    cout << "Inorder   : "; in(files);   cout << "\n";
    cout << "Postorder : "; post(files); cout << "\n";
    cout << "Level-order: "; level(files); cout << "\n";

    cout << "\n=== Delete file 'notes.txt' and folder 'Pictures' ===\n";
    cout << "delete notes.txt : " << (deleteNode(root, "notes.txt") ? "ok" : "failed") << "\n";
    files = bstDelete(files, "notes.txt");
    files = bstDelete(files, "photo1.jpg"); files = bstDelete(files, "logo.png");   // files inside Pictures
    cout << "delete Pictures  : " << (deleteNode(root, "Pictures") ? "ok" : "failed") << "\n";
    showTree(root, 0);
    cout << "BST inorder now : "; in(files); cout << "\n";

    cout << "\n=== Task scheduling with Binary Heap (highest priority first) ===\n";
    MaxHeap tasks;
    tasks.push({"Open recent file", 2}); tasks.push({"Antivirus scan", 5}); tasks.push({"Backup documents", 3});
    tasks.push({"System update", 4}); tasks.push({"Clean temp files", 1});
    Task t;
    while (tasks.pop(t)) cout << "Running: " << t.name << " (priority " << t.priority << ")\n";
    return 0;
}
```

## 5. Output

```text
=== Create folders and files ===
mkdir Documents in root : ok
mkdir Pictures in root : ok
mkdir Projects in root : ok
mkdir CppLab in Projects : ok
create file resume.docx in Documents : ok
create file notes.txt in Documents : ok
create file photo1.jpg in Pictures : ok
create file logo.png in Pictures : ok
create file main.cpp in CppLab : ok
create file tree.cpp in CppLab : ok
create file notes.txt in Documents : failed

=== Directory structure (Preorder display) ===
root/
   |- Documents/
      |- resume.docx
      |- notes.txt
   |- Pictures/
      |- photo1.jpg
      |- logo.png
   |- Projects/
      |- CppLab/
         |- main.cpp
         |- tree.cpp

=== Level-order display of directory tree ===
  root  
  Documents  Pictures  Projects  
  resume.docx  notes.txt  photo1.jpg  logo.png  CppLab  
  main.cpp  tree.cpp  

=== Postorder display of directory tree ===
  resume.docx notes.txt Documents photo1.jpg logo.png Pictures main.cpp tree.cpp CppLab Projects root 

=== Search ===
tree.cpp : found at root/Projects/CppLab/tree.cpp
CppLab : found at root/Projects/CppLab
missing.txt : not found
BST file record search 'logo.png' : 310 KB

=== BST traversals of file records ===
Preorder  : resume.docx notes.txt logo.png main.cpp photo1.jpg tree.cpp 
Inorder   : logo.png main.cpp notes.txt photo1.jpg resume.docx tree.cpp 
Postorder : main.cpp logo.png photo1.jpg notes.txt tree.cpp resume.docx 
Level-order: resume.docx notes.txt tree.cpp logo.png photo1.jpg main.cpp 

=== Delete file 'notes.txt' and folder 'Pictures' ===
delete notes.txt : ok
delete Pictures  : ok
root/
   |- Documents/
      |- resume.docx
   |- Projects/
      |- CppLab/
         |- main.cpp
         |- tree.cpp
BST inorder now : main.cpp resume.docx tree.cpp 

=== Task scheduling with Binary Heap (highest priority first) ===
Running: Antivirus scan (priority 5)
Running: System update (priority 4)
Running: Backup documents (priority 3)
Running: Open recent file (priority 2)
Running: Clean temp files (priority 1)
```
