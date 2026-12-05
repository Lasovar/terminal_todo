---
highlightTheme: monokai
transition: slide
---

# Terminal Todo

A todo list that lives in your terminal

*How it's built*

---

## What does it do?

![[Pasted image 20261205162533.png]]

+ Arrow keys move the highlight
+ Enter marks a task as done [X]
+ `a` adds a task, `d` deletes one, `q` quits
+ Close it, open it again, and your tasks are still there

---

## Requirements

| Piece        | Its job                                    |
| ------------ | ------------------------------------------ |
| **Python**   | The language the program is written in     |
| **SQLite**   | Remembers the tasks (saves them to a file) |
| **rich**     | Draws colours and highlights on screen     |
| **readchar** | Notices which key you pressed              |

<br>

rich and readchar are libraries: code other people wrote that we can reuse.

---

## Remembering tasks

- Variables disappear when a program closes. To keep the tasks, we save them in a database.
- SQLite keeps the whole database in one file, `todo.db`. Inside it is a table:

| id  | title            | done |
| --- | ---------------- | ---- |
| 1   | Hello new task   | 1    |
| 2   | Another new task | 0    |

`done` is 1 for finished, 0 for not yet.

---

## Queries

The program talks to the database in a language called SQL. Each request is a query.

```sql
SELECT id, title, done FROM tasks ORDER BY id
```

"Give me every task, sorted by id."

---

We only need a few actions for this application

| Action        | Query    |
| ------------- | -------- |
| open the list | `SELECT` |
| `a`           | `INSERT` |
| Enter         | `UPDATE` |
| `d`           | `DELETE` |

---

## Keys and the screen

readchar waits for one key press, without needing Enter:

```python
key = readchar.readkey()
```

rich prints text with colour:

```python
console.print("[green]Task deleted.[/green]")
```

The screen is never edited in place. It is cleared and drawn again from scratch.

---

## The main loop

The program repeats the same four steps until you press `q`.

```mermaid
flowchart TB
    A[1. Load tasks from database] --> B[2. Draw the screen]
    B --> C[3. Wait for a key]
    C --> D[4. Do the action add/done/delete]
    D --> A
```

Most programs with a screen are built around a loop like this.

---

## The loop in code

```python [1|2|3|4|6-11]
while True:
    tasks = load_tasks(db)          # 1. load
    draw(tasks, selected)           # 2. draw
    key = read_key()                # 3. wait for a key

    if key == "q":                  # 4. act
        break
    elif key == "enter":
        toggle_task(db, tasks[selected]["id"])
    elif key == "d":
        delete_task(db, tasks[selected]["id"])
```

Simplified demonstration

---

## Pressing Enter, start to finish

1. readchar reads the key
2. The loop calls `toggle_task`
3. SQLite flips `done` from 0 to 1 and saves it to `todo.db`
4. The loop starts again and loads the tasks
5. rich redraws the list, now with `[x]` next to the task

---

## Running it

```bash
python3 -m venv .venv            # a separate space for this project's libraries
source .venv/bin/activate        # use that space
pip install -r requirements.txt  # install rich and readchar
python3 app.py
```

A task can also be added without opening the list:

```bash
python3 app.py add "Buy milk"
```

---

## Recap

- SQLite stores the tasks in a file
- SQL queries read and change them
- readchar reads the keyboard
- rich draws the screen
- The main loop connects them

<br>

Questions?
