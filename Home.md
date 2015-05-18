This is the RegBx wiki.

### Code review general comments

* Separate logic from GUI
* test data in a pre-defined location; include README with basic instructions for someone to test the module

###  Remaining TODOS

* ENH: Add Icons to cmake file
 * see for example https://github.com/SlicerProstate/SlicerProstate/blob/master/DistanceMapBasedRegistration/CMakeLists.txt
* ADD: Log-Feature
 * use standard logging feature to save with timestamps, measure processing time as post-processing step of log analysis
* ADD: Label Segmentation Mode
 * AF: not a major concern
* ENH: Set Proper Color Table
 * use this color table: https://github.com/fedorov/PCampReview/tree/master/Resources/Colors
 * code to initialize https://github.com/fedorov/PCampReview/blob/master/PCampReview.py#L544-L560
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
* ENH: clean up the code 
* ADD: show PREOP + INTRAOP slice annotations

###  Done
* ADD: Visualization modes in evaluation section √
* ENH: Set icon paths relative √

* ENH: Automatic check, if VolumeClipExtension is installed, and warn user if not
 * initialize module.dependencies
 * -> user is not warned, module is simply not appearing, check function needed?
* use module.path
 * see http://wiki.slicer.org/slicerWiki/index.php/Documentation/Nightly/Developers/Style_Guide
 * -> module.path returns ~/Registration/RegistrationModule/RegistrationModule.py', which is why I am using modulePath = slicer.modules.registrationmodule.path.replace("RegistrationModule.py","")