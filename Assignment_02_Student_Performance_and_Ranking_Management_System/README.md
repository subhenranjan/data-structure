# Assignment 2: Student Performance & Ranking Management System

## 1. Name

**Name:** YOUR NAME HERE
**Assignment No.:** 2
**Title:** Student Performance & Ranking Management System

## 2. Problem Statement

A college wants to maintain student academic records in a digital system. The system should allow users to add, update, delete, and display student records containing details such as Roll Number, Name, Program, and Marks. Faculty members should be able to search for a student using Roll Number and arrange student records based on Roll Number, Name, or Total Marks to generate merit lists. The system should use arrays to store student records and implement appropriate searching and sorting algorithms to efficiently manage and analyze student performance.

## 3. Theory

### Arrays
An array stores elements in contiguous memory, so any element is reachable in O(1) by index. Insertion at the end is O(1); deletion needs shifting of the following elements, which is O(n).

### Searching
* **Linear search** - check every element one by one. O(n); works on unsorted data.
* **Binary search** - repeatedly halve the search range of a **sorted** array. O(log n).

### Sorting algorithms used
| Algorithm | Sorted by | Best | Worst | Stable |
|---|---|---|---|---|
| Bubble sort | Roll Number | O(n) | O(n^2) | Yes |
| Selection sort | Name | O(n^2) | O(n^2) | No |
| Insertion sort | Marks (descending) | O(n) | O(n^2) | Yes |

A **merit list** is simply the student array sorted by marks in descending order, with ranks 1, 2, 3, ... assigned in that order.

## 4. Code

Language: C++ (compile with `g++ -std=c++17 main.cpp -o main`)

