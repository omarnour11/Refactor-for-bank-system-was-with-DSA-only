# v1 – Core Banking System

The first version of the Bank Management System. Implements the foundational client management features using a struct-based approach and file persistence.

## Features

- Add new clients
- Delete clients
- Update client information
- Find/search a client by account number
- Display all clients in a formatted table

## How to Compile & Run

```bash
g++ main.cpp -o bank
./bank
```

## Data File

Client records are stored in `data/Clients.txt` using a `#//#` delimiter between fields.

**Format:** `AccountNumber#//#PinCode#//#Name#//#Phone#//#Balance`
