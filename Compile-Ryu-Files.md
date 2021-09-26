## Method 1

The easier way to compile the language is to write a program (e.g helloWorld.ryu) and save it. Then hit f1 in code (you need to have the Repo opened in code as this behaviour is added in "tasks.json") and select "sc" which stands for SanturyuCompiler. I therefore like to place my Santuryu code into ./CodeSamples, but the file location does not matter to the task. 

## Method 2

The other way is a little harder, not because of the way itself but because of how hidden this feature is nowadays. Click on the "File" tab in the upper left corner, then >preferences>KeyboardShortcuts. This will open a settings page where you can see all shortcuts. Pressing the three horizontal dots in the upper right corner of the Keyboard Shortcuts settings page, and select "Show User Keybindings". Now a list with all your custom shortcuts should pop up, or is empty if you have none. Next to the three dots you clicked on earlier are a few other Icons, click the one that resembles a page. This will open a .json resemblance of your custom shortcuts. Inside the square brackets you now should place this:

{ "key": "ctrl+alt+m", "command": "workbench.action.tasks.runTask", "args": "sc" },

Now you can compile a .ryu file just by hitting ctrl+alt+m.

