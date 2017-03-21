
If activate by the user, Scipion will collect information on the usage of the different protocols and send the information to the developer's team. We collect and analyze this information to better understand the usage of the different protocols and prioritize maintenance and support. You can choose to enable or disable the collection of information at any time.

### On this page:

* [Enabling or Disabling the Collection of Information](#enabling)
* [Information Collected](#information)
* [Mechanism Used to Send Information](#mechanism)
* [Usage Statistics](#usage)

<a name="enabling"></a>
## Enabling or Disabling the Collection of Information
We understand, of course, that some people do not wish to have any information collected from them. You can enable or disable the collection of information at any time, and set other preferences.

If you wish to modify the default preference edit the file
$HOME/.config/scipion/scipion.conf and set the variable 
SCIPION_NOTIFY to True/False is you wish to activate/deactive the collection of information.


<a name="information"></a>
## Information collected

The information we collect is anonymous and cannot be used to identify you or your data. In addition to the data sent, the http header is used to guess  [the country in which Scipion has been installed](http://calm-shelf-73264.herokuapp.com/report_protocols/scipionUsage/).
If activated, Scipion will transmit just the name of the protocols used without including
the parameters. The following line is an example of the data transmitted.


> ["ProtImportVolumes", "XmippProtConvertPdb", "XmippProtCropResizeVolumes", "XmippProtConvertPdb", "ProtImportVolumes", "XmippProtCreateMask3D", "XmippProtMaskVolumes"]

If you want to know the information sent regarding a particular project you may 
check the projects Logs directory. There, you will find a file called
**data.log** with all the information sent.

<a name="mechanism"></a>
## Mechanism Used to Send Information

Scipion tries to connect once per day with one of our  webservice (at present installed 
at URL: http://calm-shelf-73264.herokuapp.com/report_protocols/) and reports all the protocols used since the last connection. The process is run in the background and will not try to reconnect if it fails.

<a name="usage"></a>
## Usage Statistics

At URL http://calm-shelf-73264.herokuapp.com/report_protocols/protocolTable/ you may see the usage statistic that has been collected since this service has been activated. Protocols at the top of this table will receive prioritized support