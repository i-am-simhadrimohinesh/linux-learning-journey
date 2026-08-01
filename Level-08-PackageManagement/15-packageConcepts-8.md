# Package Management (Part 8)

> **Level:** Intermediate  
> **Topic:** Building Software from Source
> **Goal:** Understand what source code is, why software is sometimes built from source, and learn the complete compilation and installation process using `configure`, `make`, `make install`, and `cmake`.

---

# 1. Introduction

Most Linux software is installed using package managers such as:

- APT
- DNF
- YUM

However, not all software is available in repositories.

Sometimes you may need to:

- Install the latest version
- Test development software
- Customize compile options
- Build software for a specific environment

In these situations, software is often installed directly from its **source code**.

---

# 2. What is Source Code?

Source code is the human-readable program written by software developers.

Examples of programming languages include:

- C
- C++
- Go
- Rust
- Python

Unlike binary packages, source code cannot be executed directly.

It must first be converted into machine code through **compilation**.

---

# 3. Source Code vs Binary Packages

| Source Code | Binary Package |
|-------------|----------------|
| Human-readable | Machine-readable |
| Requires compilation | Ready to execute |
| Customizable | Standard installation |
| Longer installation | Faster installation |
| Developer-friendly | User-friendly |

---

# 4. Software Build Process

Building software from source generally follows this workflow:

```text
Download Source Code

↓

Extract Archive

↓

Configure Build

↓

Compile Source Code

↓

Install Software
```

Each step prepares the software for execution on the target system.

---

# Part 1 – Obtaining Source Code

---

# 5. Downloading Source Code

Source code is commonly distributed as compressed archives.

Examples:

```text
program.tar.gz

project.tar.xz

software.zip
```

It may also be downloaded from:

- Project websites
- Git repositories
- Open-source hosting platforms

---

# 6. Extracting Source Code

Before building the software, extract the archive.

Example:

```bash
tar -xvf project.tar.gz
```

Move into the extracted directory:

```bash
cd project
```

Typical directory contents:

```text
project/

├── README
├── LICENSE
├── configure
├── Makefile
├── src/
└── docs/
```

---

# 7. Reading Documentation

Before compiling, check the documentation.

Common files include:

```text
README

INSTALL

LICENSE

CHANGELOG
```

These files often describe:

- Dependencies
- Build requirements
- Installation instructions

---

# Part 2 – Configuration

---

# 8. What is Configuration?

Before compilation, the build system examines your computer.

It checks:

- Operating system
- Compiler availability
- Required libraries
- Header files
- Build options

This process prepares the software for compilation.

---

# 9. The `configure` Script

Many traditional Linux projects include a configuration script.

Run:

```bash
./configure
```

The script:

- Detects installed libraries
- Checks compiler support
- Generates build configuration files
- Creates a Makefile

---

# 10. Configuration Workflow

```text
Source Code

↓

Run configure

↓

Check System

↓

Generate Makefile

↓

Ready to Compile
```

---

# 11. Custom Configuration Options

Many projects support optional configuration flags.

Example:

```bash
./configure --prefix=/opt/myapp
```

The `--prefix` option changes the installation directory.

Other options may enable or disable specific features depending on the project.

---

# Part 3 – Compilation

---

# 12. What is Compilation?

Compilation converts source code into executable machine code.

Compiler example:

```text
Source Code

↓

Compiler

↓

Executable Program
```

Most C and C++ software uses:

- GCC
- Clang

---

# 13. The `make` Command

After configuration, compile the project.

Run:

```bash
make
```

The `make` command reads instructions from the generated **Makefile**.

It compiles only the required source files.

---

# 14. Compilation Process

```text
Source Files

↓

Makefile

↓

Compiler

↓

Object Files

↓

Executable Program
```

---

# 15. Parallel Compilation

Large projects can take a long time to compile.

Use multiple CPU cores:

```bash
make -j4
```

or automatically use all available cores:

```bash
make -j$(nproc)
```

This significantly reduces build time on multi-core systems.

---

# Part 4 – Installation

---

# 16. Installing the Software

After successful compilation:

```bash
sudo make install
```

This copies files into system directories such as:

```text
/usr/local/bin

/usr/local/lib

/usr/local/share
```

The software becomes available for normal use.

---

# 17. Installation Workflow

```text
Compiled Program

↓

make install

↓

Copy Files

↓

System Directories

↓

Ready to Use
```

---

# 18. Why Use `sudo`?

