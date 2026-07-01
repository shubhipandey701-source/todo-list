**README.md**
```markdown
# To-Do List

A command-line To-Do List application built in Python as part of the DecodeLabs Industrial Training Program (Project 1). Users can add tasks to a list and view them through a simple menu-driven interface.

## Features

- Add tasks via a simple input prompt
- View all tasks numbered using `enumerate()`
- Menu-driven loop that runs until the user exits
- Input validation to prevent empty tasks from being added

## Tech Stack

- **Language:** Python (standard library only, no dependencies)

## Key Concepts Used

- `my_tasks = []` — list as an in-memory data store
- `.append()` — to insert new tasks into the list
- `enumerate()` — professional way to display numbered tasks
- `while True` loop — keeps the menu running
- Functions — decoupled architecture (add, view, menu, main)

## Getting Started

### Prerequisites

- Python 3.x installed on your machine

### Installation

Clone the repository
```bash
git clone https://github.com/<your-username>/todo-list.git
```

Navigate into the project folder
```bash
cd todo-list
```

Run the script
```bash
python todo.py
```

## Usage

When you run the script you will see:
```
===== TO-DO LIST =====
1. Add a task
2. View tasks
3. Exit
```

- Choose **1** to add a new task (e.g. "Finish Python assignment")
- Choose **2** to view all tasks added so far, numbered neatly
- Choose **3** to exit

> **Note:** Tasks are stored in memory only and are cleared when the program exits.

## Future Improvements

- Save tasks to a JSON file so they persist between sessions
- Add ability to mark tasks as complete
- Add ability to delete tasks
- Add priority levels and due dates

## Author

**Shubhi Pandey**
[Portfolio](#) · [GitHub](#)
```
