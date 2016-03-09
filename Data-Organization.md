The data on the TIGRlab system lives in `/archive/data-2.0`. 

Briefly, MRI data is uploaded to our [XNAT database](http://da55.pet.utoronto.ca:5004), downloaded into `/archive/data-2.0` by [`datman`](https://github.com/TIGRLab/datman), and then further inspected and pre-processed by various pipelines managed by `datman`. All important metadata is also stored here regarding data quality and organization.

The folder structure for a typical project will look like this:
```
/archive/data-2.0/SPINS
    bin/
    data/
    docs/
    logs/
    metadata/
    qc/
    website/
    README.md
```

**bin/**

Contains scripts run on a particular project. Every project has a `run.sh` file, with is run ever night. This nightly run **manages everything found in data/**. If you have a question about what is / is not being done to our data, start here.

**data/**

The organization of the `data/` folder is roughly:

```
filetype/
    subject1/
        file1.nii.gz
        file2.nii.gz
    subject2/
        file1.nii.gz
        file2.nii.gz
```

The `filetype/` name tells you a little about what kind of data you should expect to find within, organized by each subject. Here are the most common ones for raw data:

+ `dcm/`: sample DICOMs taken from XNAT to facilitate DICOM header comparisons.
+ `zips/`: in studies collected at our scanner (`CMH`), the raw `.zip` files that come off of the MR server are stored here.
+ `dicom/`: softlinked files to the zip files in `zips/`, renamed to match our naming convention. Some of these renames are defined manually by the `metadata/scans.csv` file, described later.
+ `mnc/`: DICOM-to-MINC converted data.
+ `nii/`: DICOM-to-NIFTI converted data.
+ `nrrd/`: DICOM-to-nrrd converted data.
+ `RESOURCES`: all 'other' (non dicom) data extracted from the XNAT server for a given subject. This could be things like the raw behavioural data from a subject, or the tech notes from the MR unit.

Accompanying these files are outputs from some of our analytic pipelines:

+ `dtifit/`: the outputs of [FSL's DTIFIT](http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FDT/UserGuide).
+ `enigmaDTI/`: the outputs of the [ENIGMA DTI](http://enigma.ini.usc.edu/ongoing/dti-working-group/) pipeline.
+ `freesurfer/`: the outputs of [Freesurfer](http://surfer.nmr.mgh.harvard.edu/fswiki/FreeSurferAnalysisPipelineOverview).
+ `hcp/`: the outputs of the HCP-conversion of the anatomical data (via [epitome](https://github.com/josephdviviano/epitome)).
+ `imob/`: the pre-processed data (via [epitome](https://github.com/josephdviviano/epitome)) and 1st level GLM analysis files from the imitate-observe experiment.
+ `ea/`: the pre-processed data (via [epitome](https://github.com/josephdviviano/epitome)) and 1st level GLM analysis files from the empathic accuracy experiment.
+ `rest/`: the pre-processed data (via [epitome](https://github.com/josephdviviano/epitome)) of the resting state experiment.

And some other, less organized folders might be there too:

+ `clinical/`: contains *timestamped* spreadsheets of cognitive variables pulled from the Slaight Centre.
+ `bkup/`: contains any zip files obtained via FTP, email, etc, that are too valuable to throw away, but should be available already somewhere else in the directories.

