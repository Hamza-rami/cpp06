# C++ Module 06: Casting and Runtime Type Identification

1337 / 42 coursework on scalar conversion, pointer casting and RTTI.

## Architecture and features

The examples convert scalar literals, round-trip a pointer through an integer inside one process, and identify derived classes through a pointer and a reference. Pointer serialization here does not persist data.

## Build and use

Use a C++ compiler and Make. Each exercise has its own Makefile and executable; there is no root build.

```bash
make -C ex00
./ex00/convert 42
```
