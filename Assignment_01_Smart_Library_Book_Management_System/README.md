# Assignment 1: Smart Library Book Management System

## 1. Name

**Name:** YOUR NAME HERE
**Assignment No.:** 1
**Title:** Smart Library Book Management System

## 2. Problem Statement

A university library requires a system to maintain book records, organize books by Book ID or Title, search for books efficiently, and generate reports of available books. Students should implement appropriate data structures to perform insertion, deletion, searching, sorting, and categorization of books. The system should also support department-wise organization of books and display records using different traversal techniques where applicable.

## 3. Theory

### Binary Search Tree (BST)
A BST is a binary tree in which every node's key is greater than all keys in its left subtree and smaller than all keys in its right subtree. Because of this ordering, search, insertion and deletion take **O(h)** time, where *h* is the height of the tree (O(log n) for a balanced tree, O(n) in the worst case).

In this program every book is a node keyed by **Book ID**.

| Operation | Idea | Time |
|---|---|---|
| Insert | Compare with the node, go left/right until a null link is found | O(h) |
| Search by ID | Walk down comparing keys | O(h) |
| Delete | Leaf: remove; one child: replace by the child; two children: copy the inorder successor, then delete it | O(h) |
| Search by Title | Titles are not the BST key, so scan all books | O(n) |
| Sort by Title | `std::sort` on a vector of the books | O(n log n) |

### Tree traversals
* **Inorder (L, Root, R)** - visits books in ascending Book ID order (a sorted report).
* **Preorder (Root, L, R)** - useful to copy the tree structure.
* **Postorder (L, R, Root)** - useful to delete the tree safely.

### Categorization
A `map<string, vector<Book>>` groups books under their department (CSE, AI, ECE, ...), giving department-wise organization.

## 4. Code

Language: C++ (compile with `g++ -std=c++17 main.cpp -o main`)

```cpp
#include <iostream>
#include <vector>
#include <map>
#include <algorithm>
#include <iomanip>
using namespace std;

struct Book { int id; string title, dept; int copies; };

struct Node {
    Book b; Node *left, *right;
    Node(const Book& x) : b(x), left(nullptr), right(nullptr) {}
};

class LibraryBST {
    Node* root = nullptr;

    Node* insert(Node* n, const Book& b) {
        if (!n) return new Node(b);
        if (b.id < n->b.id) n->left = insert(n->left, b);
        else if (b.id > n->b.id) n->right = insert(n->right, b);
        else cout << "  [!] Book ID " << b.id << " already exists. Ignored.\n";
        return n;
    }
    Node* minNode(Node* n) { while (n->left) n = n->left; return n; }
    Node* remove(Node* n, int id, bool& ok) {
        if (!n) return nullptr;
        if (id < n->b.id) n->left = remove(n->left, id, ok);
        else if (id > n->b.id) n->right = remove(n->right, id, ok);
        else {
            ok = true;
            if (!n->left)  { Node* t = n->right; delete n; return t; }
            if (!n->right) { Node* t = n->left;  delete n; return t; }
            Node* s = minNode(n->right);          // inorder successor
            n->b = s->b;
            bool d = false;
            n->right = remove(n->right, s->b.id, d);
        }
        return n;
    }
    void inorder(Node* n, vector<Book>& o)   { if (!n) return; inorder(n->left, o); o.push_back(n->b); inorder(n->right, o); }
    void preorder(Node* n, vector<Book>& o)  { if (!n) return; o.push_back(n->b); preorder(n->left, o); preorder(n->right, o); }
    void postorder(Node* n, vector<Book>& o) { if (!n) return; postorder(n->left, o); postorder(n->right, o); o.push_back(n->b); }
public:
    void add(const Book& b) { root = insert(root, b); }
    bool removeBook(int id) { bool ok = false; root = remove(root, id, ok); return ok; }
    Node* searchById(int id) {
        Node* c = root;
        while (c) {
            if (id == c->b.id) return c;
            c = (id < c->b.id) ? c->left : c->right;
        }
        return nullptr;
    }
    vector<Book> traverse(char type) {
        vector<Book> o;
        if (type == 'I') inorder(root, o);
        else if (type == 'P') preorder(root, o);
        else postorder(root, o);
        return o;
    }
};

void printBooks(const string& title, const vector<Book>& v) {
    cout << "\n--- " << title << " ---\n";
    cout << left << setw(6) << "ID" << setw(32) << "Title" << setw(12) << "Dept" << "Copies\n";
    for (auto& b : v)
        cout << left << setw(6) << b.id << setw(32) << b.title << setw(12) << b.dept << b.copies << "\n";
}

int main() {
    LibraryBST lib;
    lib.add({105, "Data Structures in C++", "CSE", 4});
    lib.add({102, "Operating Systems", "CSE", 0});
    lib.add({110, "Digital Electronics", "ECE", 3});
    lib.add({101, "Artificial Intelligence", "AI", 5});
    lib.add({104, "Machine Learning", "AI", 2});
    lib.add({108, "Signals and Systems", "ECE", 0});
    lib.add({112, "Engineering Mathematics", "MATH", 6});
    lib.add({105, "Duplicate Entry Test", "CSE", 1});

    printBooks("All books (Inorder = sorted by Book ID)", lib.traverse('I'));
    printBooks("Preorder traversal", lib.traverse('P'));
    printBooks("Postorder traversal", lib.traverse('T'));

    cout << "\n=== Search by Book ID (BST search) ===\n";
    for (int id : {104, 999}) {
        Node* r = lib.searchById(id);
        if (r) cout << "Found ID " << id << ": " << r->b.title << " [" << r->b.dept << "]\n";
        else   cout << "Book ID " << id << " not found.\n";
    }

    cout << "\n=== Search by Title (linear scan of inorder list) ===\n";
    string key = "Machine Learning";
    bool found = false;
    for (auto& b : lib.traverse('I'))
        if (b.title == key) { cout << "Found \"" << key << "\" with ID " << b.id << "\n"; found = true; }
    if (!found) cout << "Title not found.\n";

    cout << "\n=== Delete book 102 and 110 ===\n";
    cout << "Delete 102: " << (lib.removeBook(102) ? "done" : "not found") << "\n";
    cout << "Delete 110: " << (lib.removeBook(110) ? "done" : "not found") << "\n";
    cout << "Delete 777: " << (lib.removeBook(777) ? "done" : "not found") << "\n";

    vector<Book> all = lib.traverse('I');
    sort(all.begin(), all.end(), [](const Book& a, const Book& b) { return a.title < b.title; });
    printBooks("Books sorted by Title", all);

    vector<Book> avail;
    for (auto& b : all) if (b.copies > 0) avail.push_back(b);
    printBooks("Report: available books (copies > 0)", avail);

    cout << "\n=== Department-wise organisation ===\n";
    map<string, vector<Book>> byDept;
    for (auto& b : lib.traverse('I')) byDept[b.dept].push_back(b);
    for (auto& d : byDept) {
        cout << d.first << " (" << d.second.size() << " books): ";
        for (size_t i = 0; i < d.second.size(); i++)
            cout << d.second[i].title << (i + 1 < d.second.size() ? ", " : "\n");
    }
    return 0;
}
```