```cpp
#include <iostream>
#include <iomanip>
using namespace std;

const int MAX = 50;
struct Student { int roll; string name, program; float marks; };
Student s[MAX];
int n = 0;

int linearSearch(int roll) {
    for (int i = 0; i < n; i++) if (s[i].roll == roll) return i;
    return -1;
}
bool addStudent(int roll, string name, string prog, float marks) {
    if (n == MAX || linearSearch(roll) != -1) return false;
    s[n++] = {roll, name, prog, marks};
    return true;
}
bool updateStudent(int roll, string name, string prog, float marks) {
    int i = linearSearch(roll);
    if (i == -1) return false;
    s[i].name = name; s[i].program = prog; s[i].marks = marks;
    return true;
}
bool deleteStudent(int roll) {
    int i = linearSearch(roll);
    if (i == -1) return false;
    for (int j = i; j < n - 1; j++) s[j] = s[j + 1];   // shift left
    n--;
    return true;
}
void display(const string& title) {
    cout << "\n--- " << title << " ---\n";
    cout << left << setw(6) << "Roll" << setw(14) << "Name" << setw(12) << "Program" << "Marks\n";
    for (int i = 0; i < n; i++)
        cout << left << setw(6) << s[i].roll << setw(14) << s[i].name << setw(12) << s[i].program << s[i].marks << "\n";
}
// Bubble sort by Roll Number (ascending)
void bubbleSortByRoll() {
    for (int i = 0; i < n - 1; i++)
        for (int j = 0; j < n - i - 1; j++)
            if (s[j].roll > s[j + 1].roll) swap(s[j], s[j + 1]);
}
// Selection sort by Name (ascending)
void selectionSortByName() {
    for (int i = 0; i < n - 1; i++) {
        int m = i;
        for (int j = i + 1; j < n; j++) if (s[j].name < s[m].name) m = j;
        swap(s[i], s[m]);
    }
}
// Insertion sort by Total Marks (descending)
void insertionSortByMarksDesc() {
    for (int i = 1; i < n; i++) {
        Student key = s[i];
        int j = i - 1;
        while (j >= 0 && s[j].marks < key.marks) { s[j + 1] = s[j]; j--; }
        s[j + 1] = key;
    }
}
// Binary search (array must be sorted by roll)
int binarySearch(int roll) {
    int lo = 0, hi = n - 1;
    while (lo <= hi) {
        int mid = (lo + hi) / 2;
        if (s[mid].roll == roll) return mid;
        if (s[mid].roll < roll) lo = mid + 1; else hi = mid - 1;
    }
    return -1;
}
void meritList() {
    insertionSortByMarksDesc();
    cout << "\n--- MERIT LIST ---\n";
    cout << left << setw(6) << "Rank" << setw(6) << "Roll" << setw(14) << "Name" << "Marks\n";
    for (int i = 0; i < n; i++)
        cout << left << setw(6) << i + 1 << setw(6) << s[i].roll << setw(14) << s[i].name << s[i].marks << "\n";
}

int main() {
    addStudent(31, "Rohan", "B.Tech AI", 78.5);
    addStudent(12, "Anjali", "B.Tech AI", 91.0);
    addStudent(45, "Kunal", "B.Tech CSE", 66.0);
    addStudent(7,  "Sneha", "B.Tech AI", 85.25);
    addStudent(23, "Bhavesh", "B.Tech CSE", 72.0);
    cout << "Duplicate roll 12 added? " << (addStudent(12, "X", "Y", 1) ? "yes" : "no (rejected)") << "\n";
    display("Records after adding");

    cout << "\nUpdate roll 45 -> marks 74.5 : " << (updateStudent(45, "Kunal", "B.Tech CSE", 74.5) ? "done" : "not found") << "\n";
    cout << "Delete roll 23 : " << (deleteStudent(23) ? "done" : "not found") << "\n";
    display("Records after update and delete");

    cout << "\nLinear search roll 31 : ";
    int i = linearSearch(31);
    if (i != -1) cout << s[i].name << " (" << s[i].program << "), marks " << s[i].marks << "\n";

    bubbleSortByRoll();
    display("Sorted by Roll Number (Bubble Sort)");
    int b = binarySearch(45);
    cout << "Binary search roll 45 : " << (b != -1 ? s[b].name : string("not found")) << "\n";
    cout << "Binary search roll 99 : " << (binarySearch(99) != -1 ? "found" : "not found") << "\n";

    selectionSortByName();
    display("Sorted by Name (Selection Sort)");

    meritList();   // Insertion sort by marks descending
    return 0;
}
```

## 5. Output

```text
Duplicate roll 12 added? no (rejected)

--- Records after adding ---
Roll  Name          Program     Marks
31    Rohan         B.Tech AI   78.5
12    Anjali        B.Tech AI   91
45    Kunal         B.Tech CSE  66
7     Sneha         B.Tech AI   85.25
23    Bhavesh       B.Tech CSE  72

Update roll 45 -> marks 74.5 : done
Delete roll 23 : done

--- Records after update and delete ---
Roll  Name          Program     Marks
31    Rohan         B.Tech AI   78.5
12    Anjali        B.Tech AI   91
45    Kunal         B.Tech CSE  74.5
7     Sneha         B.Tech AI   85.25

Linear search roll 31 : Rohan (B.Tech AI), marks 78.5

--- Sorted by Roll Number (Bubble Sort) ---
Roll  Name          Program     Marks
7     Sneha         B.Tech AI   85.25
12    Anjali        B.Tech AI   91
31    Rohan         B.Tech AI   78.5
45    Kunal         B.Tech CSE  74.5
Binary search roll 45 : Kunal
Binary search roll 99 : not found

--- Sorted by Name (Selection Sort) ---
Roll  Name          Program     Marks
12    Anjali        B.Tech AI   91
45    Kunal         B.Tech CSE  74.5
31    Rohan         B.Tech AI   78.5
7     Sneha         B.Tech AI   85.25

--- MERIT LIST ---
Rank  Roll  Name          Marks
1     12    Anjali        91
2     7     Sneha         85.25
3     31    Rohan         78.5
4     45    Kunal         74.5
```
