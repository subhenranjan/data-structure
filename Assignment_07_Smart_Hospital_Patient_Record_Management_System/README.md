# Assignment 7: Smart Hospital Patient Record Management System

## 1. Name

**Name:** YOUR NAME HERE
**Assignment No.:** 7
**Title:** Smart Hospital Patient Record Management System

## 2. Problem Statement

A hospital requires a system to efficiently manage patient records. The system should allow hospital staff to register new patients, update patient information, discharge patients, and display all patient records. Since the number of patients changes frequently, the records should be maintained using a Linked List to support dynamic insertion and deletion. Each patient should be assigned a unique Patient ID, enabling quick retrieval of patient information using a Hash Table. If multiple Patient IDs map to the same hash location, the system should implement suitable collision resolution techniques such as Chaining or Open Addressing to ensure efficient data retrieval.

## 3. Theory

### Singly Linked List
A linked list is a chain of nodes; each node stores data and a pointer to the next node. It grows and shrinks dynamically - no shifting is needed. Insertion at the tail is O(1) (a tail pointer is kept); deletion needs the previous node, so it is O(n) to find it. It stores all patient records in admission order.

### Hash Table
A hash table maps a key to an array index using a **hash function**. Here `index = PatientID % 7`. Average search, insertion and deletion are **O(1)**.

### Collisions and chaining
A **collision** occurs when two different IDs give the same index (for example 101, 108 and 115 all map to bucket 3). With **separate chaining** every bucket holds a small linked list of all keys that hash there. A lookup computes the bucket and scans only that chain.

* Load factor = n / table size; a smaller load factor means shorter chains.
* Worst case (all keys in one bucket) is O(n).

The hash table stores *pointers* to the same patient nodes held in the linked list, so no data is duplicated. On discharge the record is removed from both structures.

## 4. Code

Language: C++ (compile with `g++ -std=c++17 main.cpp -o main`)

```cpp
#include <iostream>
#include <iomanip>
using namespace std;

struct Patient { int id; string name; int age; string disease; Patient* next; };

// ---------- Singly linked list of patients ----------
class PatientList {
    Patient *head = nullptr, *tail = nullptr;
    int count = 0;
public:
    Patient* append(int id, string name, int age, string disease) {
        Patient* p = new Patient{id, name, age, disease, nullptr};
        if (!head) head = tail = p; else { tail->next = p; tail = p; }
        count++;
        return p;
    }
    bool remove(int id) {
        Patient *cur = head, *prev = nullptr;
        while (cur && cur->id != id) { prev = cur; cur = cur->next; }
        if (!cur) return false;
        if (prev) prev->next = cur->next; else head = cur->next;
        if (cur == tail) tail = prev;
        delete cur; count--;
        return true;
    }
    void display() const {
        cout << left << setw(8) << "ID" << setw(12) << "Name" << setw(6) << "Age" << "Disease\n";
        for (Patient* p = head; p; p = p->next)
            cout << left << setw(8) << p->id << setw(12) << p->name << setw(6) << p->age << p->disease << "\n";
        cout << "Total patients admitted: " << count << "\n";
    }
};

// ---------- Hash table with separate chaining ----------
struct ChainNode { Patient* p; ChainNode* next; };

class HashTable {
    static const int SIZE = 7;
    ChainNode* table[SIZE] = {nullptr};
    int hash(int id) const { return id % SIZE; }
public:
    void insert(Patient* p) {
        int h = hash(p->id);
        if (table[h]) cout << "  [collision] ID " << p->id << " hashes to bucket " << h << " (already occupied) -> chained\n";
        table[h] = new ChainNode{p, table[h]};           // insert at head of chain
    }
    Patient* find(int id, int& steps) const {
        steps = 0;
        for (ChainNode* c = table[hash(id)]; c; c = c->next) { steps++; if (c->p->id == id) return c->p; }
        return nullptr;
    }
    bool remove(int id) {
        int h = hash(id);
        ChainNode *c = table[h], *prev = nullptr;
        while (c && c->p->id != id) { prev = c; c = c->next; }
        if (!c) return false;
        if (prev) prev->next = c->next; else table[h] = c->next;
        delete c; return true;
    }
    void show() const {
        for (int i = 0; i < SIZE; i++) {
            cout << "  bucket " << i << ": ";
            if (!table[i]) cout << "empty";
            for (ChainNode* c = table[i]; c; c = c->next) cout << "[" << c->p->id << "]" << (c->next ? " -> " : "");
            cout << "\n";
        }
    }
};

PatientList records; HashTable index;

void registerPatient(int id, string name, int age, string disease) {
    int s; 
    if (index.find(id, s)) { cout << "Patient ID " << id << " already registered.\n"; return; }
    Patient* p = records.append(id, name, age, disease);
    index.insert(p);
    cout << "Registered patient " << id << " (" << name << ")\n";
}
void updatePatient(int id, int age, string disease) {
    int s; Patient* p = index.find(id, s);
    if (!p) { cout << "Update failed: patient " << id << " not found.\n"; return; }
    p->age = age; p->disease = disease;
    cout << "Updated patient " << id << " -> age " << age << ", " << disease << "\n";
}
void dischargePatient(int id) {
    if (index.remove(id) && records.remove(id)) cout << "Discharged patient " << id << "\n";
    else cout << "Discharge failed: patient " << id << " not found.\n";
}
void search(int id) {
    int s; Patient* p = index.find(id, s);
    if (p) cout << "Found " << id << ": " << p->name << ", " << p->age << " yrs, " << p->disease << "  (" << s << " step(s) in chain)\n";
    else cout << "Patient " << id << " not found (" << s << " step(s))\n";
}

int main() {
    cout << "=== Registering patients (table size = 7, hash = ID % 7) ===\n";
    registerPatient(101, "Ravi Kumar", 45, "Diabetes");
    registerPatient(108, "Sita Devi", 60, "Hypertension");   // 101 and 108 collide (both bucket 3)
    registerPatient(115, "Arjun Rao", 33, "Fracture");        // also bucket 3
    registerPatient(102, "Fatima Khan", 28, "Fever");
    registerPatient(110, "John Mathew", 52, "Asthma");
    registerPatient(101, "Duplicate", 1, "None");

    cout << "\n=== All patient records (linked list traversal) ===\n";
    records.display();
    cout << "\n=== Hash table structure ===\n";
    index.show();

    cout << "\n=== Quick retrieval using hash table ===\n";
    search(115); search(102); search(999);

    cout << "\n=== Update ===\n";
    updatePatient(108, 61, "Hypertension + Diabetes");
    updatePatient(555, 20, "Cold");

    cout << "\n=== Discharge patients 108 and 777 ===\n";
    dischargePatient(108);
    dischargePatient(777);

    cout << "\n=== Records after discharge ===\n";
    records.display();
    index.show();
    return 0;
}
```

