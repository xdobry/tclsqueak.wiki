TclSqueak has build sql based version control system (revision control).
This revision control is not file based but stores every method and object definition as
separate item.

There are some terminology problems because the TclSqueak terminology is based on revision
control that I have learned on Smalltalk IDE about 2001.
Another problem is that the build in control system stores tree structures with fixed 3 levels.

The levels are

1. Component
2. Class, Object or Procedure Group
3. Method or Procedure

### Edition

Edition is something that can be compared to revision, but it also can mean branch if it is Object or Component editions.

### Version

Version is tagged revision

Tag label is edition info but in TclSqueak every edition can have label. You do not to tag it. So it is
more like git branch description (or just branch name).

I am not full happy with this terminology.
I can image to rename some menuitems

* Rename Edition to Revision
* Rename Version to Tag (or Release)
* Rename Info to Revision Properties (Or Revision Description)

First menu items can have double naming

Other terminology

* Revision control, version control
* Branch
* Tag
* Revert
* Change
* Working Copy
* Commit
* Check out
* Trunk
* Derived Revision
* Baseline
* Label
* Tag
* Release

## Structure

Each item (method, object, class) has link to previous edition.
It can be empty the item is new.

Components and Classes have manageable version number

Components and Classes editions can be labeled with some comment

