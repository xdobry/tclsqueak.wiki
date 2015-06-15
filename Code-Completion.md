## Implemented

* local variables (already used and also from set, ..., check also another)
* parameter
* procs
* class names
* class methods [Class ....]
* local method (by my ... oder [self] ....)
* (check) global variables (:: notation)
* build-in procs
 * sub commands
 * options

## Open

* namespaces
* instance variables (by my instvar, my variable)
* class defined variables by TclOO
* code completion based on syntax checker
 * variable referenced object (method completion)
 * result based object [...] method
 * nested objects

## Design

* Separate code completion logic from editor
* Prepare separate code completion modules that depends on IntroProxy instance

