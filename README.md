<p align="center">
  <strong> C++ Journey Of Varun-Mangwani</strong></strong><br />
  Text-Processing | OOPS | Day Wise Learning
</p>

 <img src="./cpluskit.png" alt="cpluskit">
<p align="center">
  <strong>A hands-on journey through C++ programming.</strong><br />
  Practice programs, object-oriented programming, problem-solving exercises, and text-processing experiments.
</p>

<p align="center">
  <a href="https://github.com/Varun-Mangwani/Cpp-Journey">GitHub Repository</a>
  &nbsp;•&nbsp;
  <a href="https://github.com/Varun-Mangwani">Developer Profile</a>
</p>

---

## About the Project

**Cpp-Journey** is a personal C++ learning and practice repository by **Varun Mangwani**. It brings together small programs, concept-based experiments, and problem-solving exercises created while learning and strengthening C++ programming skills.

The repository is organized into topic-focused folders so that individual concepts and programs can be explored, compiled, and practiced independently. It is an evolving record of the learning process rather than a single application or a packaged C++ library.

## What You'll Find Here

### 1. Learning Day By Day

A collection of C++ practice work organized around continuous, incremental learning. This area provides a place to experiment with language syntax, implement concepts, and keep track of progress through hands-on coding.

[Explore Learning Day By Day](./Learning%20Day%20By%20Day/)

### 2. Object-Oriented Programming (OOPS)

A dedicated area for studying and practicing object-oriented programming in C++. Use it to explore how C++ programs can be organized around classes, objects, and reusable structures.

[Explore OOPS](./OOPS/)

### 3. Question Bank

A topic for programming questions and practice problems. This section supports revision, logical thinking, and learning by implementing solutions.

> The repository currently names this directory `Qestion Bank` (without the second “u” in “Question”). The link below intentionally preserves the existing folder name.

[Explore the Question Bank](./Qestion%20Bank/)

### 4. Text Processing

A dedicated collection for text- and string-oriented C++ practice. This area is useful for exploring character data, string handling, and text manipulation through code examples.

[Explore Text Processing](./Text%20Processing/)

### 5. Binary to Decimal Conversion

The root-level `BinToDec.cpp` file is a standalone console program that demonstrates converting a binary input into its decimal value using positional powers of two.

### 6. Output and Editor Configuration

- `output/` — a directory for output-related files or artifacts included in the repository.
- `.vscode/` — Visual Studio Code workspace configuration files.

## Repository Structure

```text
Cpp-Journey/
│
├── .vscode/                    # VS Code workspace configuration
├── Learning Day By Day/        # Day-by-day C++ learning and practice
├── OOPS/                       # Object-oriented programming practice
├── Qestion Bank/               # Programming questions and exercises
├── Text Processing/            # String and text-processing practice
├── output/                     # Output-related files and artifacts
├── BinToDec.cpp                # Binary-to-decimal conversion example
└── README.md                   # Project documentation
```

## Getting Started

### Prerequisites

Install a C++ compiler and Git:

- **GCC (`g++`)** — available on Linux and through toolchains such as MinGW-w64 or MSYS2 on Windows.
- **Clang (`clang++`)** — another supported C++ compiler.
- **Visual Studio** — on Windows, you can also use the Microsoft C++ compiler (`cl`).
- **Git** — to clone the repository.

The repository does not currently define a single root-level build system. The examples should be compiled individually, using the source file you want to run.

### 1. Clone the repository

```bash
git clone https://github.com/Varun-Mangwani/Cpp-Journey.git
cd Cpp-Journey
```

### 2. Compile a program

For example, to compile the binary-to-decimal program from the repository root with GCC:

```bash
g++ -std=c++17 -Wall -Wextra -pedantic BinToDec.cpp -o bin_to_dec
```

### 3. Run the executable

On Linux or macOS:

```bash
./bin_to_dec
```

On Windows (depending on your terminal and compiler):

```powershell
.\bin_to_dec.exe
```

### Compile another example

Move into the folder containing the `.cpp` file and compile that file. For example:

```bash
cd "Text Processing"
g++ -std=c++17 -Wall -Wextra -pedantic your_file.cpp -o your_program
./your_program
```

Replace `your_file.cpp` with the actual source filename. If a program is split across multiple source files, compile and link all required `.cpp` files together.

## How to Use This Repository

1. Choose a topic folder or a specific practice program.
2. Read the source code and identify the concept being demonstrated.
3. Compile the selected `.cpp` file with your C++ compiler.
4. Run the executable with different inputs.
5. Modify the program, test edge cases, and compare the output.
6. Add new exercises or improve existing solutions as your understanding grows.

## Learning Approach

This repository follows a practical learning approach:

- **Learn:** understand a C++ concept or problem.
- **Implement:** write a small program to apply it.
- **Experiment:** change inputs, test edge cases, and observe behavior.
- **Improve:** refactor the solution and make it easier to read and maintain.

## Future Improvements

Possible directions for expanding the repository include:

- Add a short README to each topic folder explaining its contents.
- Organize practice programs with consistent numbering and filenames.
- Add sample inputs and outputs for programs where they improve understanding.
- Include time and space complexity notes for algorithmic exercises.
- Expand coverage of STL containers, algorithms, pointers, memory management, and modern C++ features as those topics are practiced.
- Add automated tests or a root-level build system when the project grows.

These are potential improvements, not claims that the features are already implemented.

## Contributing

This is primarily a personal learning repository. Suggestions, corrections, and learning resources are welcome. For a substantial change, open an issue or submit a pull request describing the improvement.

## Author

**Varun Mangwani**

- GitHub: [@Varun-Mangwani](https://github.com/Varun-Mangwani)
- Repository: [Cpp-Journey](https://github.com/Varun-Mangwani/Cpp-Journey)

---

<p align="center">
  <strong>Keep Learning. Keep Building. Keep Improving.</strong>
</p>
