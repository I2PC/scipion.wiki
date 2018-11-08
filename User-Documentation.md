<img src="https://github.com/I2PC/scipion/wiki/images/scipion_logo.gif" align="left" vspace="6" width="250"> <br><br>
***

Table of Contents:
* [Tutorials](#tutorials)
* [Graphical interface manuals](#graphical-interface-manuals) 
* [Processing How To's](#processing-how-tos)
* [Presentations](#presentations) 

### Tutorials
***

**Introduction to Scipion**:  <img src="https://github.com/I2PC/scipion/wiki/images/12.VolumeChimera.png" alt="12.VolumeChimera.png" height="96" align="right"> This tutorial provides a quick introduction to processing with Scipion. It is designed to take a short time while illustrating the main concepts. The tutorial uses 3 micrographs from the Grigorieff [BPV dataset](http://grigoriefflab.janelia.org/papillomavirus). A final virus 3D map is obtained.  
*Guide*: [scipion\_tutorial\_intro.pdf](https://github.com/I2PC/scipion/wiki/tutorials/scipion_tutorial_intro.pdf)

***

**Initial model estimation** <img src="https://github.com/I2PC/scipion/wiki/images/00.ReconstructedVolume.png" alt="00.ReconstructedVolume.png" height="96" align="right">This tutorial uses different methods to obtain an initial 3D map. Methods covered are RCT, Ransac, Eman and Reconstruct Significant.
<br> *Guide*: [scipion\_tutorial\_initialvolume.pdf](https://github.com/I2PC/scipion/wiki/tutorials/scipion_tutorial_initialvolume.pdf)<br>

***

**Mix-and-match in Scipion**: <img src="https://github.com/I2PC/scipion/wiki/images/betagal.png" alt="00.ReconstructedVolume.png" height="96" align="right"> This tutorial presents a more complete workflow of Cryo-EM single particles inside Scipion. It is focused on demonstrate the combination of different EM-packages. This tutorial follows the processing pipeline described for Relion 1.3 tutorial with Beta-galactosidase data.
<br>*Guide*: [scipion\_tutorial\_betagal.pdf](https://github.com/I2PC/scipion/wiki/tutorials/scipion_tutorial_betagal.pdf) 

You may download a fully solved project of this tutorial from [here](http://scipion.cnb.csic.es/downloads/scipion/data/FEICourse.tgz).

***

**Model Building** <img src="https://github.com/I2PC/scipion/wiki/images/modelbuilding.png" alt="modelbuilding.png" height="76" align="right">The recent development of single-particle electron cryo-microscopy (cryo-EM) allows structures to be solved at almost atomic resolutions.  Providing a basic introduction to model building, this tutorial shows a workflow aimed at obtaining high-quality atomic models from cryo-EM data by using \scipion software framework..
<br> *Guide*: [scipion\_tutorial\_modelBuilding.pdf](https://github.com/I2PC/scipion/wiki/tutorials/tutorial_model_building_basic.pdf)<br>

***

**Initial volume validation by SAXS** <img src="https://github.com/I2PC/scipion/wiki/images/12.VolumeChimera.png" alt="12.VolumeChimera.png" height="76" align="right">This tutorial provides a guide to the validation of the initial volume estimations using SAXS curves in Scipion.
<br> *Guide*: [scipion\_tutorial\_SAXS.pdf](https://github.com/I2PC/scipion/wiki/tutorials/tutorial_SAXS.pdf)<br>

***

**Full processing video tutorial**: 4 video tutorials in a [list](https://www.youtube.com/watch?v=LAwe9DroypI&list=PLyJiuGnB9hAyxHotd--gKMzCRFpXrSo15) to go from movies to a 3D volume using betagalactosidase data.

***

### Graphical interface manuals
* [Scipion GUI](Scipion-GUIs): Get familiar with the Scipion GUI. 
* [ShowJ](ShowJ): The default viewer for Scipion objects. It can display data in gallery and table modes and navigate through different blocks of data. Single images are opened using Image Window. 
* [Particle Picker](Picker): The Xmipp Particle Picker allows the user to iterate over the micrographs to pick particles either manually or automatically, or visualize them. It is the default viewer for Scipion coordinates. 


### Processing How To's
* [Importing Data](ImportingData): Importing data is the first step for any Scipion project. Find out how to import movies, micrographs, CTFs, and particles and which are the formats currently supported.
* [Creating subsets](CreateSubsets): Find out how to create subsets from micrographs, particles, volumes or from 2D/3D classifications. This tool is valid for results from any package. 
* [How to create 2D masks](Create2DMask): Guide to creating 2D masks, either interactively or through protocols.
* [FAQ](FAQ): Frequently Asked Questions
* [Troubleshooting](Troubleshooting)
* [Relion in Scipion](Relion-in-Scipion): Check how to use Relion inside Scipion. Some of the original Relion FAQ are addressed.

### Presentations 

-   **2015 - 05**: Presentation at IGBMC, Strasbourg.
-   **2015 - 04**: [Scipion\_20150428\_Cambridge.pdf](https://github.com/I2PC/scipion/wiki/presentations/Scipion_20150428_Cambridge.pdf) Scipion presentation at MRC-LMB, Cambridge.
-   **2014 - 09**: [Scipion\_20140915\_Scripps.pdf](https://github.com/I2PC/scipion/wiki/presentations/Scipion_20140915_Scripps.pdf) Scipion overview presented at Scripps.

