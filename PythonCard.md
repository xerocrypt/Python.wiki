The following can be imported:
* dialog
* model

For example:

`import PythonCard`

`from PythonCard import model`

The GUI element position, sizes and colours are defined in the associated _.rsrc.py_ source file.

Use the following to declare the GUI's background from the model class:
`class MyBackground(model.Background):`

To capture events, or make the GUI event-driven, we can use _(self, event)_, referencing an element in the _rsrc.py_ file. For example, if we have defined an element '_cmdButton_', we read a mouse click with:
`on_cmdEncrypt_mouseClick(self, event)`

[PythonCard @ SourceForge.net](http://pythoncard.sourceforge.net/)