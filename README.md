# CSE233 - Assignment 2

## Description

Operating Systems - Lab 5: Process Management.

This project demonstrates process creation using
fork(), starting and stopping processes, and
the role of the linker and loader in C programs.

## Requirements

- Linux operating system
- GCC (GNU Compiler Collection)
- GNU Make
- ldd (List Dynamic Dependencies)

## Project Files

| File | Description |
| --- | --- |
| process_creation.c | Process creation using fork() |
| file1.c | Definition of the hello() function |
| file2.c | Calling the hello() function |
| simple_program.c | Loader example |
| Makefile | Compiling and running the C programs |
| theory.txt | Linker and Loader definitions |
| code_explanation.txt | Explanation of the code |
| screenshots/ | Compilation and execution results |
| LICENSE | Open source license |

## Installation

Clone the repository:

```bash
git clone https://github.com/mariam123ahmed/CSE233-Assignment-2.git
cd CSE233-Assignment-2
```

## Usage

Compile all programs:

```bash
make
```

Run all programs:

```bash
make run
```

Remove the executable files:

```bash
make clean
```

List dynamic library dependencies:

```bash
ldd simple_program
```

## Screenshots

Compilation and execution screenshots are
available in the [screenshots](screenshots/) folder.

## Contributing

This is an individual university assignment.
External contributions are not accepted.

## Acknowledgments

CSE233 - Operating Systems.
Lab 5: Process Management.
Alamein International University.

## License

This project uses the MIT License.
See the [LICENSE](LICENSE) file for details.