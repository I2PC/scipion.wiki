![http://scipion.cnb.csic.es](https://github.com/I2PC/scipion/wiki/images/scipion_logo.gif)


## Installing Scipion 2.0 from sources in 3 Steps

### Step1: Download  
You can install Scipion anywhere, as long as you have write permissions.
If you want to share Scipion installation among different users
you can use `/usr/local` or a similar path. If it is only for you, you can
use your home directory as well. If you have a previous installation, we recommend starting 
this installation fresh in a new folder.

#### From GitHub

Clone Scipion repository (install **git** if not present in your system):

    git clone https://github.com/I2PC/scipion.git
    cd scipion 
    git checkout release-2.0.0

Git will create a `scipion` directory under your current path;
you do not need to create it manually.

### Step2: Dependencies

To install Scipion from source, some development libraries are required.
You can install them with (this example is for Debian/Ubuntu distros.

* For ubuntu 16:

`sudo apt-get install gcc-5 g++-5 cmake openjdk-8-jdk libxft-dev libssl-dev libxext-dev libxml2-dev libreadline6 libquadmath0 libxslt1-dev libopenmpi-dev openmpi-bin  libxss-dev libgsl0-dev libx11-dev gfortran libfreetype6-dev scons libfftw3-dev opencv-dev curl`

* For ubuntu 18:

`sudo apt-get install gcc-5 g++-5 cmake openjdk-8-jdk libxft-dev libssl-dev libxext-dev libxml2-dev libreadline6-dev libquadmath0 libxslt1-dev libopenmpi-dev openmpi-bin  libxss-dev libgsl0-dev libx11-dev gfortran libfreetype6-dev scons libfftw3-dev opencv-dev curl`

* For debian 9.7: 

`sudo apt-get install gcc-5 g++-5 cmake openjdk-8-jdk libxft-dev libssl-dev libxext-dev libxml2-dev libreadline7 libquadmath0 libxslt1-dev libopenmpi-dev openmpi-bin  libxss-dev libgsl-dev libx11-dev gfortran libfreetype6-dev scons libfftw3-dev opencv-dev curl`

* **Note 1** - gcc and g++
You might already have g++ and gcc installed, but it is important to have version 5 for compatibility with certain plugins. Apart from installing them, you'll need to set them as defaults (e.g. updating the links resulting of typing `which gcc` and `which g++` to point to `gcc-5` and `g++-5` respectively, or using update alternatives as suggested [here](https://askubuntu.com/questions/1087150/install-gcc-5-on-ubuntu-18-04) ).

* **Note 2** - CUDA recommendations:

The following table contains the current compatibility of the plugins that use CUDA with the CUDA versions. To maximize compatibility with all plugins we recommend that you install **CUDA-8.0**, but it's up to you to choose a different version depending on the plugins you'd like to use (if you'd like to install one at all!).

|   Plugins  	| CUDA-5.0 	| CUDA-6.0 	| CUDA-6.5 	| CUDA-7.0 	| CUDA-7.5 	| CUDA-8.0 	| CUDA-9.1 	| CUDA-9.2 	|
|:----------:	|:--------:	|:--------:	|:--------:	|:--------:	|:--------:	|:--------:	|:--------:	|:--------:	|
| motioncorr 	|          	|         	|         	|         	|          	|   &#9745; |     &#9745; |&#9745; |
|    gctf    	|&#9745; |&#9745; |&#9745; |&#9745;|&#9745;|&#9745; |          	|          	|
| gautomatch 	|          	|          	|          	|&#9745;|&#9745;|&#9745;|          	|          	|

### Step3: Configure and Install

**Configure**

After installing the [dependencies](#step2-dependencies), you can proceed to generate configuration files. If you had a previous Scipion installation, it is a good idea to make a copy of your current config files  `~/.config/scipion/scipion.conf` and `<your_scipion_home>/config/scipion.conf`. Now run:

    cd scipion
    ./scipion config

You will be asked to share **scipion usage only** data. Sharing [usage data](https://github.com/I2PC/scipion/wiki/Collecting-Usage-Statistics-for-Scipion) will help to make Scipion better.

This command will generate the configuration files (if not present)
and will try to automatically find configuration paths. 

If everything is OK (all green in the output) you can proceed to the next step. If there
is a problem (red colored output), you will need to edit `config/scipion.conf`
file in your preferred text editor and run `./scipion config` again.

One known change for Ubuntu 18 are the MPI paths in `<your_scipion_home>/config/scipion.conf`:
```
MPI_LIBDIR = /usr/lib/x86_64-linux-gnu/openmpi/lib
MPI_INCLUDE = /usr/lib/x86_64-linux-gnu/openmpi/include/
```

Read more about [editing the configuration file](Scipion-Configuration).

The file `config/hosts.conf` contains
some properties of the execution machine. This configuration file is particularly important for
clusters that use a Queue System. If you are installing Scipion on a cluster, you probably will want 
to check [how to configure an execution host](Host-Configuration).


**Compile**

To compile and install Scipion, just run:

    ./scipion install -j 5

`-j 5` tells the Scipion installer to use 5 processors (cores) for
compilation. You should adjust this value according to your system.

If you have problems compiling Scipion, see [Troubleshooting](https://github.com/I2PC/scipion/wiki/Troubleshooting) page.

#### Installing other EM Plugins

Scipion can use many EM plugins. It is almost **mandatory to install `scipion-em-xmipp`** (i.e. Scipion will run without it but with very limited functionality).
To list and install plugins, you can run Scipion (in your Scipion folder, run `./scipion` ) and use the [Plugin Manager](Plugin-Manager) or, alternatively, use the command line tool. 
You can see the up-to-date list of available packages with this command:

    ./scipion installp --help

To install one of the packages from the list (by default, all packages are installed in `software/em`), run the install command with the name of the package. For example, to install xmipp:

    ./scipion installp -p scipion-em-xmipp -j 5

You can also install multiple packages with a single install command:

    ./scipion installp -p scipion-em-xmipp -j 5 -p scipion-em-relion -j 5 -p scipion-em-grigoriefflab

**Note**: some EM packages may have extra requirements that need to 
be installed or that you can use existing EM packages installations. 

#### Cleaning up

After Scipion is installed and properly working (see how to run tests in the next section) one could clean some temporary files to free some disk space after installation. 

Remove the files under `software/tmp` folder:

    rm -rf sofware/tmp/*

The downloaded .tgz files of the EM packages can also be removed:

    rm -rf sofware/em/*.tgz

### Next Steps
* Test your installation by running at least the _Small_ and _Medium_ tests mentioned in
[running tests page](Running-Tests).
* Complete some of the [Scipion Tutorials](User-Documentation#Tutorials).
