**Instructions for new members to the Kimel Lab:**

**Github repository:**

1.	Create a Github account at: http://github.com  
2.	Go through the documentation section: http://github.com/tigrlab/documentation/wiki 

**Mailing List for lab issues:**

1.	http://github.com/TIGRLab/admin/issues  

**Lab File System:**

1.	Ask Jon Pipitone to create an account for you on the imaging-research lab network.
2.	Useful folders on the File System:

+ 	File:///projects: Shared folder that is backed up nightly and keeps a month’s back up log.
+ 	File:///scratch: Shared folder with no back up.
+ 	File:///archive/data-2.0: Contains data from past and current studies.
+ 	Every study in the archive has the following folders and information. Here I have used the RTMSWM study as an example:- File:///archive/data-2.0/RTMSWM folder:

1.	qc: contains pdf files with information for quality control (including BOLD contrast, head motion, signal-to-fluctuation-noise ratio (SFNR), fMRI slice/TR abnormalities).
2. 	metadata: 

+	checklist.csv: contains the names of files and the person who checked them for quality control.
+	blacklist.csv: brain scans that had problems were removed from the study folder and their file names have     
    been stored in this csv. To retrieve any of those files, contact Jon Pipitone.
+	log.csv and scans.csv: contains a mapping of the source name assigned at the time of scan acquisition with the naming convention used in the lab. 

3.	data:

*	dicom: contains the dicom files with the lab naming conventions: studyName_ScannerLocation_SubjectID_Pre/Post_NumberOfScans.zip
*	zips: contains the dicom files with the original scan names.
*	Freesurfer: Contains the freesurfer subject folders for each subject.
*	RESOURCES: contains Technotes.pdf - please refer to these notes to read about any issues encountered during scan acquisition.
*	README.md: A description of the study.

**Tutorial for Unix and Linux operating system basics:** www.ee.surrey.ac.uk/Teaching/Unix/ 

**Useful commands for the terminal:**

1.	module available: Check what modules are available.
2.	module load or module unload: Load or unload the module that needs to be used. 
3.	module list: Show the modules that are currently loaded.
4.	which: Shows the full path of shell commands. E.g. which ls 
5.	Command --help: Provides a description of the usage and function of a command. E.g. ls --help