## 5. Output

```text
=== Registering patients (table size = 7, hash = ID % 7) ===
Registered patient 101 (Ravi Kumar)
  [collision] ID 108 hashes to bucket 3 (already occupied) -> chained
Registered patient 108 (Sita Devi)
  [collision] ID 115 hashes to bucket 3 (already occupied) -> chained
Registered patient 115 (Arjun Rao)
Registered patient 102 (Fatima Khan)
Registered patient 110 (John Mathew)
Patient ID 101 already registered.

=== All patient records (linked list traversal) ===
ID      Name        Age   Disease
101     Ravi Kumar  45    Diabetes
108     Sita Devi   60    Hypertension
115     Arjun Rao   33    Fracture
102     Fatima Khan 28    Fever
110     John Mathew 52    Asthma
Total patients admitted: 5

=== Hash table structure ===
  bucket 0: empty
  bucket 1: empty
  bucket 2: empty
  bucket 3: [115] -> [108] -> [101]
  bucket 4: [102]
  bucket 5: [110]
  bucket 6: empty

=== Quick retrieval using hash table ===
Found 115: Arjun Rao, 33 yrs, Fracture  (1 step(s) in chain)
Found 102: Fatima Khan, 28 yrs, Fever  (1 step(s) in chain)
Patient 999 not found (1 step(s))

=== Update ===
Updated patient 108 -> age 61, Hypertension + Diabetes
Update failed: patient 555 not found.

=== Discharge patients 108 and 777 ===
Discharged patient 108
Discharge failed: patient 777 not found.

=== Records after discharge ===
ID      Name        Age   Disease
101     Ravi Kumar  45    Diabetes
115     Arjun Rao   33    Fracture
102     Fatima Khan 28    Fever
110     John Mathew 52    Asthma
Total patients admitted: 4
  bucket 0: empty
  bucket 1: empty
  bucket 2: empty
  bucket 3: [115] -> [101]
  bucket 4: [102]
  bucket 5: [110]
  bucket 6: empty
```
