2️⃣ Open the folder in VS Code

In Visual Studio Code:

File → Open Folder → select your project folder

This step matters because VS Code only auto-detects environments inside the opened workspace.

3️⃣ Select the venv interpreter

Press:

Ctrl + Shift + P

Type:

Python: Select Interpreter

Then choose the one like:

./venv/bin/python

or on Windows:

.\venv\Scripts\python.exe

VS Code should show something like:

Python 3.x ('venv': venv)
