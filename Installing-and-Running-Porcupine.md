These instructions will help you get Porcupine up and running. You need
to have Python installed and you need to know how to run it on a
PowerShell or terminal. If you have no idea what that means I recommend
reading [this chapter in my Python
tutorial](https://github.com/Akuli/python-tutorial/blob/master/basics/installing-python.md).

## Installing Porcupine

Python comes with a package installing program called pip, and
installing porcupine with it is easy. If you are using Windows, open a
PowerShell (but don't run Python yet), and run this command:

    py -m pip install --user http://goo.gl/SnlfHw

On most other operating systems, like Linux and Mac OSX, you can run
this command on a terminal instead:

    python3 -m pip install --user http://goo.gl/SnlfHw

Next pip will display some information about what it's doing and soon
you'll have Porcupine installed and ready to go. Great! :)

See [Common problems](#common-problems) if the commands don't work.

## Running Porcupine

Now you can run Porcupine a lot like we just ran pip. If you're using
Windows, run this command on a PowerShell:

    pyw -m porcupine

If not, run this command instead:

    python3 -m porcupine &

You can close the PowerShell or terminal after starting Porcupine.

As a handy shortcut, Porcupine should also install a `porcu` command
that is equivalent to the above commands, so just typing `porcu` may be
enough depending on how your system is set up.

## Updating Porcupine

If it's been a while since you installed Porcupine I may have added more
features to it or fixed something annoying. You can update your
Porcupine to try out the latest features.

Windows command:

    py -m pip install --user --upgrade http://goo.gl/SnlfHw

Linux command:

    python3 -m pip install --user --upgrade http://goo.gl/SnlfHw

Restart Porcupine.

## Uninstalling Porcupine

If you don't like Porcupine, please [tell me
why](https://github.com/Akuli/porcupine/issues/new) so I can make it
better.

Of course, you can also get rid of Porcupine easily. Here's a windows
command:

    py -m pip uninstall porcupine

And here's a command for other operating systems:

    python3 -m pip uninstall porcupine

## Common problems

Usually installing Porcupine goes smoothly, but sometimes things don't
work. Here are some of the problems you may get and instructions for
solving them:

### "No module named pip", "No module named tkinter" or "No module named setuptools"

If you get these errors on Windows or Mac OSX, try removing Python and
installing it again. Python should come with pip, tkinter and
setuptools.

Most Linux distributions come with Python, but they don't come with pip,
tkinter or setuptools because most people don't need them. Fortunately
it's easy to install them with the package manager. For example, run
this command on a terminal if you are using a Debian-based distro, like
Mint or Ubuntu:

    sudo apt install python3-pip python3-tk python3-setuptools

### "HTTP error something while getting blablabla"

Make sure that you have an internet connection and you entered the
command exactly like in these instructions. You can also copy and paste
it.

If you typed everything correctly but you still get this error, then
something's wrong with my commands. [Let me
know](https://github.com/Akuli/porcupine/issues/new) so I can fix them.

### "Porcupine requires Python 3.4 or newer"

If you are using Windows and your Python is too old, [download the
latest Python 3 release for
Windows](https://www.python.org/downloads/windows/). If you have
multiple Python versions installed, you can use `py -3` and `pyw -3`
instead of `py` and `pyw` to run things in Python 3.

If you are using Mac OSX, [download the latest Python 3 release for
Macs](https://www.python.org/downloads/mac-osx/). Also make sure that
you typed `python3` instead of just `python`.

If you get this error on Linux and you are sure that you typed `python3`
instead of `python`, your operating system is very old and you need to
update it.
