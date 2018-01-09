## Creating AWS instance for course

* Login to [AWS console](https://aws.amazon.com/) with your user (i2pc-training-x)
* Go to EC2 services
* Select AMIs on the left side menu
* Select i2pc-training-cloud and click on _Launch_
* Choose instance type p2.xlarge (GPU).
* Click ‘Next: Configure instance details’ and leave everything by default.
* Click ‘Next: Add Storage’ and leave disk size 50 GB.
* Click ‘Next: Add tags’ and specify the following tags:

![AWS console - Add tags](https://github.com/I2PC/scipion/wiki/images/cloud/aws-i2pc-training-tags.png)

UserName must be your aws user (i2pc-training-x) and set i2pc-training-cloud-x as Name.

* Click ‘Next: Configure Security group’ and select the one named ‘ScipionSG’.

![AWS console - Security Groups](https://github.com/I2PC/scipion/wiki/images/cloud/aws-i2pc-training-sg.png)

* Click on ‘Review and launch’ and press ‘Launch’.
A pop-up window will appear to select or create a security key pair. Choose to select an existing one (i2pc-training).

![AWS console - Key pairs](https://github.com/I2PC/scipion/wiki/images/cloud/AWS%20console%20-%20Key%20pairs.png)

* Click on ‘Launch Instances’ and click on ‘Go to your instance’ and wait until the instance has been initialized (Status Checks)

Instances are by default created with a dynamic IP address. This means that when the instance is restarted the IP changes. AWS allows to create ‘Elastic IPs’ that are fix IPs that can be assigned to an instance. In order to do this we will:
* Go to Elastic IPs on the left side menu
* Click on 'Allocate New Address' button
* Once the new address is created select it and click on 'Associate'
## **(FINISH THIS)**

## Managing training instances
Each user is allowed only to manage (start, stop and reboot) its training instances (tagged with UserName). The steps are:
* Login to [AWS console](https://aws.amazon.com/) 
* Go to EC2 services
* Select Instances on the left side menu
* Select the instance and either click on ‘Actions’ or Right-click on the instance and select Instance State and the action required.

![AWS console - manage training instances](https://github.com/I2PC/scipion/wiki/images/cloud/AWS%20console%20-%20manage%20training%20instances.png)

## Accessing training instances
Once instances are up and running they can be accessed through the browser at https://PUB_IP/vnc.html (user scipion and password give to you :)

The first time you access the URL you will be warned that connection is not secure and will have to add a security exception. 

This is how Desktop on the new machine will look like:

![noVNC - desktop](https://github.com/I2PC/scipion/wiki/images/cloud/noVNC-desktop.png)

To disconnect from the session click on the little arrow that appears on the left (see menu below) and click on the last option:

![noVNC - disconnect](https://github.com/I2PC/scipion/wiki/images/cloud/noVNC-menu.png)

To resize screen clicks on the Settings icon:

![noVNC - resize](https://github.com/I2PC/scipion/wiki/images/cloud/noVNC-resize.png)

## **REVIEW THIS**

There is a shortcut for Scipion on the desktop.

The following software is installed on the machine:

* Ubuntu 16
* Scipion on /usr/local/scipion (git installation branch master but moving to other branches is possible)
* EM Packages:
  * Bsoft 1.9.0
  * Ctffind4 4.1.5
  * Eman 2.12
  * Frealing 9.07
  * Motioncor2 16.10.19
  * Motioncorr 2.1
  * Relion 1.4 and 2.0
  * resmap   1.1.5s2
  * Spider 21.13
  * Summovie 1.0.2
  * chimera

* Nvidia driver version 384
* CUDA 7.5 and 8.0 (default cuda links to 7.5).
* TurboVNC 2.1.1 on 
* VirtualGL 2.5.2
* noVNC

The ExtendedBetagal finished project can be found under Scipion projects while project raw data is located at /data/relion13_tutorial.