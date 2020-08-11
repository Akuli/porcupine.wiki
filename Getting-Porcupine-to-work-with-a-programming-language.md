People often ask whether Porcupine supports a programming language X.
This page lists all the things that you may want to do for using Porcupine with a programming language.

Feel free to [create an issue on GitHub](https://github.com/Akuli/porcupine/issues/new)
if you get any issues with following this guide.


## How to edit filetypes.toml

`filetypes.toml` is Porcupine's configuration file for programming language specific settings.
Click the *Edit* menu and choose *Porcupine Settings*.
Then go to the *File Types* tab and click *Edit filetypes.toml*.
You need to save your `filetypes.toml` and restart Porcupine to see the changes being applied.

Your `filetypes.toml` should contain a URL pointing to Porcupine's default `default_filetypes.toml`.
I recommend reading `default_filetypes.toml` because
it contains lots of example configurations and
every possible option is documented there.

If the programming language X is listed in `default_filetypes.toml`,
you can still override its settings in your own `filetypes.toml`.
For example, if you want C code to be indented with tabs,
you can add this to your `filetypes.toml`:

```toml
[C]
tabs2spaces = false
```

If the programming language X is not in `default_filetypes.toml`,
then copy the configuration of some other programming language Y from `default_filetypes.toml`
and modify it.
You need at least `filename_patterns` for detecting when to use the settings
and `pygments_lexer` for syntax highlighting.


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
that I use, so here's the configuration required for that (from `default_filetypes.toml`):

```toml
[Python]
langserver = {command = "pyls", language_id = "python"}
```

Set `langserver_command` to whatever command you want, specifying absolute paths as necessary.
The comments in `default_filetypes.toml` explain which values are valid for `langserver_language_id`.

Each langserver uses either stdio (also known as stdin and stdout)
or a TCP socket listening on localhost.
Some langservers have an option to choose this;
for example, `pyls --tcp` uses a TCP socket but just `pyls` uses stdio.
If it's possible to run the langserver with stdio, then I recommend doing that
because configuring it should be as easy as the `pyls` example above.

If the langserver needs to be used with a TCP socket for whatever reason, then
you need to configure Porcupine to use TCP as well.
This is done by telling Porcupine which TCP port number the langserver uses.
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

Here the port being used is 2089, so the `filetypes.toml` configuration should look like this:

```toml
[JavaScript]
langserver = {command = "node /path/to/javascript-typescript-langserver/lib/language-server.js", language_id = "javascript", port = 2089}
```

Or with somewhat more readable syntax:

```toml
[JavaScript.langserver]
command = "node /path/to/javascript-typescript-langserver/lib/language-server.js"
language_id = "javascript"
port = 2089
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

```toml
[Python]
langserver = {command = "pyls --tcp", language_id = "python", port = 2089}
```


## Debugging

If your `filetypes.toml` contains something invalid, then Porcupine will print a
warning message to the terminal or command prompt and start normally.
To run porcupine from Windows command prompt, use `py -m porcupine`.
On other operating systems, run `python3 -m porcupine` on a terminal.
Everything printed to the terminal also goes to Porcupine's log file, even when Porcupine is not started from a terminal.
(TODO: explain where log files are)

To get even more output, add `--verbose` (or `-v` for short) to the end of the Porcupine command.

If you want to reset all changes you have done to your `filetypes.toml`, just delete it
and restart Porcupine. It will create a new `filetypes.toml`.

If no section in `filetypes.toml` or `default_filetypes.toml` has `filename_patterns`
specified so that it matches a file,
then Porcupine may still be able to get syntax highlighting to work.
However, Porcupine won't syntax highlight anything
if there's a section with matching `filename_patterns` and no `pygments_lexer`.
