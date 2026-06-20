# 📊 Master Spreadsheet

A feature-rich spreadsheet web application inspired by modern spreadsheet tools, built using **JavaScript, HTML, CSS, Data Structures, and DOM manipulation**.

The application supports **real-time cell updates, formula evaluation, dependency tracking, multiple sheets, and persistent storage**, delivering an interactive spreadsheet experience directly in the browser.

---

## 🚀 Features

### 📌 Spreadsheet Operations
- Create and manage multiple sheets
- Edit cell values dynamically
- Row and column navigation
- Cell formatting and styling
- Sheet switching and management

### 🔄 Two-Way Data Binding
- Synchronized updates between:
  - Spreadsheet UI
  - Internal data model
  - Browser storage

### 🧮 Formula Engine
- Formula parsing and evaluation
- Cell dependency management
- Automatic recalculation
- Support for references (`A1 + B2`)

### 🔁 Dependency Graph & Cycle Detection
- Detects circular dependencies
- Prevents invalid formula chains
- Uses graph-based traversal techniques

### 💾 Persistent Storage
- Data stored using LocalStorage
- Spreadsheet state restored after refresh

### ⚡ Optimized DOM Manipulation
- Efficient rendering strategy
- Responsive interactions

---

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| JavaScript | Application Logic |
| HTML | Structure |
| CSS | Styling |
| DOM Manipulation | Dynamic UI |
| Data Structures | Dependency Graph |
| LocalStorage | Persistence |

---

## 🏗️ System Architecture

```text
User Input
    ↓
Spreadsheet UI
    ↓
Two-Way Binding Layer
    ↓
Cell Database
    ↓
Formula Engine
    ↓
Dependency Graph
    ↓
Local Storage
```

---

## 🧠 Core Concepts Implemented

- Graph Data Structure
- DFS Traversal
- Dependency Resolution
- Formula Parsing
- Event Handling
- State Management
- DOM Optimization

---

## 📷 Screenshots

### Spreadsheet Interface
(Add Screenshot Here)

### Formula Evaluation
(Add Screenshot Here)

### Multiple Sheet Support
(Add Screenshot Here)

---

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/your-username/master-spreadsheet.git
```

Move into project:

```bash
cd master-spreadsheet
```

Run locally:

```bash
Open index.html
```

---

## 🎯 Example Usage

```text
A1 = 10
B1 = 20
C1 = A1 + B1

Output:
30
```

If:

```text
A1 = C1 + 10
```

Cycle detection prevents execution.

---

## 📚 Learnings

This project strengthened understanding of:

- Data Structures in frontend systems
- Spreadsheet architecture
- State synchronization
- Complex DOM interactions
- Dependency management

---

## 🌟 Future Improvements

- Excel file import/export
- Charts and visualization
- Collaborative editing
- Keyboard shortcuts
- Backend sync
- Formula autocomplete

---

## 👩‍💻 Author

**Vanshika Agrawal**

If you found this project useful, consider giving it a ⭐
