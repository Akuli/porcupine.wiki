A project is one of the topmost folders showing up in the directory tree at left. For example, in the following screenshot, Porcupine considers `~/porcu`, `~`, `~/musicnotation/v3` and `/tmp` to be projects:

![Projects in directory tree](images/project.png)

Here `~` is an abbreviation for your home folder. For example, it means `/home/akuli` on my computer, and `C:\Users\username` on most Windows computers. Folders inside a project, such as `.github` and `scripts` inside `~/typeshed` in this case, are not projects themselves.

When you open a file, Porcupine figures out which folder containing it is the project, and adds it to the directory tree if not already there. The project of a file named `/foo/bar/baz.py` (or `C:\foo\bar\baz.py`) is not necessarily `/foo/bar`, because `/foo` could be a project containing a folder named `/foo/bar`. I have tried to make this work correctly in most cases, and the details are documented [in the plugin API docs](https://akuli.github.io/porcupine/utils.html#porcupine.utils.find_project_root). Read them if Porcupine doesn't detect a folder as a project like you would expect.


## Python virtualenvs

If you program a lot in Python, you should use virtualenvs (or venvs for short) if you aren't already using them. They are a way to install packages so that everything happens within a single project-specific directory, and you can easily uninstall everything by simply deleting it.

If you named your venv so that its name contains `env` (such as `env` or `env3` or `my-venv`), Porcupine should find it automatically, but if it doesn't, you can right-click the venv and choose "Use this Python venv". The venv must be inside the project you want to use it for.

If you have multiple venvs, Porcupine will default to the venv with the shortest name. The intent is that if you have `project_folder/venv` and `project_folder/venv-old`, it should choose `venv`, not `venv-old`. If Porcupine uses the wrong venv, you can change it by right-clicking as described above.

To check whether Porcupine uses the venv correctly, try running a file in it by pressing F5. (Larger projects are typically structured in a way that makes this fail with `ImportError` or `ModuleNotFoundError`, but you can always make a new empty file inside the project and run that.) The blue text in the beginning of the terminal tells what command is being used, and the venv is part of the command.

![Running an empty Python file in Porcupine with venv](images/env-running.png)

In the above screenshot, the file runs with a Python executable named `bin/python` from a virtualenv named `env` inside the project `/home/akuli/porcu`.