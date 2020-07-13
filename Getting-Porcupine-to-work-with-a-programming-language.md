# Getting porcupine to work with a programming language

People often ask whether Porcupine supports a programming language X.
This file lists all the things that you may want to do for using Porcupine with a programming language.

Feel free to [create an issue on GitHub](https://github.com/Akuli/porcupine/issues/new)
if you get any issues with following this guide.


## How to edit filetypes.ini

`filetypes.ini` is Porcupine's configuration file for programming language specific settings.
Click the *Edit* menu and choose *Porcupine Settings*.
Then go to the *File Types* tab and click *Edit filetypes.ini*.

If you don't see programming language X listed, then
make a copy of the configuration for some other programming language, and adjust it to your liking.
Save the configuration file and restart Porcupine.

Many of the settings are quite obvious, such as `indent_size` and `tabs2spaces`.
Rest of this page explains the less obvious settings.


## Detecting the correct file type

Python files are usually named `something.py`, so `filetypes.ini` has this in the Python section:

```ini
filename_patterns = *.py
```

Do something similar for the section of programming language X if needed.

You can also specify more than one pattern by separating with spaces.
For example, C code is usually in files named `something.h` and `something.c`,
so this configuration could be useful for C:

```ini
filename_patterns = *.c *.h
```

Porcupine also supports specifying `mimetypes` instead of `filename_patterns`.
Ignore that if you don't know what MIME types are.

Sometimes files are named without the file extension, as in just `foo` instead of `foo.py`,
but they instead have a shebang such as `#!/usr/bin/env python3` on the first line.
Porcupine supports that by letting you specify `shebang_regex`.
For example, this line is in the default Python configuration:

```ini
shebang_regex = python(\\d(\\.\\d)?)?$
```

This matches any files whose first line ends with either `python`, `pythonX` or `pythonX.Y`,
where `X` and `Y` are digits.

The shebang must be on the first line of the file with no indentation in front,
and that first line must start with `#!`.
This is how shebangs work, and not a Porcupine limitation.


## Syntax highlighting

Try opening a file written in programming language X.
If it syntax highlights correctly, you can skip rest of this section.

There is [a list of supported languages](https://pygments.org/docs/lexers/) in Pygments documentation.
Pygments is the library that Porcupine uses for syntax highlighting.
For example, if you want to use `pygments.lexers.zig.ZigLexer` from the above link, add this to the filetype config:

```ini
pygments_lexer = pygments.lexers.zig.ZigLexer
```

If your language is not supported by Pygments, it might be still possible to get highlighting for it.
Try to search for a Pygments lexer for that language.
If you find one, put it somewhere where Porcupine's Python can import it
(TODO: explain in more detail),
let's say `class LexerClass` in file `lexer_filename.py`.
Then you can add this to `filetypes.ini`:

```ini
pygments_lexer = lexer_filename.LexerClass
```


## Autocompletions with langserver

Porcupine's autocompletions work with a langserver.
It's a program that runs on your computer and doesn't use the internet at all,
unlike you might guess from the name.
Porcupine requests completions from the langserver and displays them to you.

Start by finding and installing a langserver for the programming language X.
I don't have any more detailed instructions, because this depends a lot on which programming language is in question.
Search the internet.

When the langserver is installed, you should be able to invoke it from the terminal or command prompt with some command.
For example, typing `pyls` on the terminal starts the
[Python language server](https://github.com/palantir/python-language-server)
that I use, so I have this in my Python configuration in my `filetypes.ini`:

```ini
[Python]
filename_patterns = *.py
...
langserver_command = pyls
langserver_language_id = python
```

Set `langserver_command` to whatever command you want,
specifying absolute paths as necessary.
To find the correct `langserver_language_id`, click
[this link](https://microsoft.github.io/language-server-protocol/specifications/specification-current/#textDocumentItem)
and scroll down a bit.
You should find a table of all valid `langserver_language_id` values.

Each langserver uses either stdio (also known as stdin and stdout) or a TCP socket.
Some langservers have an option to choose this;
for example, `pyls --tcp` uses a TCP socket but just `pyls` uses stdio.
If it's possible to run the langserver with stdio, then I recommend doing that
because configuring it should be as easy as the `pyls` example above.

If the langserver needs to be used with a TCP socket for whatever reason, then
you need to configure Porcupine to use TCP as well.
You also need to tell Porcupine which TCP port number the langserver uses.
You can often figure this out by launching the langserver on the terminal
(and interrupting it with Ctrl+C).
This is the case with [javascript-typescript-langserver](https://github.com/sourcegraph/javascript-typescript-langserver), for example:

```
$ node /path/to/javascript-typescript-langserver/lib/language-server.js
DEBUG Spawning 2 workers
DEBUG Worker 1 (PID 7908) online
DEBUG Worker 2 (PID 7910) online
INFO  Listening for incoming LSP connections on 2089
INFO  Listening for incoming LSP connections on 2089
```

Here the port being used is 2089, so the `filetypes.ini` configuration should look like this:

```ini
[JavaScript]
filename_patterns = *.js
...
langserver_command = node /path/to/javascript-typescript-langserver/lib/language-server.js
langserver_language_id = javascript
langserver_port = 2089
```

Sometimes you need to tell the langserver to be `--verbose` for getting the port.
For example, `pyls` invoked with `--tcp` works like that:

```
$ pyls --tcp
(no output, Ctrl+C interrupt gives an error message)
$ pyls --tcp --verbose
2020-07-09 17:59:54,752 UTC - INFO - pyls.python_ls - Serving PythonLanguageServer on (127.0.0.1, 2087)
```

The port number is 2087, at the end of the last line, so
this is the configuration you need for using `pyls` with TCP
(but it's easier to use it with stdio as shown above):

```ini
[Python]
filename_patterns = *.py
...
langserver_command = pyls --tcp
langserver_language_id = python
langserver_port = 2087
```


## Notes

If your `filetypes.ini` contains something invalid, then Porcupine will print a
warning message to the terminal or command prompt and start normally.
To run porcupine from Windows command prompt, use `py -m porcupine`.
On other operating systems, run `python3 -m porcupine` on a terminal.
Everything printed to the terminal also goes to Porcupine's log file, even when Porcupine is not started from a terminal.
(TODO: explain where log files are)

If you want to reset all changes you have done to your `filetypes.ini`, just delete it
and restart Porcupine. It will create a new `filetypes.ini` filled with default settings.

Porcupine can often get syntax highlighting to work without any configuration in `filetypes.ini`.
In those cases, Porcupine adds ` (not from filetypes.ini)` to the filetype name shown in the statusbar.
You may still want to add some indentation settings and such to `filetypes.ini`.
