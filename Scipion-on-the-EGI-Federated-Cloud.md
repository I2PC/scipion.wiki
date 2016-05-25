# What is the EGI Federated Cloud

The EGI Federated Cloud is a seamless grid of academic private clouds and virtualised resources, built around open standards and focusing on the requirements of the scientific community.

More information can be found on [EGI Federated Cloud](http://www.egi.eu/infrastructure/cloud/)

# How to use the EGI Federated Cloud

To access the Federated Cloud you need:
* Own a X509 certificate.
* Be part of a supported Virtual Organization.
* Install and configure OCCI client.
* Have an access endpoint: 
There are many _cloud providers_ on the Federated Cloud that give access to different Virtual Organizations. In our case we can access the following:
* CESNET: [Access Endpoint](https://carach5.ics.muni.cz:11443/)
* INFN-PADOVA: [Access Endpoint](https://egi-cloud.pd.infn.it:8787/)
We normally use CESNET because operation is easier and resources are always available.

In our group we have a dedicated machine where we have installed and configured all of this using my personal X509 IrisGrid certificate and the enmr.eu Virtual Organization.
Once you ssh into the machine you should create a voms proxy that will allow you to access the federated cloud resources. Just type `voms-enmr` and enter the certificate passphrase, this will create a proxy certificate myproxy-enmr.pem on the user home folder.

Below you can find the list of the most common operations and the commands used:

* Show the list of owned compute resources (Virtual Machines):
`occi --endpoint https://carach5.ics.muni.cz:11443  --auth x509 --user-cred myproxy-enmr.pem --voms --action list --resource compute`
* Show the list of owned storage resources (Block Storage):
`occi --endpoint https://carach5.ics.muni.cz:11443  --auth x509 --user-cred myproxy-enmr.pem --voms --action list --resource storage`

