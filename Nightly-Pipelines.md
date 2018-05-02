The nightly pipelines scripts are stored in `/archive/code/config`. There are usually two scripts per study, `<study>_management.sh` and `<study>_analysis.sh`.

**The management scripts** run on our local cluster and handle the main data management steps for each study. 

**The analysis scripts** run on the SCC and are meant to produce the outputs found in `/archive/data/<study>/pipelines`. Currently, for historical reasons, some scripts that produce pipelines folder outputs are mixed into the management script. Eventually these will (should) be moved to analysis. 

In `/archive/code/bin` there are two scripts, `run.sh` and `runall_pipelines_scc.sh`, that are run nightly as a cron job on tigrsrv. These scripts launch the management and analysis scripts, respectively, for all studies. Everything is run as user clevis.

## Management pipeline


## Analysis pipeline


## Manually running stages
If a subject (or subjects) need to be sped through the pipelines, a management or analysis script can be manually run since all necessary modules and variables are handled within the script. Ideally, you should switch to clevis if you do, to prevent permissions problems. Certain stages of the pipeline can be run independently of others, and some stages require certain user input (e.g. signing off on QC, fixing session name errors), so consult [Workflow](#workflow) 

## Workflow
Some steps in the pipelines depend on earlier steps. Some steps will also not run unless certain manual intervention (e.g. signing off on a QC page) occurs. 

### Management workflow
1. 