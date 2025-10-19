# LinkedList Project

This project implements a basic **Linked List** data structure using **ES6 Modules** in Node.js (v22+).

## 📦 Files
- `Node.js`: Defines the Node class with `value` and `nextNode`.
- `LinkedList.js`: Implements the LinkedList class with various methods.
- `main.js`: Demonstrates usage of the LinkedList class.

## 🚀 How to Run
1. Make sure you have Node.js v22 or later installed.
2. Initialize the project:
   ```bash
   npm init -y
   ```
3. Place all `.js` files in the same folder.
4. Run the project:
   ```bash
   node main.js
   ```

## ✅ Supported Methods
- `append(value)` – Add node to end
- `prepend(value)` – Add node to start
- `size()` – Get total nodes
- `head()` – Get first node
- `tail()` – Get last node
- `at(index)` – Get node at index
- `pop()` – Remove last node
- `contains(value)` – Check if value exists
- `find(value)` – Get index of value
- `toString()` – Print list as string
- `insertAt(value, index)` – Insert node at index
- `removeAt(index)` – Remove node at index

## 📌 Example Output
```
( dog ) -> ( cat ) -> ( parrot ) -> ( hamster ) -> ( snake ) -> ( turtle ) -> null
```

## 🧑‍💻 Author
Abdullah



Example Linked List:

( dog ) -> ( cat ) -> ( parrot ) -> ( hamster ) -> ( snake ) -> ( turtle ) -> null

Each node contains:
- value: the data stored in the node
- nextNode: reference to the next node in the list

Operations supported:
- append(value): add to end
- prepend(value): add to start
- size(): count nodes
- head(): get first node
- tail(): get last node
- at(index): get node at index
- pop(): remove last node
- contains(value): check existence
- find(value): get index of value
- toString(): print list
- insertAt(value, index): insert at index
- removeAt(index): remove at index
