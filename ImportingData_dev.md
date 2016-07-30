# Importing Data

## Coordinates
Scipion can import coordinates from several picking programs:
* **.box** files from EMAN1/2, Gautomatch, Gempicker
* **.json** files from EMAN2 (_info/*_info.json_ files in EMAN2 project folder)
* **.pos** files from Xmipp3 (STAR format)
* **.star** files from Relion, Gautomatch
* **.txt** files from Appion DogPicker

In GUI protocol form import can be set to auto so that Scipion will try to detect format type by file extension. You can also import simple txt files containing two columns: _X-coord Y-coord_. In that case origin (1,1) should be located at the top left corner of the micrograph with X-axis pointing right and Y-axis pointing downwards.