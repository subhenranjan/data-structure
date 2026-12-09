# Assignment 8: E-Commerce Product Catalog & Inventory System

## 1. Name

**Name:** YOUR NAME HERE
**Assignment No.:** 8
**Title:** E-Commerce Product Catalog & Inventory System

## 2. Problem Statement

An online shopping platform requires a system to efficiently manage its product catalog and inventory. The system should allow administrators to add new products, update product details, remove discontinued products, and display all available products. Since the product catalog changes frequently, the system should use Linked Lists to support dynamic insertion and deletion of product records. Each product should be identified by a unique Product ID, enabling fast retrieval using a Hash Table. When multiple Product IDs generate the same hash value, the system should implement suitable collision resolution techniques such as Chaining or Open Addressing to ensure efficient product lookup.

## 3. Theory

### Linked list catalog
Products are stored in a singly linked list. New products are inserted at the head in O(1); removal and traversal are O(n). The list can grow without any fixed size limit.

### Hash table with Open Addressing
All entries live **inside the table array itself** (no extra lists). The hash function is `ProductID % 11`. When the home slot is taken (a collision) the table probes the next slots.

**Linear probing:** try slot h, h+1, h+2, ... (mod size) until an empty slot is found.

Each slot has a state: `EMPTY`, `OCCUPIED` or `DELETED`.
* **Search** continues past `DELETED` slots and stops at the first `EMPTY` slot.
* **Delete** cannot simply empty the slot - that would break the probe sequence of later keys - so it leaves a **tombstone** (`DELETED`).

| Technique | Pros | Cons |
|---|---|---|
| Chaining | Never full, simple deletion | Extra memory for pointers |
| Open addressing | Cache friendly, no pointers | Clustering, needs tombstones, table can fill up |

Average lookup is O(1) while the load factor stays low.

## 4. Code

Language: C++ (compile with `g++ -std=c++17 main.cpp -o main`)

```cpp
#include <iostream>
#include <iomanip>
using namespace std;

struct Product { int id; string name; double price; int stock; Product* next; };

// ---------- Linked list catalog ----------
class Catalog {
    Product* head = nullptr; int count = 0;
public:
    Product* add(int id, string name, double price, int stock) {
        Product* p = new Product{id, name, price, stock, head};   // insert at head: O(1)
        head = p; count++; return p;
    }
    bool remove(int id) {
        Product *c = head, *prev = nullptr;
        while (c && c->id != id) { prev = c; c = c->next; }
        if (!c) return false;
        if (prev) prev->next = c->next; else head = c->next;
        delete c; count--; return true;
    }
    void display() const {
        cout << left << setw(8) << "ID" << setw(16) << "Product" << setw(10) << "Price" << "Stock\n";
        for (Product* p = head; p; p = p->next)
            cout << left << setw(8) << p->id << setw(16) << p->name << setw(10) << fixed << setprecision(2) << p->price << p->stock << "\n";
        cout << "Total products: " << count << "\n";
    }
};

// ---------- Hash table with open addressing (linear probing) ----------
class HashTable {
    enum State { EMPTY, OCCUPIED, DELETED };
    static const int SIZE = 11;
    Product* slot[SIZE] = {nullptr};
    State st[SIZE] = {EMPTY};
    int hash(int id) const { return id % SIZE; }
public:
    bool insert(Product* p) {
        int h = hash(p->id);
        for (int i = 0; i < SIZE; i++) {
            int idx = (h + i) % SIZE;
            if (st[idx] != OCCUPIED) {
                if (i) cout << "  [collision] ID " << p->id << " home slot " << h << " taken -> placed in slot " << idx << " after " << i << " probe(s)\n";
                slot[idx] = p; st[idx] = OCCUPIED; return true;
            }
        }
        return false;   // table full
    }
    Product* find(int id, int& probes) const {
        int h = hash(id); probes = 0;
        for (int i = 0; i < SIZE; i++) {
            int idx = (h + i) % SIZE; probes++;
            if (st[idx] == EMPTY) return nullptr;
            if (st[idx] == OCCUPIED && slot[idx]->id == id) return slot[idx];
        }
        return nullptr;
    }
    bool remove(int id) {
        int h = hash(id);
        for (int i = 0; i < SIZE; i++) {
            int idx = (h + i) % SIZE;
            if (st[idx] == EMPTY) return false;
            if (st[idx] == OCCUPIED && slot[idx]->id == id) { st[idx] = DELETED; slot[idx] = nullptr; return true; }  // tombstone
        }
        return false;
    }
    void show() const {
        for (int i = 0; i < SIZE; i++) {
            cout << "  slot " << setw(2) << i << ": ";
            if (st[i] == OCCUPIED) cout << slot[i]->id << " (" << slot[i]->name << ")";
            else if (st[i] == DELETED) cout << "<deleted>";
            else cout << "-";
            cout << "\n";
        }
    }
};

Catalog catalog; HashTable idx;

void addProduct(int id, string name, double price, int stock) {
    int pr; if (idx.find(id, pr)) { cout << "Product " << id << " already exists.\n"; return; }
    idx.insert(catalog.add(id, name, price, stock));
    cout << "Added product " << id << " (" << name << ")\n";
}
void updateProduct(int id, double price, int stock) {
    int pr; Product* p = idx.find(id, pr);
    if (!p) { cout << "Update failed: product " << id << " not found.\n"; return; }
    p->price = price; p->stock = stock;
    cout << "Updated product " << id << " -> Rs." << price << ", stock " << stock << "\n";
}
void removeProduct(int id) {
    if (idx.remove(id) && catalog.remove(id)) cout << "Removed discontinued product " << id << "\n";
    else cout << "Remove failed: product " << id << " not found.\n";
}
void lookup(int id) {
    int pr; Product* p = idx.find(id, pr);
    if (p) cout << "Found " << id << ": " << p->name << " Rs." << p->price << " stock " << p->stock << " (" << pr << " probe(s))\n";
    else cout << "Product " << id << " not found (" << pr << " probe(s))\n";
}

int main() {
    cout << "=== Adding products (table size 11, hash = ID % 11) ===\n";
    addProduct(1001, "Laptop",      55000, 12);   // 1001 % 11 = 0
    addProduct(1012, "Headphones",   2499, 80);   // 1012 % 11 = 0 -> collision
    addProduct(1023, "Smartwatch",   7999, 35);   // 1023 % 11 = 0 -> collision
    addProduct(1005, "Keyboard",     1299, 60);
    addProduct(1050, "Mouse",         699, 150);
    addProduct(1001, "Duplicate",       1, 1);

    cout << "\n=== Full catalog (linked list) ===\n";
    catalog.display();
    cout << "\n=== Hash table (open addressing, linear probing) ===\n";
    idx.show();

    cout << "\n=== Fast product lookup ===\n";
    lookup(1023); lookup(1005); lookup(9999);

    cout << "\n=== Update product details ===\n";
    updateProduct(1012, 2199, 95);
    updateProduct(4040, 1, 1);

    cout << "\n=== Remove discontinued product 1012 (uses tombstone) ===\n";
    removeProduct(1012);
    lookup(1023);      // still reachable because of the tombstone
    removeProduct(8888);

    cout << "\n=== Catalog and hash table after removal ===\n";
    catalog.display();
    idx.show();
    return 0;
}
```

