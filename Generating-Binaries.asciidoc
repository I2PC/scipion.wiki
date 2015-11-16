image::https://github.com/biocompwebs/scipion/wiki/images/scipion_logo.gif[Scipion Logo, width=250]
***

To generate a "binary" version (a Scipion installation that can be moved
as a whole and work in basically any machine without recompiling), add a
`--binary` flag when installing from a fresh download, as in this
example:

-------------------------------
./scipion install --binary -j 5
-------------------------------

In order to get the maximum libc compatibility, it is recommended to
generate the binary package in a computer running an old Linux. One
option is the Centos-6.5 virtual machine at einstein (`CentOS_64`). Some
useful commands to manage the virtual machines:

---------------------------------------
VBoxManage list vms
VBoxManage list runningvms
VBoxHeadless -startvm "CentOS_64" &
ssh xmipp@CentOS_64
VBoxManage controlvm CentOS_64 poweroff
---------------------------------------

There you can build & package vanilla scipion first, and then also
compile all packages and tar the result as `scipion_all_packages...tgz`.
Currently the "binaries" repository is in the scipion wiki (at
htdocs/files/scipion/software/binary). All this is automatically done
from the script `xmipp@CentOS_64:~/CNB/create_binary.sh`.

To get into the details of "binary" generation, start at scipion script,
"--binary" section (and then you can proceed to `change_rpath.py`).
