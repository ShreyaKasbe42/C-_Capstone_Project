# Inventory Manager

A console-based inventory system with a **C data layer** (binary file I/O via
`fread`/`fwrite`/`fseek`) and a **C++ UI layer** (class, `std::vector`, `std::sort`).
Data persists across restarts in `inventory.dat`.

---

## File Structure

```
inventory_project/
├── include/
│   ├── inventory.h          # C struct + extern "C" API
│   └── InventoryManager.hpp # C++ class header
├── src/
│   ├── inventory.c          # C backend (file I/O)
│   ├── InventoryManager.cpp # C++ wrapper + STL sort
│   └── main.cpp             # Menu loop + input validation
├── Makefile
├── CMakeLists.txt
└── README.md
```

---

## Build & Run

### Using Make (recommended)

```bash
# Build
make

# Run
./inventory

# Build and run in one step
make run

# Clean build artifacts + inventory.dat
make clean
```

### Using CMake

```bash
mkdir build && cd build
cmake ..
cmake --build .
./inventory
```

Requires GCC/G++ ≥ 7 (or Clang equivalent) with C99 and C++17 support.

---

## Features

| Option | Action |
|--------|--------|
| 1 | Add item (unique ID required) |
| 2 | View item by ID |
| 3 | Update name / quantity / price in place |
| 4 | Soft-delete (sets `is_deleted = 1`) |
| 5 | List all active items (sort by ID or Name) |
| 6 | Exit |

### Input Validation
- ID must be a **positive integer**
- Quantity must be **≥ 0**
- Price must be **≥ 0.00**
- Name must be **non-empty**
- Invalid input prompts a retry — no crash

---

## Test Cases

- **Persistence** — Added items 1 ("Pen", qty 50, ₹5.00), 2 ("Notebook", qty 20,
  ₹45.00), 3 ("Stapler", qty 10, ₹120.00); exited; restarted; List All showed all
  three items correctly.

- **Update persists** — Updated item 2 quantity from 20 → 35; exited; restarted;
  View item 2 showed quantity 35.

- **Soft delete** — Deleted item 3; List All showed only items 1 and 2; View item 3
  returned "not found".

- **Duplicate ID rejected** — Tried to add another item with ID 1; program printed
  "Failed – ID may already exist" and did not overwrite the original.

- **Invalid input recovery** — Entered `-5` for ID, `abc` for quantity, and empty
  string for name; each time the program displayed an error and re-prompted without
  crashing.

---

## Design Notes

* The C layer exposes a pure-C API guarded by `extern "C"` so it links cleanly into
  the C++ translation units.
* `fseek` positions the file pointer at `record_index × sizeof(Item)` for O(n)
  in-place updates and deletes — no full rewrite needed.
* `std::vector<Item>` holds the result of `list_items` and `std::sort` re-orders it
  before display, satisfying the STL requirement.
* Soft delete (`is_deleted = 1`) keeps the file compact while hiding stale records
  from all read operations.
