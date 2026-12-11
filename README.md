# Library Management CLI

A Python command-line app for managing books and loans across three sample libraries. I built it while learning how to work with classes and store data in JSON files.

## Run

You only need Python 3. Run this command from the project folder (`python` on Windows).

```bash
python3 library_management_cli.py
```

## Example

Choose `1` for City Library, then `2` to see which books are on loan and who borrowed them.

```text
Options for City Library:
1. Display all books
2. Display loaned books
3. Lend a book
4. Return a book
5. Add a book
6. Delete a book
7. Change library
0. Exit program
```

Changes to books and loans are saved directly to the selected library’s JSON file.

[City Library](city_library.json) · [University Library](university_library.json) · [School Library](school_library.json)
