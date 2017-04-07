The curse API is provided as one of the core Python modules, and rendering a GUI doesn't require the maintenance of multiple resource files or the coding of logic as GUI element handlers. Overall it's a more portable and lightweight alternative to using PythonCard.

The following lines imports the curses API and initialises the main UI are:

`import curses`

`myscreen = curses.initscr()`
			
Next, we might set the UI border and position for a UI element:

`myscreen.border(0);`

`myscreen.addstr(5,5, "Hello World")`

`input = myscreen.getstr(12, 20, 50)`

`myscreen.refresh()`

`curses.endwin()`

[IBM developerWorks: Curses programming](https://www.ibm.com/developerworks/library/l-python6/)