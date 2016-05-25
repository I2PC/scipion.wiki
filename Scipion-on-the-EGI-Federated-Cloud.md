# What is the EGI Federated Cloud

The EGI Federated Cloud is a seamless grid of academic private clouds and virtualised resources, built around open standards and focusing on the requirements of the scientific community.

More information can be found on [EGI Federated Cloud](http://www.egi.eu/infrastructure/cloud/)

# How to use the EGI Federated Cloud

To access the Federated Cloud you need:
* Own a X509 certificate.
* Be part of a supported Virtual Organization (VO).
* Install and configure OCCI client.
* Have an access endpoint: 
There are many _cloud providers_ on the Federated Cloud that give access to different VOs. In our case we can access the following:
* CESNET: [Access Endpoint](https://carach5.ics.muni.cz:11443/)
* INFN-PADOVA: [Access Endpoint](https://egi-cloud.pd.infn.it:8787/)

We normally use CESNET because operation is easier and resources are always available.

In our group we have a dedicated machine where we have installed and configured all of this using my personal X509 IrisGrid certificate and the enmr.eu VO.

Once you ssh into the machine you should create a voms proxy that will allow you to access the federated cloud resources. Just type `voms-enmr` and enter the certificate passphrase, this will create a proxy certificate myproxy-enmr.pem on the user home folder.

Below you can find the list of the most common operations and the commands used:

* Show the list of owned compute resources (Virtual Machines):
`occi --endpoint https://carach5.ics.muni.cz:11443  --auth x509 --user-cred myproxy-enmr.pem --voms --action list --resource compute`
* Show the list of owned storage resources (Block Storage):
`occi --endpoint https://carach5.ics.muni.cz:11443  --auth x509 --user-cred myproxy-enmr.pem --voms --action list --resource storage`

(Note: This command shows not only the owned Block Storage but also the disks associated with the different appliances endorsed by the VO on this particular site)

* Show the list of possible OS templates (VM images) to use to instantiate a Virtual Machine:
`occi --endpoint https://carach5.ics.muni.cz:11443  --auth x509 --user-cred myproxy-enmr.pem --voms --action list --resource os_tpl`

* Show the list of possible resource templates (flavors) to use to instantiate a Virtual Machine:
`occi --endpoint https://carach5.ics.muni.cz:11443  --auth x509 --user-cred myproxy-enmr.pem --voms --action list --resource resource_tpl`

* Describe any of the resources listed with the above commands:
`occi --endpoint https://carach5.ics.muni.cz:11443  --auth x509 --user-cred myproxy-enmr.pem --voms --action describe --resource https://carach5.ics.muni.cz:11443/storage/2631`

* Create a Block Storage of a given size (in Gbs):
`occi --endpoint https://carach5.ics.muni.cz:11443  --auth x509 --user-cred myproxy-enmr.pem --voms --action create --resource storage -t occi.storage.size='num(30)',occi.core.title='ScipionBS'`

* Instantiate a Virtual Machine using a particular VM image and hardware flavor:
`occi --endpoint https://carach5.ics.muni.cz:11443  --auth x509 --user-cred myproxy-enmr.pem --voms --action create --resource compute --attribute occi.core.title="ScipionVM" --mixin os_tpl#uuid_enmr_egi_ubuntu_server_14_04_lts_fedcloud_warg_135 resource_tpl#http://fedcloud.egi.eu/occi/compute/flavour/1.0#small --context user_data="file://$PWD/tmpfedcloud.login"`

The user_data file is a contextualization script that uses _cloud-init_ syntax and can be used to set up user accounts on the VMs, specify public keys or passwords, launch postinstallation scripts  and many other tasks.
In our dedicated machine we have a _tmpfedcloud.login_ script to create a cloudadm account and inject a public key to access it. There is also a _ctx-fedcloud.login_ that also adds user _scipion_ with a given password and launches a postinstallation script.