## 5. Output

```text
=== Adding products (table size 11, hash = ID % 11) ===
Added product 1001 (Laptop)
  [collision] ID 1012 home slot 0 taken -> placed in slot 1 after 1 probe(s)
Added product 1012 (Headphones)
  [collision] ID 1023 home slot 0 taken -> placed in slot 2 after 2 probe(s)
Added product 1023 (Smartwatch)
Added product 1005 (Keyboard)
Added product 1050 (Mouse)
Product 1001 already exists.

=== Full catalog (linked list) ===
ID      Product         Price     Stock
1050    Mouse           699.00    150
1005    Keyboard        1299.00   60
1023    Smartwatch      7999.00   35
1012    Headphones      2499.00   80
1001    Laptop          55000.00  12
Total products: 5

=== Hash table (open addressing, linear probing) ===
  slot 0 : 1001 (Laptop)
  slot 1 : 1012 (Headphones)
  slot 2 : 1023 (Smartwatch)
  slot 3 : -
  slot 4 : 1005 (Keyboard)
  slot 5 : 1050 (Mouse)
  slot 6 : -
  slot 7 : -
  slot 8 : -
  slot 9 : -
  slot 10: -

=== Fast product lookup ===
Found 1023: Smartwatch Rs.7999.00 stock 35 (3 probe(s))
Found 1005: Keyboard Rs.1299.00 stock 60 (1 probe(s))
Product 9999 not found (4 probe(s))

=== Update product details ===
Updated product 1012 -> Rs.2199.00, stock 95
Update failed: product 4040 not found.

=== Remove discontinued product 1012 (uses tombstone) ===
Removed discontinued product 1012
Found 1023: Smartwatch Rs.7999.00 stock 35 (3 probe(s))
Remove failed: product 8888 not found.

=== Catalog and hash table after removal ===
ID      Product         Price     Stock
1050    Mouse           699.00    150
1005    Keyboard        1299.00   60
1023    Smartwatch      7999.00   35
1001    Laptop          55000.00  12
Total products: 4
  slot 0 : 1001 (Laptop)
  slot 1 : <deleted>
  slot 2 : 1023 (Smartwatch)
  slot 3 : -
  slot 4 : 1005 (Keyboard)
  slot 5 : 1050 (Mouse)
  slot 6 : -
  slot 7 : -
  slot 8 : -
  slot 9 : -
  slot 10: -
```
