Installing 3D Slicer and Extensions
===================================

The latest version of 3D Slicer (4.10.1 as of March 2019) is available at [3D Slicer download page](https://download.slicer.org/). Download a binary file for your environment (e.g. Windows, Mac, Linux) and install on the system. 

After launching the software, open the Extension Manager ("View" -> "Extension Manager"), and install the following extensions:

- SlicerOpenIGTLink
- SlicerIGT

After restarting the 3D Slicer, you should see plug-in modules for those extensions under "IGT" section of the modules menu.

Loading a patient image and model
=================================
First, download [the Slicer scene for ISMR19](https://www.dropbox.com/s/it5m0j8o1vl2orm/SlicerScene-ISMR19.zip?dl=0). This scene contains:
- Scene description file (Scene-ISMR19.mrml)
- MR image of the patient (MRI.nrrd)
- 3D model of the patient (SkullDrilled1.stl)
- 3D model of the links of the robot (*.stl except for SkullDrilled1.stl)
- Transformation matrix for the links (*.h5)

Decompress the zip file. On a terminal on Linux/Mac, this can be done by:
~~~~
$ unzip SlicerScene-ISMR19.zip
Archive:  SlicerScene-ISMR19.zip
  inflating: SlicerScene/MRI.nrrd    
  inflating: SlicerScene/Scene-ISMR19.mrml  
  inflating: SlicerScene/Scene-ISMR19.png  
  inflating: SlicerScene/SkullDrilled1_mm.stl  
  inflating: SlicerScene/base_mm.stl  
  inflating: SlicerScene/forearm_link.h5  
  inflating: SlicerScene/forearm_mm.stl  
  inflating: SlicerScene/needle.h5   
  inflating: SlicerScene/needle_holder.h5  
  inflating: SlicerScene/needle_holder_mm.stl  
  inflating: SlicerScene/shoulder_link.h5  
  inflating: SlicerScene/shoulder_mm.stl  
  inflating: SlicerScene/tool0.h5    
  inflating: SlicerScene/upper_arm_link.h5  
  inflating: SlicerScene/upperarm_mm.stl  
  inflating: SlicerScene/wrist1_mm.stl  
  inflating: SlicerScene/wrist2_mm.stl  
  inflating: SlicerScene/wrist3_mm.stl  
  inflating: SlicerScene/wrist_1_link.h5  
  inflating: SlicerScene/wrist_2_link.h5  
  inflating: SlicerScene/wrist_3_link.h5  
~~~~
Please note that the STL format does not contain the unit information. while the files should be loaded on 3D Slicer with the proper scale, they might not work on other environments. 