## 5. Output

```text
  [!] Book ID 105 already exists. Ignored.

--- All books (Inorder = sorted by Book ID) ---
ID    Title                           Dept        Copies
101   Artificial Intelligence         AI          5
102   Operating Systems               CSE         0
104   Machine Learning                AI          2
105   Data Structures in C++          CSE         4
108   Signals and Systems             ECE         0
110   Digital Electronics             ECE         3
112   Engineering Mathematics         MATH        6

--- Preorder traversal ---
ID    Title                           Dept        Copies
105   Data Structures in C++          CSE         4
102   Operating Systems               CSE         0
101   Artificial Intelligence         AI          5
104   Machine Learning                AI          2
110   Digital Electronics             ECE         3
108   Signals and Systems             ECE         0
112   Engineering Mathematics         MATH        6

--- Postorder traversal ---
ID    Title                           Dept        Copies
101   Artificial Intelligence         AI          5
104   Machine Learning                AI          2
102   Operating Systems               CSE         0
108   Signals and Systems             ECE         0
112   Engineering Mathematics         MATH        6
110   Digital Electronics             ECE         3
105   Data Structures in C++          CSE         4

=== Search by Book ID (BST search) ===
Found ID 104: Machine Learning [AI]
Book ID 999 not found.

=== Search by Title (linear scan of inorder list) ===
Found "Machine Learning" with ID 104

=== Delete book 102 and 110 ===
Delete 102: done
Delete 110: done
Delete 777: not found

--- Books sorted by Title ---
ID    Title                           Dept        Copies
101   Artificial Intelligence         AI          5
105   Data Structures in C++          CSE         4
112   Engineering Mathematics         MATH        6
104   Machine Learning                AI          2
108   Signals and Systems             ECE         0

--- Report: available books (copies > 0) ---
ID    Title                           Dept        Copies
101   Artificial Intelligence         AI          5
105   Data Structures in C++          CSE         4
112   Engineering Mathematics         MATH        6
104   Machine Learning                AI          2

=== Department-wise organisation ===
AI (2 books): Artificial Intelligence, Machine Learning
CSE (1 books): Data Structures in C++
ECE (1 books): Signals and Systems
MATH (1 books): Engineering Mathematics
```
