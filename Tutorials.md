### To replay a saved procedure:
1. Press the "Import" button, and select a procedure file to load. This will populate the scene with the relevant transforms. The procedure must be of the [saved procedure XML file format](https://github.com/PerkTutor/PerkEvaluator/wiki/File-Formats). Note: The procedure will be imported to and overwrite the currently selected buffer; if no buffer is currently selected, a new buffer will be automatically created for the procedure.
1. Apply the populated transforms to models of the tools. For example, create needle models using the CreateModels module from the SlicerIGT extension and drag the needle models onto the relevant transforms in the Data module.
1. Use the VCR-style controls or the slider to play the procedure. Note: The "Play" button plays the procedure back at 10 frames per second.

### To compute motion efficiency metrics for a saved procedure:
1. Press the "Import" button, and select a procedure file to load. This will populate the scene with the relevant transforms.
1. Add a model of the tissue and select as the "Body surface node". (optional)
1. Choose the transform associated with the needle and select as the "Needle reference frame" and choose the orientation of the needle. Note: the needle produced by the CreateModels module from the SlicerIGT extension has a "Y" orientation; the OpenIGTLink locator has a "-Z" orientation. (optional)
1. Change the "Mark Begin" and "Mark End" spin boxes to encompass the relevant portions of the procedure.
1. Press the "Analyze" button.

### To add user-configurable metrics:
1. Create each user-configurable metric in a single python script. See [User-Configurable Metrics](https://github.com/PerkTutor/PerkEvaluator/wiki/User-Configurable-Metrics) for details. Several commons metrics are available at https://github.com/mholden8/PythonMetrics. To get these metrics click on "Download ZIP" (bottom right-hand corner) and unzip the folder.
1. Put all python scripts defining user configurable metrics into a single directory.
1. Click the "Metrics Directory" button and select the directory in which the python scripts are stored.

### To modify messages associated with a saved procedure:
1. Press the "Import" button, and select a procedure file to load. This will populate the messages widget with the previously recorded messages.
1. To add a message, use the VCR-style controls to navigate to the desired time. Press the "Add Message" button, and enter the name of the message.
1. To remove a message, select the desired message. Press the "Remove Message" button.
1. To clear all messages, press the "Clear" Messages button.
1. To save the messages, press the "Save" button. The procedure will be saved in the [saved procedure XML file format](https://github.com/PerkTutor/PerkEvaluator/wiki/File-Formats).