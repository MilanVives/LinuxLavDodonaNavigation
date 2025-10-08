# Linux Navigation Exercises (Dodona)

This repository contains **10 Bash IO exercises** about directory navigation on Ubuntu 22.04/24.04.
Students should submit a Bash script that **prints the exact command** they would run (e.g., `cd ../Downloads`).

## How it works
Each exercise uses **IO evaluation**: there is no input; the expected output is the exact command string followed by a newline.
This keeps the focus on writing the correct command while allowing Dodona to auto-grade.

> Tip for students: your solution file can be as simple as `echo "cd ../Downloads"`.

## Note for instructors
- Alternative correct answers (e.g., `cd ~` vs `cd /home/$USER`) are not accounted for by IO tests.
  If you want to allow multiple variants, adjust the `evaluation` to a custom judge or provide additional acceptable outputs.
- These tasks are designed so that one canonical command is expected per exercise.