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
