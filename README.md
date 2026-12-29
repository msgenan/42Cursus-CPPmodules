# C++ Modules

Ten modules of C++98 exercises that go from the first class to templates, containers and algorithms. Each exercise is a small program of its own.

A 42 project by [@msgenan](https://github.com/msgenan).

## What is in it

| Module | Subject | Exercises |
|---|---|---|
| `cpp00` | Classes, member functions, streams | Megaphone, PhoneBook, Account |
| `cpp01` | Memory, references, pointers to members | Zombie, Zombie horde, Brain, Weapon, Replace, Harl, Harl filter |
| `cpp02` | Operator overloading, canonical form | Fixed-point numbers, point in a triangle |
| `cpp03` | Inheritance | ClapTrap, ScavTrap, FragTrap, DiamondTrap |
| `cpp04` | Polymorphism, abstract classes | Animals and their brains |
| `cpp05` | Exceptions | Bureaucrat, forms, Intern |
| `cpp06` | Casts | Scalar converter, serialization, type identification |
| `cpp07` | Templates | swap, min and max, iter, Array |
| `cpp08` | Containers, iterators, algorithms | easyfind, Span, MutantStack |
| `cpp09` | Choosing the right container | Bitcoin exchange, RPN calculator, PmergeMe |

## Run it

Every exercise has its own `Makefile`:

```sh
git clone https://github.com/msgenan/42Cursus-CPPmodules.git
cd 42Cursus-CPPmodules/cpp09/ex01
make
./RPN "8 9 * 9 - 9 - 9 - 4 - 1 +"    # 42
```

The program's name is the `NAME` line at the top of the `Makefile`.

## Worth a look

- **[PmergeMe](cpp09/ex02)** sorts with the Ford-Johnson algorithm, once with `std::vector` and once with `std::deque`, and prints the time of both. Numbers are paired, the larger halves are sorted recursively, and the smaller ones are inserted by binary search in Jacobsthal order.
- **[Bitcoin exchange](cpp09/ex00)** keeps the price history in a `std::map`, so a date with no price finds the closest earlier one directly.
- **[DiamondTrap](cpp03/ex03)** inherits from two classes that share a parent, and uses virtual inheritance to have only one copy of it.
- **[MutantStack](cpp08/ex02)** is a `std::stack` that can be walked with iterators, by opening up the container underneath.

## Code

```
cppXX/exYY         one exercise: Makefile, classes, main.cpp
cppXX/documents    the exercise text
```

Everything compiles with `-Wall -Wextra -Werror -std=c++98`.
