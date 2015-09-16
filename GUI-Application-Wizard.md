The wizard should work similar as inializr functionality of spring boot or bootstap customize.
Wizard's Functionality: Create component with predefined runnable gui component/window ready for destribution
and usable as template for adaptations and extensions.
Enable customization.

## Parameters configuration.

- component name (predefined not existing name)
- class name
- package name
- window title
- oo extension (TclOO or XOTcl, TclOO preferred)
- check boxes
 - add menu
 - add buttons
 - add text widget
 - add file dialog (open and save dialog)
 - pop up menu
- ideas for later
 - add sqlite connection
 - add xml processing (tdom)

## Creating Application skeleton with some code

- file processing (open dialog, read file)
- file transforming
- file displaying
- graphical with canvas
- sql access (sqlite)
- automation (run external programs)
- text editor (converter)
- http client (rest)

## Additional requirements

- the generated code should be readable, commented, structured and clean as hand-written
- the code should enforce clean object oriented coding
- the build in start up should create the window as top window (if the component is started stand-alone or as additional window)
- no additional dependencies to another component (the dependency to IDEBase is valuable but also problematic because of license problems and more complicated to analyze). Also no oo-wrapper for tk should be used.
- the generated code should include only bsd-like licensed code
- all not defined hooks/callback methods should open an method editor if lunched in TclSqueak (debugger is also possible)
- create main method for startup, deployment (tclkit)
- the wizard is programmed as extension and only loaded if required

## further plans

The generated code should be prepared for possible gui builder.
Later the gui builder (editor) should be able to read and modify code.
But the code should be defined as pure tk (possible only limited syntax) in defined fix method.