# Basic Usage
TReq is heavily inspired in Vim, each key execute a command. However, a essential concept in TReq is the fact each KEY trigger a ACTION and each Action execute a command based on your current state.

For example, if you press TAB, it triggers the `SWITCH` action. In Body section it change between Header and Body view, but in Url section it change the method used in request.

You can see all the Action and Commands they execute in Help Screen, clicking `?` in TReq.

# Actions and commands

Key | Action
---|---
<kbd>RIGHT</kbd>/<kbd>l</kbd> | Right
<kbd>UP</kbd>/<kbd>k</kbd> | Up
<kbd>DOWN</kbd>/<kbd>j</kbd> | Down
<kbd>LEFT</kbd>/<kbd>h</kbd> | Left
<kbd>?</kbd> | Help
<kbd>Enter</kbd> | Submit
<kbd>Tab</kbd> | Switch
<kbd>q</kbd> | Quit
<kbd>n</kbd> | New
<kbd>s</kbd> | Save

State | Action | Command
---|---|---
Default |Help |Open help screen
Default |Submit |Make Request
Default |Quit |Quit TReq
Default |Save |Save opened Request
Tab List |Edit |Edit title current tab
Tab List |Switch |Change current tab
Tab List |New |Create a empty request
URL |Switch |Change **METHOD**
URL |Edit |Edit **URL**
URL |New |Create a empty request
Request Body/Header |Edit |Open EDITOR to edit content
Request Body/Header |Switch |Switch between Body/Header
Response Body/Header |Edit |Open EDITOR to view content
Response Body/Header |Switch |Switch between Body/Header


There is also importants additional commands. Those maps triggers actions to only run those commands globally. 
Therefore, you can say those keymaps trigger those commands directly.

Key | Command
--- | ---
<kbd>r</kbd> | Reload content of file used to edit body.
<kbd>g</kbd> <kbd>v</kbd>| Open view to edit **VARIABLES**
<kbd>g</kbd> <kbd>g</kbd>| Go to Tab List Section
<kbd>g</kbd> <kbd>t</kbd>| Go to next tab
<kbd>g</kbd> <kbd>T</kbd>| Go to previous tab
<kbd>g</kbd> <kbd>l</kbd>| Resize layout to **GROW** response view
<kbd>g</kbd> <kbd>h</kbd>| Resize layout to **GROW** request view

# Input Modes


## Normal mode
Each key trigger a action which trigger a command. 
Only to navigate throght content of some doc, help screen for example. 

## Insert mode
Normally when you trigger `Edit` action in Normal mode. A pop-up is open to insert some text. <kbd>Enter</kbd> submit what you typed, <kbd>ESC</kbd> close and cancel the edition.

## Doc mode
Only to navigate throght content of some doc, help screen for example. Only triggered actions are `Up` and `Down`, <kbd>ESC</kbd> and <kbd>q</kbd> quit.


# Details...

- [Normal Mode Actions](https://github.com/talis-fb/TReq/blob/develop/src/input/keymaps/normal_mode.rs)
- [Insert Mode Actions](https://github.com/talis-fb/TReq/blob/develop/src/input/keymaps/input_mode.rs)
- [Doc Mode Actions](https://github.com/talis-fb/TReq/blob/develop/src/input/keymaps/docs_mode.rs)
- [What actions runs on each state](https://github.com/talis-fb/TReq/tree/develop/src/base/states/states)

# Edit body
To edit simple text like Urls, names of tabs or variables values TReq uses a built-in editor.
However, to edit the BODY of requests is required use external text editor.

See how here: [How to set up EDITOR used to edit request content](Editor)
