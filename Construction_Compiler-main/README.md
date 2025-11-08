# Compiler Construction Practicals

This repository contains completed laboratory exercises for the Compiler Construction course. Each `practical_*` directory corresponds to an individual assignment, emphasizing the construction of lexical analyzers and parsers using Lex/Flex and Yacc/Bison.

## Getting Started

**Prerequisites:**
- Flex (or Lex)
- Bison (or Yacc)
- GCC (for compiling generated C files)

### Setup and Compilation

1. Open the relevant `practical_*` directory for the assignment.
2. For exercises containing both `.l` (lexer specification) and `.y` (parser specification) files, use the following workflow:
   ```
   flex filename.l
   bison -d filename.y
   gcc lex.yy.c filename.tab.c -o executable_name
   ```
   Replace `filename` and `executable_name` with the appropriate names based on your practical.
3. Execute the compiled program with the required input files for testing.

## Repository Structure

- `practical_1` … `practical_10`: Contains all lab exercise source codes, each directory corresponding to a separate task.
- `.gitignore`: Configuration to exclude all automatically generated and binary files from source control.
- `README.md`: Provides documentation, instructions, and guidelines for using and contributing to the repository.

## How to Contribute

1. Fork the repository to your own GitHub profile.
2. Create a dedicated feature branch for your enhancements.
3. Make changes and commit them with clear, descriptive commit messages.
4. Submit a pull request for review and discussion.

## License

Please include the appropriate licensing information and terms of use (e.g., MIT, GPL), as required by your institution or personal preference.
