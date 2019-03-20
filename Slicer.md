Installing 3D Slicer and Extensions
===================================

The latest version of 3D Slicer (4.10.1 as of March 2019) is available at [3D Slicer download page](https://download.slicer.org/). Download a binary file for your environment (e.g. Windows, Mac, Linux) and install on the system. 

After launching the software, open the Extension Manager ("View" -> "Extension Manager"), and install the following extensions:

- SlicerOpenIGTLink
- SlicerIGT

After restarting the 3D Slicer, you should see plug-in modules for those extensions under "IGT" section of the modules menu.

Loading a patient image and model
=================================
First, download [a Slicer scene for ISMR19](https://www.dropbox.com/s/it5m0j8o1vl2orm/SlicerScene-ISMR19.zip?dl=0). This scene contains:
- Scene description file (Scene-ISMR19.mrml)
- MR image of the patient (MRI.nrrd)
- 3D model of the patient (SkullDrilled1.stl)
- 3D model of the links of the robot (*.stl except for SkullDrilled1.stl)
- Transformation matrix for the links (*.h5)



