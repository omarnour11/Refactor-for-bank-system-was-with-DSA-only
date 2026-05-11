# 🏦 Bank Management System — C++

A console-based banking client management system built in C++, developed as part of the [Abu Hadhoud Programming Courses](https://programmingadvices.com/) training track.

The project is organized into **3 progressive versions**, each building on the previous one to add more features and complexity.

---

## 📁 Project Structure

```
bank-management-system/
│
├── v1-core/                  # Core client management
│   ├── main.cpp
│   ├── data/
│   │   └── Clients.txt
│   └── README.md
│
├── v2-deposit-withdraw/      # + Balance operations
│   ├── main.cpp
│   ├── data/
│   │   └── Clients.txt
│   └── README.md
│
├── v3-user-management/       # + Login & permissions
│   ├── main.cpp
│   ├── data/
│   │   ├── Clients.txt
│   │   └── Users.txt
│   └── README.md
│
└── .gitignore
```

---

## 🚀 Versions

| Version | Folder | Highlights |
|---------|--------|------------|
| **v1 – Core** | `v1-core/` | Add, delete, update, find clients; file persistence |
| **v2 – Deposit & Withdraw** | `v2-deposit-withdraw/` | Deposit, withdraw, total balance view |
| **v3 – User Management** | `v3-user-management/` | Login screen, role-based permissions, user CRUD |

---

## 🛠️ How to Build

Each version is a single self-contained `.cpp` file. Compile with any C++11-compatible compiler:

```bash
cd v3-user-management
g++ main.cpp -o bank
./bank
```

> Requires: `g++` with C++11 or later (`-std=c++11` flag may be needed on older setups)

---

## 💡 Concepts Practiced

- Structs and enums
- File I/O (`fstream`) for persistent data storage
- Modular design with single-responsibility functions
- Input validation and error handling
- Role-based access control logic
- Console UI formatting with `<iomanip>`

---

## 📚 Course

Developed as part of **Problem Solving for Beginners** by Dr. Mohamed Abu Hadhoud  
🔗 [programmingadvices.com](https://programmingadvices.com/)
