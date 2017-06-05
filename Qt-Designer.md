The following are required:
* Qt Designer
* python-qt4
* pyuic4


## Creating the Interface
Qt Designer appears similar to the Windows Forms designer in Visual Studio, and the concept's roughly the same - there are form elements, and a Signal/Slot editor that seem to provide the handlers for the form objects.
To demonstrate an event-driven Python application, we can create a form with just a _Close_ button and _Quit_ option in the toolbar.
After setting out the form and elements, it's a good idea to rename everything in the Property Editor, as this makes coding easier. For example, _frmMain_ for the form, _cmdClose_ for a Close button and _menuQuit_ for a Quit menu option.

When the application interface layout is created, it's saved as a _.ui_ file. This is a variant of XML that defines the interface appearance, element positions, names and layouts. From this, _pyuic4_ will generate a Python script:

`$pyuic4 -x myFirstForm.ui -o myform.py`

The '_-x_' option creates the output as an executable file, and running _myform.py_ gives us a Qt application.


## Coding the Events and Event Handlers
The generated _.py_ file has a class that contains methods for each form element. Although it's possible to add events and handlers here, they'd need to be added each time the form's modified in Qt Designer. Instead, we can create another script (e.g. _main.py_) to contain the application logic, referencing the elements class in the forms script.

Typically we'd place the events and event handlers in separate functions, with the events calling event handler functions.