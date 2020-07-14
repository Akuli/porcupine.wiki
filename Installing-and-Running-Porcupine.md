These instructions will help you get Porcupine up and running. You need
to have Python installed and you need to know how to run it on a
PowerShell or terminal. If you have no idea what that means I recommend
reading [this chapter in my Python
tutorial](https://github.com/Akuli/python-tutorial/blob/master/basics/installing-python.md).

## Installing and running Porcupine

There are instructions in [the README](https://github.com/Akuli/porcupine#installing-porcupine).

If you want to start Porcupine and keep it running on the terminal or command
prompt, run it like this on Windows:

```
py -m porcupine
```

Do this instead on other operating systems:

```
python3 -m porcupine
```

You can also add `--verbose` to the end of either command to get more
things printed on the terminal or command prompt.

## Updating Porcupine

If it's been a while since you installed Porcupine I may have added more
features to it or fixed something annoying. You can update your
Porcupine to try out the latest features.

Windows command:

    py -m pip install --upgrade https://github.com/Akuli/porcupine/archive/master.zip

The command for other operating systems:

    python3 -m pip install --upgrade https://github.com/Akuli/porcupine/archive/master.zip

Restart Porcupine.

If syntax highlighting doesn't work after the update, delete
[filetypes.ini](https://akuli.github.io/porcupine/filetypes.html) and
restart Porcupine. Old Porcupines don't create a `pygments_lexer` entry
in the manual

## Uninstalling Porcupine

If you don't like Porcupine, please [tell me
why](https://github.com/Akuli/porcupine/issues/new) so I can make it
better.

Of course, you can also get rid of Porcupine easily. Here's a windows
command:

    py -m pip uninstall porcupine

And here's a command for other operating systems:

    python3 -m pip uninstall porcupine
