You have probably [installed Porcupine](Installing Porcupine.md). Let's
learn to use it!

## Hello World!

When you start Porcupine (as described in the installing page), it looks
roughly like this:

![Porcupine after starting it.](images/just-started.png)

That's something most other editors don't have. You haven't done
anything yet, and the editor already greets you in a friendly way and
tells you how to use it.

Let's start by pressing Ctrl+N like the welcome message suggest. We'll
get something like this:

Let's write some code into it:

![The Hello World program in Porcupine.](images/some-code.png)

Note that the "New file" text turned red. This is Porcupine's way to
tell you that you haven't saved the file.

Save the file by pressing Ctrl+S. Porcupine will ask where you want to
save the file, and then the tab's text will turn white again. Porcupine
also makes sure that you have one empty line at the end of the file
because it's usually considered good practice.

Of course, Porcupine remembers where you saved the file so next time it
will just save it without asking anything.

Let's run our code by pressing F5:

![The Hello World program in the terminal.](images/some-code.png)

Running things in a terminal like this is not actually my idea, I
borrowed it from an editor called [Geany](http://geany.org/).

## Looking around

It's a good idea to pay attention to everything you see. When we created
a new file, it looked like this:

![New file in Porcupine.](images/new-file.png)

There are many things to pay attention to here. Why is there a number 1
at left? What's the red line at right?

If you enter code with more lines, you'll get more numbers at left. The
reason is that if you show your code to somebody they might say
something like "what does line 10 do". Or if your program has an error,
Python will print something like "File thingy.py, line 10".

[TODO]: # (add a go to line plugin, maybe Ctrl+L)

By default, there are exactly 79 characters before the red line at
right. Your code will work if you go past the 79 characters and
Porcupine won't prevent you from doing that, but [the official Python
style guide](https://www.python.org/dev/peps/pep-0008/) recommends
staying in 79 characters.

## The Menus

It's also a good idea to browse the menus and see what they contain.
This way you'll find what you're looking for easily later.

Almost all menu buttons have nice keyboard shortcuts, like Ctrl+N and
Ctrl+S. If you find yourself opening something from a menu often I
recommend using the keyboard shortcut instead. You'll save a lot of
time.

There are also some buttons in the menus that are especially useful:

### "Free Python chat" in the Help menu and the "Pastebin to" menu

Unlike the help menus in most other prorams, Porcupine's help menu is
actually helpful. If you have trouble with Python, just click the "Free
Python chat" button and ask a question. It's free and there are many
people who want to help you. All you need is an internet connection.

People helping you often want to see your code. **Don't just paste it to
the chat** because it would look like an awful mess of multiple messages
to everyone else. Use the pastebin menu instead, and send the link to
the chat. It doesn't matter which pastebin button you use, all of them
are OK.

### "Color Themes" in the Settings menu

Unlike most other editors, Porcupine has a dark color theme by default.
Your eyes will thank you after programming for a few hours. Porcupine
comes with a few other color themes too, so you can choose whatever you
want.

### "Find and Replace" in the Edit menu

This option is useful for things like renaming variables. For example,
if you have a variable called `message` and you want to rename it to
`greeting`, just replace `message` with `greeting` using this option.

### "Porcupine Settings" in the Settings menu

This option doesn't work :( I'll fix it some day.
