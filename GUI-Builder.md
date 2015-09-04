## Main Idea ##

Similar to NetBeans GUI Builder from usage and feeling.
All action can be done only by using mouse. Flexible (no absolute) layout should be supported out of the box.
No knowledge about geometry manager is needed for simple tasks.

All elements has predefined default (anchor, expand) for size and mouse actions.
Some values (anchor, expand) are also taken from neighbors elements.

All target actions are shown as additional hints on gui while dragging.
Similar to Eclipse panel moving.

Actions depends on starting point and target point

Start point

* Resize
* Anchor
* Fill
* Moving

Target point

* Place in container
* Place in grid
* Place in packer (side)

For grid add also table function

* add column
* add row
* remove row
* select cells
* merge, split cells

## Window Elements

* Widget Tree
* GUI Window
* Properties Window
* Buttons for quick adopting (anchor, expand)

## Storage ##

* GUI is stored as tk code. Restoring is done by parsing code
* Limited manual code adaptations should be recognized. So also fixed manual and gui design should be possible

## Design ##

* Real TK widget are used
* All widget are placed in container for showing (selection, actions)
* Fix absolute widgets are used to shown help lines (can canvas be used for it). Mixing canvas and frames?

## Another research

* Look at popular html design tools (table function should be similar to grid)
* Is sync code and gui processing possible?

## Reuse existing Tcl GUI Builder

There is GUIB developed after SpeTcl available on http://sourceforge.net/p/spectcl/code/HEAD/tree/trunk/
unfortunately last development with 8.4 (2011) does not run out of the box on 8.6 (and 8.5)
Probably because of problems with BWidget version.

* SpecTcl is to old (pre 8 code)
* GUIB uses BWidget (additional dependency) which makes problems. Probably BWidget was chooses because Drag and Drop support.

SpecTcl/GUIB uses grid widget and are quite near on expected functionality. Perhaps could be improved later.
GUIB uses own project format and can generate tk code.
It can not recreate from tcl/tk code.
The special format can be save as method body.
It supports also BWidget. One need to check what changes was made in BWidget and what was the BWidget version used by GUIB developing.
The GUIB seems to be single window application. So probably it will be not possible to open multiple windows as in tclsqueak.

How integrate GUIB to tclsquak? Is it external package. Or import all code into tclsqueak structure.
So it whould be tclsqueak component.
Can embedded interpreter be used?
The fork on GUIB is needed or just update in original svn (I would need access to it)