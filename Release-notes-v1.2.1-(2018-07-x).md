# PR?
* Monores fully automated and performance improvements

# (PR June 4th)
* Allow waiting for other protocols (schedule)
* 

# (PR May 11)
* Update and test Motioncor2-1.1.0 (mainly update help for new options)
* Cryomethods package added (from McGill)
 * Protocol????

# (PR Apr 5) 

#### Relion protocols
* Fixed bug in Relion autopick protocol when downscaling in streaming
* Allow to provide references for 2D and 3D classification
* Bug fixed in Relion particles-extraction when using not integer scale
* Added protocol in Relion to center averages (center of mass in relion_image_handler)
* Added protocol to export-particles in Relion format
* Allow to pass the calibrated pixel size in Relion postprocess protocol

#### Streaming
* Defined 'sleep time' for some quick protocols in streaming. This reduce the IO operations for updates checking.
* Re-factoring Gautomatch to use bad coords in streaming
* Gctf can use now multi GPUs
* Gautomatch can use multi GPUs and batch mode
* Relion auto-pick can use batch steps
* Relion extract-particles re-factored, now in with batch mode and unified with non-streaming.

#### Others
* Allow to merge sets with different attributes
* Use double-click to select in Dialogs (more intuitive)
* Allow to quickly rename a protocol label (rigth-click -> Rename option)
* CTFModel now allows to have phaseShift information as part of the model
* Picking wizard now allows to pick all micrographs at once (more efficient in some programs)

# (PR Feb 19) 
* Gpu standardization
  * The executor was modified to use many GPUs in threads
  * Motiocor2 protocol was modified to use the GPU standardization
* Relion changes
  * rlnRandomSubset is propagated to be used in LocalRec
  * The picking wizard will pick all micrographs in the subset (and load initial picked coords)
  * Mask 3D protocol was updated (labels and help) and test added
