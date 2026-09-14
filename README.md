# CS50 Main Repository (Consolidated Archive)

[![Language: C](https://img.shields.io/badge/Language-C11-00599C.svg?logo=c)](https://en.wikipedia.org/wiki/C11_(C_language_standard))
[![Language: Python](https://img.shields.io/badge/Language-Python_3.10-yellow.svg?logo=python)](https://www.python.org/)
[![Database: SQL](https://img.shields.io/badge/Database-SQL-lightgrey.svg)](https://en.wikipedia.org/wiki/SQL)
[![Course: Harvard CS50](https://img.shields.io/badge/Course-CS50-red.svg)](https://cs50.harvard.edu/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

An archival repository preserving key problem sets and advanced milestone implementations from the Harvard CS50 curriculum.

## Description
This repository consolidates intermediate and advanced assignments from Harvard CS50, with a focus on data structures in C and relational database operations in SQL and Python.

### Core Modules
* **Week 5: Data Structures**: Memory management, pointer indirection, and efficient data structure design. Implements singly linked lists, hash tables with chaining, and tries to solve the classic Speller challenge. Focuses on memory safety, avoiding segmentation faults, and achieving zero memory leaks under Valgrind.
* **Week 7: SQL and Relational Data**: Designing third-normal-form relational database schemas, writing optimized SQL queries, and utilizing relational databases in Python backends via SQLite3.

## Directory Structure
```text
CS50-main/
├── Week 5/         # Data Structures in C (Speller, Hash Tables, Linked Lists)
├── Week 7/         # SQL Databases (Fiftyville investigation, relational queries)
└── README.md       # Consolidated archive documentation
```

## Requirements
* C Compiler: `clang` or `gcc` supporting C11
* Memory Profiler: `valgrind`
* Python: version 3.10+
* SQLite: version 3.35+

## Installation & Compilation
Clone the repository:
```bash
git clone https://github.com/ADM1SH/cs50-main-archive.git
cd cs50-main-archive
```

Compile Week 5 Speller implementation:
```bash
cd "Week 5"
clang -O3 -Wall -Wextra -Werror -pedantic -o speller speller.c dictionary.c
```

## Usage
Run Speller against a target text corpus using the large dictionary:
```bash
./speller dictionaries/large texts/holmes.txt
```

Verify zero memory leaks:
```bash
valgrind --leak-check=full --show-leak-kinds=all ./speller dictionaries/small texts/cat.txt
```

## Support
Open an issue on GitHub for questions:
https://github.com/ADM1SH/cs50-main-archive/issues

## Roadmap
* [x] Complete Week 5 Speller hash table implementation with zero memory leaks.
* [x] Solve Week 7 Fiftyville mystery query challenge.
* [ ] Benchmark alternative trie vs hash table memory footprint on 64-bit systems.

## Contributing
1. Fork the repo.
2. Create a branch: `git checkout -b perf/speller-hash-func`.
3. Run benchmarks before and after changes.
4. Submit a Pull Request with execution metrics.

## Authors and Acknowledgment
* **Adam Anwar** (ADM1SH) - Code implementation and profiling.
* **Harvard University CS50** - Course design and testing suites.

## License
MIT License. See `LICENSE` for details.

## Project Status
Archival reference repository. Completed and stabilized.
