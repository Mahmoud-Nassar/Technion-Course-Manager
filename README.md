# Technion Course Manager

A command-line system in C99 for managing students, grade sheets and reports by Technion grading rules.

## Features
- Students: add, remove, log in and out
- Friends: send requests, handle them, unfriend
- Grades: add, remove and update
- Reports: full, clean, best, worst, reference and faculty request

## Design
Modular abstract data types (course manager, student, semester, grade sheet, friends, request) with error codes for failures.

The application uses the list and set library supplied by the course (`libmtm.a`). `list_mtm/` contains my own generic linked list, with its tests.

## Build and run
```bash
make CC="gcc -no-pie"
./mtm_cm [-i input_file] [-o output_file]
```
Without `-i` or `-o`, the program uses standard input or output. `-no-pie` is needed on newer Linux systems to link `libmtm.a`.

## Tests
```bash
make CC="gcc -no-pie" tests
./student_test
./list_mtm_test
```

## Background
Technion programming course project.
