# C++98 Modules

*42 Lausanne, modules CPP00 to CPP09: 33 exercises, all compiled with `-Wall -Wextra -Werror -std=c++98`.*

![Building blocks: inheritance, templates and containers](docs/hero.jpg)

## In short

**The project.** Ten modules to move from C to C++. Each one introduces one idea through small exercises.

**What I built.** From a megaphone that shouts its arguments to a Bitcoin value converter, a calculator in reverse Polish notation and a merge-insertion sort.

**What I learned.** How C++ organises code around objects, who owns which memory, how to write code that works for any type, and when to let the standard library do the work.

![The ten modules and the idea each one teaches](docs/roadmap.svg)

---

## The modules

| Module | Exercises | The key idea |
|---|---|---|
| [CPP00](CPP00) | Megaphone, PhoneBook | classes, member functions, streams |
| [CPP01](CPP01) | zombies, references, weapons, file replace, Harl | stack or heap, references or pointers, pointers to member functions |
| [CPP02](CPP02) | `Fixed`, a fixed-point number | Orthodox Canonical Form, operator overloading |
| [CPP03](CPP03) | ClapTrap, ScavTrap, FragTrap | inheritance, construction and destruction order |
| [CPP04](CPP04) | Animal, Brain | `virtual`, deep copies, abstract classes |
| [CPP05](CPP05) | Bureaucrat, forms, Intern | exceptions |
| [CPP06](CPP06) | converter, serializer, type identification | `static_cast`, `reinterpret_cast`, `dynamic_cast` |
| [CPP07](CPP07) | `swap`/`min`/`max`, `iter`, `Array` | function and class templates |
| [CPP08](CPP08) | `easyfind`, `Span`, `MutantStack` | containers, iterators, algorithms |
| [CPP09](CPP09) | Bitcoin Exchange, RPN, PmergeMe | choosing the right container |

---

## Highlights

### CPP05: forms and exceptions

![Class diagram of the bureaucrats, the forms and the intern](docs/cpp05-forms.svg)

`AForm` checks the rules once, and each concrete form only describes its own action. From a real run of `CPP05/ex03`:

```text
Intern creates robotomy request
Form RobotomyRequestForm, signed: no, grade to sign: 72, grade to execute: 45
Charlie signed RobotomyRequestForm
* Drilling noises: BZZZZZZZ BZZZZZZZ BZZZZZZZ *
Robotomy of Bender failed!
Charlie executed RobotomyRequestForm
```

### CPP06: one literal, four types

```text
$ ./convert 42.0f
char: '*'
int: 42
float: 42.0f
double: 42.0
```

### CPP09: the STL at work

**Bitcoin Exchange** loads a price history into a `std::map` and gives the value of an amount on a given date (excerpt):

```text
$ ./btc input.txt
2011-01-03 => 3 = 0.9
2011-01-09 => 1 = 0.32
Error: not a positive number.
Error: bad input => 2001-42-42
```

**RPN** evaluates an expression with a `std::stack`:

```text
$ ./RPN "8 9 * 9 - 9 - 9 - 4 - 1 +"
42
```

**PmergeMe** sorts with merge-insertion (Ford-Johnson), using the Jacobsthal sequence to choose the insertion order. It runs once on a `std::vector` and once on a `std::deque`, and times both:

```text
$ ./PmergeMe 3 5 9 7 4
Before: 3 5 9 7 4
After: 3 4 5 7 9
Time to process a range of 5 elements with std::vector : 38 us
Time to process a range of 5 elements with std::deque  : 79 us
```

On 3000 random numbers, one run on my Mac gave about 2.6 ms for `vector` and 4.1 ms for `deque`.

---

## Try it

Every exercise has its own folder and Makefile:

```bash
cd CPP09/ex01
make
./RPN "7 7 * 7 -"
```

---

*More of my 42 projects: [Minishell](https://github.com/sedto/Minishell) · [Philosophers](https://github.com/sedto/Philo) · [Push Swap](https://github.com/sedto/PushSwap) · [So Long](https://github.com/sedto/So_Long) · [NetPractice](https://github.com/sedto/NetPratice)*
