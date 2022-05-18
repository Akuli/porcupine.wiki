People often ask whether Porcupine supports a programming language X.
This page lists all the things that you may want to do for using Porcupine with a programming language.

Feel free to [create an issue on GitHub](https://github.com/Akuli/porcupine/issues/new)
if you get any issues with following this guide.


## How to edit filetypes.toml

`filetypes.toml` is Porcupine's configuration file for programming language specific settings.
You can find it in the *Config Files* section of the *Settings* menu at top.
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
For example, running `pyls` on the terminal starts the
[Python language server](https://github.com/palantir/python-language-server)
that Porcupine uses by default with Python.
Running `pyls --verbose` does the same, but also prints some information about what's happening.
Here's the configuration required for that:

```toml
[Python.langserver]
command = "pyls"
language_id = "python"
```

Set `command` to whatever command you want, specifying absolute paths as necessary.
The comments in `default_filetypes.toml` explain which values are valid for `language_id`.

For `pyls` specifically, the actual configuration in `filetypes.toml` is more complicated, but you don't need to care about that.

Most langservers use stdin and stdout to communicate with the editor.
Some langservers instead use a TCP socket listening on localhost.
For example, `pyls --tcp` uses a TCP socket but just `pyls` uses stdin and stdout.
**Porcupine does not support connecting to a langserver with TCP**,
because it would be more work to configure and leads to a subtle bug.
In fact, Porcupine used to support connecting with TCP, but nobody used that feature.
If you need to use a langserver that only supports TCP for some reason, please create an issue.


## Debugging

If your `filetypes.toml` contains something invalid, then Porcupine will print a
warning message to the terminal or command prompt and start normally.
But to see those messages, you will need to run Porcupine from a command prompt or terminal.

If you are not using Windows, or you did a development install on Windows,
you probably run Porcupine from the terminal every time.
If you are using Windows and you installed Porcupine by downloading an installer from the releases page,
running Porcupine from a terminal might be a bit tricky,
and you should just ask me to help by creating an issue.

To get even more output, add `--verbose-logger=porcupine.plugins.langserver`
to the end of the Porcupine command.

Everything printed to the terminal also goes to Porcupine's log file,
even when Porcupine is not started from a terminal.
(TODO: explain where log files are)

If you want to reset all changes you have done to your `filetypes.toml`, just delete it
and restart Porcupine. It will create a new `filetypes.toml`.

If no section in `filetypes.toml` or `default_filetypes.toml` has `filename_patterns`
specified so that it matches a file,
then Porcupine may still be able to get syntax highlighting to work.
However, Porcupine won't syntax highlight anything
if there's a section with matching `filename_patterns` and no `pygments_lexer`.
