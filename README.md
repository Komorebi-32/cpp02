*This project has been created as part of the 42 curriculum by bkaras-g.*

# C++ Module 02

## Description

Third module of the C++ series at 42. It builds a fixed-point number class step by step, then uses it to decide whether a point is inside a triangle.

**What it covers:** ad-hoc polymorphism, operator overloading, Orthodox Canonical Form, fixed-point arithmetic.

| Exercise | Program | What it does |
|---|---|---|
| `ex00` | `getafix` | First version of `Fixed`, in Orthodox Canonical Form, with 8 fractional bits. |
| `ex01` | `geta_nicer_fix` | Adds conversions from and to `int` and `float`, and the `<<` operator. |
| `ex02` | `geta_wonderful_fix` | Adds comparison, arithmetic, increment and decrement operators, plus `min` and `max`. |
| `ex03` | `bsp` | Checks whether a point is strictly inside a triangle by comparing areas. Points on an edge or a vertex are outside. |

## Instructions

You need a C++ compiler and `make`. Each exercise has its own folder and its own `Makefile`, and compiles with `-Wall -Wextra -Werror` in C++98.

```bash
git clone https://github.com/Komorebi-32/cpp02.git
cd cpp02/ex00
make
```

`make clean` removes the object files, `make fclean` also removes the program, and `make re` rebuilds everything.

### Examples

```console
$ ./bsp
--- Triangle: A(0,0), B(10,0), C(0,10) ---

[Inside Points]
Test Point(1, 1): OK (Expected: True, Got: True)
Test Point(3, 3): OK (Expected: True, Got: True)
...
```

## Resources

- [Fixed-point arithmetic](https://en.wikipedia.org/wiki/Fixed-point_arithmetic)
- [ISO C++ FAQ: operator overloading](https://isocpp.org/wiki/faq/operator-overloading)
- [cppreference: the rule of three](https://en.cppreference.com/w/cpp/language/rule_of_three)
- [Subject of the module](en.subject.cpp02.pdf) (PDF)

### How AI was used

This README was drafted with Claude (Anthropic) from the source code and the subject.

<!-- TODO (bkaras-g): the 42 subject asks how AI was used, for which tasks and which parts. Complete this section before merging. -->
