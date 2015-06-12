# Reorganize Menus

* Import / Export Menu

# Make more Eclipse Like

## Add Tool bars

*  (**Done**) New (Component, Class, Method, Script Editor, TkWindow, XOTcl Unit Test)
*  (**Done**) Save
* ? Save All
* (**Done**) Next/Prev Last Edited
* (**Done**) Search
* (**Done**) Add Toolbar to (Script Editor) 
  * Check
  * Open
  * Save
  * Choose Interpreter (Create New One)
* In Class View On Class (if unit class - run unit test) if browser open it.

## Singe Main Window based on Component Browser

* (**Done**) Add Tabs (like browser). Do not create new tab on each display (only if code was changed)
* (**Done**) Display Search Result directly in Component Browser (Right from Code)
* (**Done**) Hierarchy Browser (?) Follow eclipse convention (Subtype Hierarchy, Supertype Hierarchy) - display change button
* (**Done**) Display Search Result and Hierarchy in notebook

# Internal Improvements

*  (**Done**) Object browser. display variable content as dict and list (based on array browser)
*  (**Done**) Workspaces should behave like small text editor (adapt menu names) and display file name in title. If file is present show also if the file is modified and need change. It is so but there is also Result Browser. Rename Workspace to "Script Editor".
*  (**Done**) The separated comment window is almost not used (only comment probably never). Butter to show comment as tcl comment (lines with #). But still save them in separate field. Also there is no indication in method view if the method has comment or not. Small problems by editing (what was changed, comment, body or both)
* Show more visual hints for method (overwritten, last changed, with comment, public/private, author)
*  (**Done**) Refresh Button (for object browser)

# Improve version control ui (dialogs)

* show information in tree view as table with columns for date, author and versioned status
* add caption label about introspected object
* rename functions to much git or svn naming (tag, revision, branch ....) [[TclSqueak build in revision control]]
* "info" is more edition note or edition properties
* split labeling of edition and version numbers (do not use the brackets)

# Expected Functionality

* Import from Source (Need to import every Project in source)
* Export to Exe (use tclkit)
* Integrated Help (Tcl, Tk, XOTcl). Idee: Use tcl wiki but on sqlite. 
* Coding support
  ** correct errors
  ** better auto completion (tk windows options and values)
  ** tip display with help functionality
* (**Done**) Show better the {} [] "" Errors and suggest corrections
* (**Done**) Save IDE state (opened windows, loaded components) and reload on start, always open component browser
* show puts output in transcript but mark them in different color (if console is not available). Add it as configuration
* Support for private methods (TclOO), catagory (make private, public), show in view (as color or column)

# Beginner Functionality

* Tutorial (see Pharo like)
* Create simple Visual Template (gui application, with predefined running code)

# Advanced Functionality

* Support of ITcl
* Support of tcl test framework (Test Like Method, Class is test Suite)
* Support of next scripting framework
* Support git repository (import, export, sync), check in, update, pull, push