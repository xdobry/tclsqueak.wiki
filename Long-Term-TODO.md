# Reorganize Menus

* Import / Export Menu

# Make more Eclipse Like

## Add Tool bars

* New 
* Safe
* Next/Pref Last Edited
* Search

## Singe Main Window based on Component Browser

* Add Tabs (like browser). Do not create new tab on each display (only if code was changed)
* Display Search Result directly in Component Browser (Right from Code)
* Hierarchy Browser (?)

# Internal Improvements
* Object browser. display variable content as dict and list (based on array browser)
* Workspaces should behave like small text editor (adapt menu names) and display file name in title. If file is present show also if the file is modified and need change 

# Expected Functionality

* Import from Source (Need to import every Project in source)
* Export to Exe (use tclkit)
* Integrated Help (Tcl, Tk, XOTcl). Idee: Use tcl wiki but on sqlite. 
* Coding support
  ** correct errors
  ** better auto completion (tk windows options and values)
  ** tip display with help functionality
* Show better the {} [] "" Errors and suggest corrections
* Safe IDE state (opened windows, loaded components) and reload on start, always open component browser
* show puts output in transcript but mark them in different color (if console is not available). Add it as configuration

# Beginner Functionality

* Tutorial (see Pharo like)
* Create simple Visual Template (gui application, with predefined running code)

# Advanced Functionality

* Support of ITcl
* Support of tcl test framework (Test Like Method, Class is test Suite)
* Support of next scripting framework
* Support git repository (import, export, sync), check in, update, pull, push