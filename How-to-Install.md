<img src="http://scipion.cnb.csic.es/pub/TWiki/WebHome/scipion_logo.gif" align="left" vspace="6" width="200"> <br><br>
***

<span class="twiki-macro TOC" depth="3"></span>

Basic Steps
-----------

You can install scipion anywhere, as long as you have write permissions. The easiest install location is your home directory. If you want to share Scipion among different users on the same machine, it might be more interesting to install Scipion in `/usr/local`, or an equivalent path.

### Step1: get Scipion (which now includes Xmipp) from GitHub

Go to the directory where you want to install scipion, and dowload it using git (note that some systems do not have git preinstalled):

    git clone https://github.com/biocompwebs/scipion.git
    cd scipion
    git checkout v1.0

Git will create a `scipion` directory under your current path (hence, you do not need to create it manually)

### Step2: configuration files

    cd scipion
    ./scipion config

If you have configuration files from previous installations, you may want to use this instead:

    ./scipion config --overwrite

`scipion config` might tell you it is not able to find some of the paths. In this case, you should edit `config/scipion.conf` to reflect your system's configuration. As an example, next we show an extract of `config/scipion.conf` adapted for an Ubuntu computer:

    (...)
    [BUILD]
    CC = gcc
    CXX = g++
    (...)
    MPI_LIBDIR = /usr/lib
    MPI_INCLUDE = /usr/include/mpi
    MPI_BINDIR = /usr/bin
    (...)
    JAVA_HOME = /usr/lib/jvm/java-1.7.0-openjdk-amd64
    JAVA_BINDIR = %(JAVA_HOME)s/bin
    (...)

Once `config/scipion.conf` is changed, run again `./scipion config`

To install the GPU programs, you will need to set CUDA to True in `scipion.conf`. If CUDA is installed in a non-standard location, you will need to specify where to find CUDA libraries. For this, you can use the `LINKFLAGS` variable of `scipion.conf`. For example:

    CUDA = True
    LINKFLAGS = -L/opt/CUDA/cuda-5.5/lib64

When you install scipion in a cluster with a queue system, it is also important to reflect your configuration in `config/hosts.conf`. See ScipionCluster for details.

### Step3: installation

*The installer expects to find some packages already installed in your system (names correspond to Debian/Ubuntu distros):*

`gcc g++ cmake openjdk-7-jdk libxft-dev libssl-dev libxext-dev libxml2-dev libreadline6 libquadmath0 libxslt1-dev libopenmpi-dev openmpi-bin  libxss-dev libgsl0-dev libx11-dev gfortran libfreetype6-dev`

To compile and install scipion, just run:

    ./scipion install -j 5

`-j 5` tells Scipion installer to use 5 processors (cores) for compilation. If your machine has more than 4 processors, you can increase this value.

By default, Scipion installs **opencv** and **scipy**. It is not a strong requirement, so you can skip the installation of opencv and scipy by using the `--no-opencv` and `--no-scipy` options. See ScipionBuildTimesDistribution for more details on how long each step of the installation takes.

### Step4 (optional): run tests

We recommend to run at least the *Small* and *Medium* tests mentioned in the [tests page](RunningTests).

Using Other EM Packages
-----------------------

Scipion can use the following EM software packages: Xmipp3, Relion, Spider, Eman2.1, Frealign, Ctffind, Resmap, unblur and summovie, among others. You can see the up-to-date list of available packages with this command:

    ./scipion install --help

*(the (\*) after a package name means that the package is already installed)*

To install one of the packages from the list, run the install command with the name of the package. For example, you can install Ctffind with...

    ./scipion install ctffind

As you can see, the name must be in lowercase (as it appears in the list of available packages)

By default all packages are installed in the `scipion/software/em` directory. You can change this in the configuration files, global (`config/scipion.conf`) or local (`~/.config/scipion/scipion.conf`).

You can also install multiple packages with a single install command, for example:

    ./scipion install bsoft ctffind ctffind4 eman frealign pytom relion resmap spider motioncorr simple

Note that some packages may have extra requirements (for more information about external packages, please check [how to install EM packages](PackagesInstall)). To be on the safe side, you can install the dependencies of all the extra packages:

`csh`

#### Linking to existing packages

If you want to use existing installations of your packages instead of having Scipion install them for you, just go to the `software/em` directory and create a symbolic link with the exact name of the package as Scipion expects it.

For example:

    .../scipion/software/em$ ls -l
    total 0
    lrwxrwxrwx 1 scipion scipion 48 Mar 25 15:58 bsoft -> /home/scipion/buildbot/scipion_packages/em/bsoft
    lrwxrwxrwx 1 scipion scipion 50 Mar 25 15:58 ctffind -> /home/scipion/buildbot/scipion_packages/em/ctffind
    lrwxrwxrwx 1 scipion scipion 47 Mar 25 15:58 eman -> /home/scipion/buildbot/scipion_packages/em/eman
    lrwxrwxrwx 1 scipion scipion 51 Mar 25 15:58 frealign -> /home/scipion/buildbot/scipion_packages/em/frealign
    lrwxrwxrwx 1 scipion scipion 49 Mar 25 15:58 relion -> /home/scipion/buildbot/scipion_packages/em/relion
    lrwxrwxrwx 1 scipion scipion 49 Mar 25 15:58 spider -> /home/scipion/buildbot/scipion_packages/em/spider
    lrwxrwxrwx 1 scipion scipion 48 Mar 25 15:58 xmipp -> /home/scipion/buildbot/scipion_packages/em/xmipp

Updating
--------

If you have installed Scipion using `git clone`, then updating should be easy:

    git pull
    ./scipion install -j 5

It should bring the latest changes, without installing everything that is already in place (like the external libraries and Python modules).

Notes
-----

### Developers

For developers, use this `git clone` command instead:

    git clone git@github.com:biocompwebs/scipion.git

For further information please refer to our [installation guide for developers](AddParts).

### Repository at GitHub

The Scipion repository has been recently moved from SourceForge to GitHub.

If you had a `git clone` with the previous address, please update the repository with the following command:

    git remote set-url origin https://github.com/biocompwebs/scipion.git

### Binary

To generate a "binary" version (a Scipion installation that can be moved as a whole and work in basically any machine without recompiling), add a `--binary` flag when installing from a fresh download, as in this example:

    ./scipion install --binary -j 5

In order to get the maximum libc compatibility, it is recommended to generate the binary package in a computer running an old Linux. One option is the Centos-6.5 virtual machine at einstein (`CentOS_64`). Some useful commands to manage the virtual machines:

    VBoxManage list vms
    VBoxManage list runningvms
    VBoxHeadless -startvm "CentOS_64" &
    ssh xmipp@CentOS_64
    VBoxManage controlvm CentOS_64 poweroff

There you can build & package vanilla scipion first, and then also compile all packages and tar the result as `scipion_all_packages...tgz`. Currently the "binaries" repository is in the scipion wiki (at htdocs/files/scipion/software/binary). All this is automatically done from the script `xmipp@CentOS_64:~/CNB/create_binary.sh`.

To get into the details of "binary" generation, start at scipion script, "--binary" section (and then you can proceed to `change_rpath.py`).

### Mac

Notes on the (still not working) [installation on Macs](MacInstallation).
