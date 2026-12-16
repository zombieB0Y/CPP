# 42 C++ Modules (`cpp00` – `cpp09`)

Complete set of ten standalone C++98 modules progressing from basic class encapsulation and manual memory management to polymorphism, custom exceptions, type casts, templates, and STL container algorithms.

## Build Rules & Constraints

- **Standard:** C++98 (`c++ -Wall -Wextra -Werror -std=c++98`)
- **Design Conventions:** Orthodox Canonical Form (default constructor, copy constructor, copy assignment operator, destructor) from Module 02 onward; no `using namespace`; STL containers restricted until Module 08.

## Module Overview

| Module | Directory | Core Topics & Implemented Exercises |
| :--- | :--- | :--- |
| **00** | `cpp00/` | Namespaces, classes, streams, const-correctness (`ex00` Megaphone, `ex01` PhoneBook) |
| **01** | `cpp01/` | `new`/`delete`, references vs. pointers, file I/O, member function pointers (`ex00`–`ex05`) |
| **02** | `cpp02/` | Ad-hoc polymorphism, operator overloading, Orthodox Canonical Form, fixed-point numbers (`ex00`–`ex02`) |
| **03** | `cpp03/` | Class inheritance, protected access, constructor/destructor chaining (`ex00`–`ex02`: ClapTrap, ScavTrap, FragTrap) |
| **04** | `cpp04/` | Subtype polymorphism, virtual destructors, abstract classes, interfaces, deep copy (`ex00`–`ex03`) |
| **05** | `cpp05/` | Exception handling, nested `std::exception` classes, abstract forms, Intern factory (`ex00`–`ex03`) |
| **06** | `cpp06/` | C++ casts (`static_cast`, `reinterpret_cast`, `dynamic_cast`), runtime type identification (`ScalarConverter`, `Serializer`, `Base`/`A`/`B`/`C`) |
| **07** | `cpp07/` | Function and class templates (`whatever`, `iter`, bounds-checked `Array<T>`) |
| **08** | `cpp08/` | STL containers, iterators, algorithms (`easyfind`, `Span`, iterable `MutantStack`) |
| **09** | `cpp09/` | Applied STL containers and sorting (`BitcoinExchange` with `std::map`, `RPN` evaluator, Ford-Johnson merge-insertion sort `PmergeMe`) |

## Tech Stack

- **Language:** C++98
- **Build:** Standalone GNU `Makefile` per exercise

## Quick Start

Each exercise builds independently from its directory:

```bash
git clone https://github.com/zombieB0Y/CPP.git
cd CPP/cpp09/ex02
make
./PmergeMe 3 5 9 7 4
```

Clean any exercise directory with `make clean` or `make fclean`.
