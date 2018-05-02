The nightly pipelines scripts are stored in `/archive/code/config`. There are usually two scripts per study, `<study>_management.sh` and `<study>_analysis.sh`.

**The management scripts** run on our local cluster and handle the main data management steps for each study. 

**The analysis scripts** run on the SCC and are meant to produce the outputs found in `/archive/data/<study>/pipelines`. Currently, for historical reasons, some scripts that produce pipelines folder outputs are mixed into the management script. Eventually these will (should) be moved to analysis, when the scripts are updated and ready to run on the SCC. 

In `/archive/code/bin` there are two scripts, `run.sh` and `runall_pipelines_scc.sh`, that are run nightly as a cron job on tigrsrv. These scripts launch the management and analysis scripts, respectively, for all studies. Everything is run as user clevis.

## Management pipeline
This section documents any special things to note if you must run a data management pipeline stage manually.


## Analysis pipeline
This section notes any special considerations for running an analysis pipeline stage manually.


## Manually running stages
If a subject (or subjects) need to be sped through the pipelines a management or analysis script can be manually run step by step. Ideally, you should switch to clevis if you do this, to prevent permissions problems. Certain stages of the pipeline are optional or can be run out of order but some stages require certain user intervention (e.g. signing off on QC, fixing session name errors) or prerequisite stages, so consult [Workflow](#workflow), and the relevant sections under [Management](#management-pipeline) and [Analsis](#analysis-pipeline) for any stages you wish to run.

### Module prerequisites
Some modules must be loaded for any datman scripts to be run. Analysis stages may require one of two datman versions on the SCC due to the fact that some of our pipelines scripts are legacy code still in the process of being updated. Individual steps in the pipeline may also have their own additional module dependencies or variables that need to be set and this should be copy pasted from the management/analysis script itself.

#### Management
Management pipeline scripts require the version of datman stored in `/archive/code/datman`, which can be loaded with packages.module as shown below. The packages module also sets up access to the dashboard for any scripts that require it as well as several other dependencies. 
```
module load /archive/code/config/packages.module
source activate
```
#### Analysis
To load any Kimel specific modules on the SCC you must first run:
```
module load /KIMEL/quarantine/modules/quarantine
```
**Up to date pipelines** scripts (currently only `dm_proc_freesurfer.py` and `dm_proc_fs2hcp.py`) use the copy of datman that is stored at `/archive/code/datman`. However, paths on the SCC differ so a different module file must be loaded:
```
module load datman/packages
source activate
``` 

**Older pipelines** scripts require a copy of datman that is 2+ years old and only exists on the SCC. Currently, these 'old' pipelines are every script found in our analysis shell scripts **except** `dm_proc_freesurfer.py` and `dm_proc_fs2hcp.py`. To load this old copy use:
```
module load datman/latest
```
The 'latest' version for this module is a legacy thing that we're unfortunately a bit stuck with at the moment, and this copy is in fact the oldest copy of datman we have lying around. This version of datman does **NOT** use the `<study>_settings.yml` files stored at `/archive/code/config` and as a result the scripts that use this version often require more environment variables to be set. Make sure to copy the giant chunk of 'export' statements at the beginning of the analysis script for the study if you must run one of these pipeline stages.

## Workflow
Some steps in the pipelines depend on earlier steps. Some steps will also not run unless certain manual intervention (e.g. signing off on a QC page) occurs. This graph should give a high level overview of dependencies between scripts, when they exist, and any potential points that require human intervention.