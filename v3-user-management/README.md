# v3 – User Management & Permissions

The most complete version. Adds a full login system with role-based permissions on top of all previous features.

## New Features

- Login screen with username and password
- Role-based access control (admin vs restricted user)
- User management menu (add, delete, update, list users)
- Each permission can be toggled per user

## How to Compile & Run

```bash
g++ main.cpp -o bank
./bank
```

## Data Files

| File | Description |
|------|-------------|
| `data/Clients.txt` | Client records |
| `data/Users.txt`   | System user accounts with permission flags |

**Default admin credentials:**  
Username: `Admin` | Password: `1234`
