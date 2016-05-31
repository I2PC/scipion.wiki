## What is the EGI Federated Cloud

The EGI Federated Cloud is a seamless grid of academic private clouds and virtualised resources, built around open standards and focusing on the requirements of the scientific community.

More information can be found on [EGI Federated Cloud](http://www.egi.eu/infrastructure/cloud/)

## How to use the EGI Federated Cloud

To access the Federated Cloud you need to:
* Own a X509 certificate  
To request a new one from [IRISgrid](https://pki.irisgrid.es/rat26/new/csr.php?eet=usr)
* Be part of a supported Virtual Organization (VO)  
In our case we belong to enmr.eu. To request access [here](https://voms2.cnaf.infn.it:8443/voms/enmr.eu/)
* Install and configure [OCCI client](https://wiki.egi.eu/wiki/HOWTO11)
* Choose an access endpoint:  
  There are many _cloud providers_ on the Federated Cloud that give access to different VOs. In our case we can    access the following:
  * CESNET: [Access Endpoint](https://carach5.ics.muni.cz:11443/)
  * INFN-PADOVA: [Access Endpoint](https://egi-cloud.pd.infn.it:8787/)  
  We normally use CESNET because operation is easier and resources are always available.

In our group we have a dedicated machine where we have installed and configured all of this using a personal X509 IrisGrid certificate and the enmr.eu VO.  
Once you ssh into the machine you should create a voms proxy that will allow you to access the federated cloud resources. Just type`voms-enmr` (alias) and enter the certificate passphrase, this will create a proxy certificate myproxy-enmr.pem on the user home folder.

Below you can find the list of the most common operations and the commands used:

* Show the list of owned compute resources (Virtual Machines)  
`occi --endpoint https://carach5.ics.muni.cz:11443  --auth x509 --user-cred myproxy-enmr.pem --voms --action list --resource compute`

* Show the list of owned storage resources (Block Storage)  
`occi --endpoint https://carach5.ics.muni.cz:11443  --auth x509 --user-cred myproxy-enmr.pem --voms --action list --resource storage`  
This command shows not only the owned Block Storage but also the disks associated with the different VM images endorsed by the VO on this particular site.

* Show the list of possible OS templates (VM images) to use to instantiate a Virtual Machine (VM)  
`occi --endpoint https://carach5.ics.muni.cz:11443  --auth x509 --user-cred myproxy-enmr.pem --voms --action list --resource os_tpl`

* Show the list of possible resource templates (flavors) to use to instantiate a VM  
`occi --endpoint https://carach5.ics.muni.cz:11443  --auth x509 --user-cred myproxy-enmr.pem --voms --action list --resource resource_tpl`

* Describe any of the resources listed with the above commands  
`occi --endpoint https://carach5.ics.muni.cz:11443  --auth x509 --user-cred myproxy-enmr.pem --voms --action describe --resource https://carach5.ics.muni.cz:11443/storage/2631`

* Create a Block Storage (BS) of a given size (in Gbs)  
`occi --endpoint https://carach5.ics.muni.cz:11443  --auth x509 --user-cred myproxy-enmr.pem --voms --action create --resource storage -t occi.storage.size='num(30)',occi.core.title='ScipionBS'`

* Instantiate a VM using a particular VM image and hardware flavor  
`occi --endpoint https://carach5.ics.muni.cz:11443  --auth x509 --user-cred myproxy-enmr.pem --voms --action create --resource compute --attribute occi.core.title="ScipionVM" --mixin os_tpl#uuid_enmr_egi_ubuntu_server_14_04_lts_fedcloud_warg_135 --mixin resource_tpl#http://fedcloud.egi.eu/occi/compute/flavour/1.0#small --context user_data="file://$PWD/tmpfedcloud.login"`  

The user_data file is a contextualization script that follows _cloud-init_ syntax and can be used to set up user accounts on the VMs, specify public keys or passwords, launch postinstallation scripts  and many other tasks.
In our dedicated machine we have a _tmpfedcloud.login_ script to create a cloudadm account and inject a public key to access it. There is also a _ctx-fedcloud.login_ that also adds user _scipion_ with a given password and launches a postinstallation script.

* Attach an existing BS to an existing VM  
`occi --endpoint https://carach5.ics.muni.cz:11443  --auth x509 --user-cred myproxy-enmr.pem --voms --action link --resource https://carach5.ics.muni.cz:11443/compute/70594 -j /storage/2861`

* Detach a BS from a VM  
`occi --endpoint https://carach5.ics.muni.cz:11443  --auth x509 --user-cred myproxy-enmr.pem --voms --action unlink --resource /link/storagelink/compute_66567_disk_2`  
The storage link can be found describing the VM.

* Show the list of available networks  
`occi --endpoint https://carach5.ics.muni.cz:11443  --auth x509 --user-cred myproxy-enmr.pem --voms --action list --resource network`

* Attach a VM to a given network  
Sites such as CESNET always attach new VMs to the public network hence providing a public IP address (if available) while others as INFN do not automatically do so. Besides you might want to add a VM to a private network.  
`occi --endpoint https://carach5.ics.muni.cz:11443  --auth x509 --user-cred myproxy-enmr.pem --voms --action link --resource https://carach5.ics.muni.cz:11443/compute/70594 -j /network/24`

* Detach a VM from a given network  
`occi --endpoint https://carach5.ics.muni.cz:11443  --auth x509 --user-cred myproxy-enmr.pem --voms --action unlink --resource /link/networkinterface/compute_70541_nic_0`  
The network link can be found describing the VM.

* Access a VM  
`ssh -i tmpfedcloud cloudadm@147.228.242.55`  
The VM images that we use are configured to not allow password access but this can modified touching the proper configuration files.

* Start, stop or reboot a VM  
`occi --endpoint https://carach5.ics.muni.cz:11443  --auth x509 --user-cred myproxy-enmr.pem --voms --action trigger --resource https://carach5.ics.muni.cz:11443/compute/68207 --trigger-action http://schemas.ogf.org/occi/infrastructure/compute/action#stop`  
Possible actions to be triggered on a VM can be found describing the VM.

* Delete a VM  
`occi --endpoint https://carach5.ics.muni.cz:11443  --auth x509 --user-cred myproxy-enmr.pem --voms --action delete --resource https://carach5.ics.muni.cz:11443/compute/68207`

When deleting a VM any block storage linked to it will remain and can be either deleted or attached to other VM.

## What we currently have on the EGI Federated Cloud

|                   Description                  	| Cloud site 	|           OCCI ID           	|                          IP                         	| CPUs 	| RAM (Gb) 	|     Disk    	|      External Storage      	|                OS               	| Software installed           	| Accounts                     	| In use by...                      	|
|:----------------------------------------------:	|:----------:	|:---------------------------:	|:---------------------------------------------------:	|:----:	|:--------:	|:-----------:	|:--------------------------:	|:-------------------------------:	|------------------------------	|------------------------------	|-----------------------------------	|
|    Scipion HPC installation MoBrain project    	|   CESNET   	| #67002 #67004 #67080 #67081 	| 147.228.242.43:10.4.2.2  10.4.2.4 10.4.2.5 10.4.2.6 	|  32  	|    128   	| 7.6 Gb / VM 	|  2 Tb en /scipionSD(#1944) 	| Ubuntu 14.04.4 LTS, Trusty Tahr 	| scipion (varios) x2go + xfce 	| cloudadm & scipion & roberto 	| Roberto & Mosen                   	|
| Scipion Web Tools installation MoBrain project 	|   CESNET   	|            #65026           	|                    147.228.242.55                   	|   4  	|    16    	|    7.6 Gb   	| 512 Gb en /services(#1947) 	| Ubuntu 14.04.4 LTS, Trusty Tahr 	| SWT en /services             	| cloudadm & scipionweb        	| Pablo                             	|
|          Scipion Image MoBrain project         	|   CESNET   	|            #70541           	|                   147.228.242.175                   	|   2  	|     8    	|    7.6 Gb   	|  100 Gb sin montar(#2802)  	| Ubuntu 14.04.4 LTS, Trusty Tahr 	|                              	| cloudadm & scipion           	| Laura & Jesus to create EGI image 	|