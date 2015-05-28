# Needed Functionality

## Checking nested named objects

for XOTcl

     Class B
     B instproc foo {} {}
     Class create A
     A instproc createObject {} {
        B create [self]::b
    }
    A instproc useObject {} {
       [self]::b foo
       my b foo
    }

The same for TclOO

    oo::class create B
    oo::define B method foo {} {}
    oo::class create A
    oo::define A method createObject {} {
         B create b
    }
    oo::define A method useObject {} {
         b foo
    }