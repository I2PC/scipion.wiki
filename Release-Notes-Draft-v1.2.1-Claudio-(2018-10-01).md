
#### New for Streaming
* Allow protocols to run in multiple GPUs (e.g Gctf and Gautomatch)
* Protocols can now wait for other protocols to finish before starting (internal scheduling)
* Allow some protocols to "wait" and work in "batch" mode to reduce the IO operations in fast protocols (while checking for updates in the stream).
* Schedule batch of 2D classification jobs one after each other (protocol '2d streamer')

#### New protocols
* Added cryomethods package added from McGill developers.
   * New volume selector protocol: produces and selects the best initial map automatically. 
* Relion protocol to center averages (center of mass in relion_image_handler)
* Protocol to export particles in Relion format (both .star file and stacks)
* Local sharpening protocol in Xmipp : https://github.com/I2PC/scipion/wiki/XmippProtLocSharp

#### Other improvements and bug fixes
* Monores Xmipp protocol to estimate local resolution has been accelerated.
* Allow to merge sets with different attributes
* Use double-click to select in Dialogs (more intuitive)
* Allow to quickly rename a protocol label (rigth-click -> Rename option)
* CTFModel now allows to have phaseShift information as part of the model
* Picking wizard now allows to pick all micrographs at once (more efficient in some programs)
* Bug fixed in Relion particles-extraction when using not integer scale
* Fixed bug in Relion autopick protocol when downscaling in streaming
* Allow to provide references for 2D and 3D classification
* Allow to pass the calibrated pixel size in Relion postprocess protocol
* Relion auto-pick can use batch steps
* Relion extract-particles re-factored, now in with batch mode and unified with non-streaming.
* Mask 3D protocol was updated (labels and help) and test added
* Re-factoring Gautomatch to use bad coords in streaming
* Update and test Motioncor2-1.1.0 (mainly update help for new options)