Installation usually writes to protected system directories.

Administrative privileges are therefore required.

Example:

```bash
sudo make install
```

---

# Part 5 – Understanding Makefiles

---

# 19. What is a Makefile?

A **Makefile** is a file containing build instructions.

It specifies:

- Source files
- Compiler options
- Libraries
- Build order
- Installation rules

Example:

```text
Source Files

↓

Makefile

↓

Compiler

↓

Executable
```

---

# 20. Common Make Targets

Many Makefiles provide useful targets.

| Command | Purpose |
|----------|---------|
| `make` | Compile the project |
| `make install` | Install compiled software |
| `make clean` | Remove compiled files |
| `make uninstall` | Remove installed software (if supported) |

Not every project supports every target.

---

# Part 6 – Building with CMake

---

# 21. What is CMake?

Modern software often uses **CMake** instead of traditional configure scripts.

CMake generates build files for different platforms and compilers.

Advantages include:

- Cross-platform support
- Flexible build configuration
- Better project organization
- IDE integration

---

# 22. Basic CMake Workflow

Create a separate build directory:

```bash
mkdir build
cd build
```

Generate build files:

```bash
cmake ..
```

Compile:

```bash
cmake --build .
```

Install:

```bash
sudo cmake --install .
```

---

# 23. Out-of-Source Builds

Modern CMake projects recommend:

```text
Project/

├── source files

└── build/
```

Advantages:

- Keeps source directory clean
- Easy cleanup
- Supports multiple build configurations
- Better project organization

---

# Part 7 – Real-World Example

---

# 24. Traditional Build Example

```bash
tar -xvf program.tar.gz

cd program

./configure

make

sudo make install
```

This is the classic Linux build process used by many open-source projects.

---

# 25. Modern CMake Example

```bash
tar -xvf project.tar.gz

cd project

mkdir build

cd build

cmake ..

cmake --build .

sudo cmake --install .
```

This is the preferred workflow for many modern C++ projects.

---

# 26. Build Workflow Comparison

### Traditional

```text
Extract

↓

configure

↓

make

↓

make install
```

---

### Modern

```text
Extract

↓

cmake

↓

cmake --build

↓

cmake --install
```

---

# Part 8 – Common Mistakes

---

# 27. Skipping Documentation

Always read the project's:

- README
- INSTALL

before compiling.

Some projects have unique build requirements.

---

# 28. Missing Development Libraries

Compilation may fail if required development packages are missing.

Typical errors include:

```text
Library not found

Header file missing
```

Install the required development packages before rebuilding.

---

# 29. Running `make` Before `configure`

For traditional projects, always run:

```bash
./configure
```

before:

```bash
make
```

Otherwise, the necessary Makefile may not exist.

---

# 30. Installing Without Testing

Before running:

```bash
sudo make install
```

ensure that the build completed successfully and the compiled program works as expected.

---

# 31. Building Inside the Source Directory (CMake)

Modern CMake projects recommend using a separate `build` directory instead of compiling directly inside the source tree.

---

# Quick Reference

| Command | Purpose |
|----------|---------|
| `./configure` | Prepare the project for compilation |
| `make` | Compile the source code |
| `make -j$(nproc)` | Compile using all CPU cores |
| `sudo make install` | Install compiled software |
| `make clean` | Remove compiled files |
| `cmake ..` | Generate build files |
| `cmake --build .` | Compile a CMake project |
| `sudo cmake --install .` | Install a CMake project |

---

# Practice Exercises

## Exercise 1

Explain the difference between source code and binary packages.

---

## Exercise 2

Download and extract a sample source archive. Identify the important files in the project directory.

---

## Exercise 3

Run `./configure` on a traditional project and explain what it does.

---

## Exercise 4

Compile a project using `make` and describe the role of the Makefile.

---

## Exercise 5

Build a CMake-based project using an out-of-source build directory.

---

## Exercise 6

Compare the traditional build process (`configure` + `make`) with the modern CMake workflow.

---

## Exercise 7

Describe common problems encountered when building software from source and explain how to resolve them.

---

# Summary

After completing this section, you should be able to:

- Explain what source code is and how it differs from binary packages.
- Understand the complete software build process from source.
- Configure projects using `./configure`.
- Compile software using `make`.
- Install software using `make install`.
- Understand the purpose of Makefiles and common build targets.
- Build modern projects using CMake and out-of-source builds.
- Recognize and troubleshoot common issues encountered during source compilation.