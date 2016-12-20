In progress. 🐱 

* Get study documentation from MRI Centre/ PI/ RA
  * need expected scans
  * need name on FTP server, and password

* Configuration
 * Edit `/archive/code/config/tigrlab_config.yaml`
 * Create `/archive/code/config/XXX_settings.yml`
 * Create `/archive/code/config/XXX_management.sh`

* XNAT (folder structure doesn't exist yet - initialize)
 * Create new study in XNAT
 * Ensure Clevis is given ownership of the new study
 * add users to new study

* REDCap
  * add study name and RA name(s) to 'Scan Completed' survey

* File structure `/archive/data`
 * Create blank files for:
  * `README.md`
  * `metadata/scans.csv`
  * `metadata/blacklist.csv`
  * `metadata/checklist.csv`

* make sure tech notes do not arrive in a zip file

* put first subject in metadata standards

* Dashboard
  * should get added automatically (?)

 * Ensure study config file `/archive/config/XXXX_settings.yml` is created.
 * Add study to site config file `/archive/config/tigrlab_config.yaml`
 * `$module load /archive/code/dashboard`
 * `$/archive/code/dashboard/add_study_info.py`

* QC training: all RAs need GitHub account
