This is the RegBx wiki.

### Code review general comments

* Separate logic from GUI
* use guidelines http://wiki.slicer.org/slicerWiki/index.php/Documentation/Nightly/Developers/Style_Guide

###  Remaining TODOS

* ADD: Log-Feature
 * use standard logging feature to save with timestamps, measure processing time as post-processing step of log analysis

* ENH: show preop Targets in Red SliceView during evaluation
 * Must have: consider showing preop and intraop before registration at the position of the target
 * Nice to have: add event handler to the slider position to update intraop/preop when another one position is changed
* ADD: Should an output directory be set explicitly?
 * use PCampReview directory structure but allow user to change if needed
* ADD: Save Function
* ADD: Re-Registration functionality
* ADD: automatic window tool for „Load Preop data“ would be nice
* ENH: storescp should initialize with startTimer()
 * see Modules/Scripted/DICOMLib/DICOMProcesses.py line 115
 * ADD: notify user that connection to client is estabilshed (using echoscu DCMTK tool)
* ENH: use PCampReview folder structure as input for preop data
 * AF: provide example
* ADD: deal with more than one patient in intraop folder
 * look only for the data that matches the patient selected in the 1st step, if mismatch with the incoming data - warn the user
 * make sure the module can handle existing data in the intraop folder (in case software started after data is received, or restarted after crash)

After functional:

* ENH: cross plattform check
* ADD: write self-test function

###  Currently working on
* ADD: Measure-Needle-Tip Function 2D & 3D
* ADD: Label Segmentation Mode



###  Done
* ADD: Visualization modes in evaluation section √
* ENH: Set icon paths relative √
* ENH: Add Icons to cmake file √
* ENH: Automatic check, if VolumeClipExtension is installed, and warn user if not √
 * initialize module.dependencies
 * -> user is not warned, module is simply not appearing
* use module.path √
* test data in a pre-defined location; include README with basic instructions for someone to test the module
* ADD: Label Segmentation Mode
* ADD: show PREOP + INTRAOP slice annotations

###  Problems
* ADD: Label Segmentation Mode
* * using the draw tool in the editorLib. The functinality seems to work, but the cursor is not changing its visual appearance and i could not find how to turn it back to DefaultTool. 

* ENH: Set Proper Color Table
 * use this color table: https://github.com/fedorov/PCampReview/tree/master/Resources/Colors
 * code to initialize https://github.com/fedorov/PCampReview/blob/master/PCampReview.py#L544-L560
 * discovered a strange problem: when labelValue is set to 1 (and only if ==1), every voxel in the volume is segmented   params = {'sampleDistance': 0.1, 'labelValue': 5, 'InputVolume' : inputVolume.GetID(), 'surface' : clippingModel.GetID(), 'OutputVolume' : outputLabelMap.GetID()}
