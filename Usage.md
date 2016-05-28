It is fairly easy to use the script.

When no arguments are passed, the script will print this line

`Usage: ./ipsw.sh <restore ipsw> <dualboot ipsw>`

_restore ipsw_

is the ipsw that will later be the ipsw for the restore, which means that the patched file will be packed in this ipsw.

_dualboot ipsw_

is the ipsw that will be the ipsw from which the original files (LLB, iBoot, dtree) are taken and then patched. Nothing else is taken from this file and it will not be modified in any way.

There are currently no other arguments. Soon other may be added.