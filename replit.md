# C List & Stack Exercises

## Overview
A C programming laboratory project focused on implementing List (ArrayList) and Stack data structures. Students implement functions in `exercises.c` and run `bash test.sh` to validate their work.

## Project Structure
- `exercises.c` — Student implementation file (the only file students should modify)
- `test.c` — Test suite (auto-graded)
- `test.sh` — Build and test runner script (compiles with gcc and runs tests)
- `arraylist.h` / `arraylist.c` — ArrayList TDA implementation
- `stack.h` — Stack TDA interface
- `log` — Test run log file

## Running Tests
```bash
bash test.sh
```
This compiles `test.c` with gcc and runs all tests, reporting pass/fail scores.

## Workflow
- **Start application**: runs `bash test.sh` (console output)

## Language & Build
- Language: C (GCC 14)
- No frontend, no backend web server, no package manager
- Pure CLI/console project
