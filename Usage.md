Welcome to the TReq wiki!

# Commands
TReq is heavily inspired in Vim, each key execute a command. However, a essential concept in TReq is the fact each KEY trigger a ACTION and each Action execute differently based on your current state.

For example, if you press TAB, it triggers the `SWITCH` action. In Body section it change between Header and Body view, but in Url section it change the method used in request.

You can see all the Action and Commands they execute in Help Screen, clicking `?` in TReq.

# Usage

TReq follows the [Unix philosophy](https://en.wikipedia.org/wiki/Unix_philosophy). It seeks to be great in one purpose: make HTTP requests given some datas and returning the response. As a result, it delegated the task of editing the body and headers to your text editor.

We encourage you to use a terminal editor like vim, emacs or nano, but it's possible to use a graphical one. Like VSCode, Atom or Sublime Text.

TReq knows the Text Editor to use by `EDITOR` [env variable](https://www.geeksforgeeks.org/environment-variables-in-linux-unix/). Whenever you run the EDIT command or anything to open the Text Editor TReq will execute the command `$EDITOR /tmp/some_tmp_file.json`. 

If the EDITOR environment variable is `code`, the command c`ode /tmp/some_tmp_file.json` is executed, and if it is `nvim`, the command `nvim /tmp/some_tmp_file.json` is executed.

It is critical to understand that TReq executes the command and waits for it to complete.When this happens, TReq gets the content of the file. This enables TReq to use terminal editors in the same session. 

# Using Graphical Editor
If you want to use a graphic editor, you must run the command without blocking. When the command `$EDITOR some_file.json` is executed in terminal `$EDITOR some_file.json`, the command does not have to wait for the app to close.This is already the default for VS Code for example.

When you open the file with TReq you'll only need to execute the `RELOAD` action after making changes and save the file to save. It's going to pull the content of the file you used to edit and load it in TReq.
