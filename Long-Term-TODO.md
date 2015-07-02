# Reorganize Menus

* Import / Export Menu

# Make more Eclipse Like

## Add Tool bars

* Add Toolbar to (Script Editor) 
  * Choose Interpreter (Create New One)
* In Class View On Class (if unit class - run unit test) if browser open it.


# Internal Improvements

* Show more visual hints for method (overwritten, last changed, with comment, public/private, author)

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

# Improve performance of Syntax Checker

* Use C-Coded parser (there are 2 interesting projects for it)
  * https://github.com/noyesno/parsetcl - use TclOO but probably very basic (no build and config)
  * tclpro parser https://github.com/noyesno/TclPro/tree/master/tclparser - is 10-12 years old probably does not support newer syntax. It uses byte indexes for performance. Tcl C-API has parsing command that are both used by the extension.