# Library Management CLI

A Python command-line application for managing books and loans across three sample libraries.

I built this as a personal project to practice reading and writing JSON files in Python.

## Features

- Browse the catalog and see which books are on loan.
- Add or delete books and record loans and returns.
- Switch between City Library, University Library, and School Library.

## Prerequisites

Python 3. No extra packages are required.

## Download the project

On GitHub, click Code → Download ZIP and extract the ZIP file.

## Run the application

Open a terminal in the extracted project folder. Use `python3` on macOS and Linux. On Windows, use `python` instead.

```
python3 library_management_cli.py
```

## Try it out

For a quick example, enter `1` to select City Library. In the main menu, enter `2` to see which books are on loan and who borrowed them. Press Enter after each choice. You can try other actions from the main menu, such as adding a book or switching libraries. Enter `0` to exit.

Changes to books and loans are saved directly to the selected library’s JSON file. The included JSON files contain sample books and loans. If a library’s file is missing, the library starts empty and the app creates the file when you add the first book.

## Note

I used AI tools to help revise the code and documentation for this project.
