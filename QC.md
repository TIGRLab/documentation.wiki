###A brief introduction to QC for external groups

IN DEVELOPMENT

* [Generating the QC list](https://github.com/TIGRLab/documentation/wiki/QC#generating-the-qc-list)  
* [Understanding the QC list](https://github.com/TIGRLab/documentation/wiki/Q#understanding-the-qc-list)
* [Opening a QC document](https://github.com/TIGRLab/documentation/wiki/Q#opening-a-qc-document)
* [Anatomy of a QC document](https://github.com/TIGRLab/documentation/wiki/Q#anatomy-of-a-qc-document)
* [Where to go for more info](https://github.com/TIGRLab/documentation/wiki/Q#where-to-go-for-more-info)
* [Raising issues / notifying others](https://github.com/TIGRLab/documentation/wiki/Q#raising-issues--notifying-others)
* [Blacklisting on blacklist.csv](https://github.com/TIGRLab/documentation/wiki/Q#blacklisting-on-blacklistcsv)
* [Removing bad data](https://github.com/TIGRLab/documentation/wiki/Q#removing-bad-data)
* [Finally, signing off on checklist.csv](https://github.com/TIGRLab/documentation/wiki/Q#finally-signing-off-on-checklistcsv)

### :page_facing_up:  Generating the QC list

➕ Log into a Kimel computer in the lab or via VPN using your lab (not CAMH) ID  
➕  Open a terminal. (We tend to use the _Terminator_ application, as it allows us to open multiple windows.)  
➕  Load the necessary module by typing `module load /archive/code/datman.module`  
➕  Run the necessary script by typing `dm-qc-todo.py | grep -v TGH | sort`  

#### What am I looking at?

If everything was worked, you'll see something that looks like [this](https://cloud.githubusercontent.com/assets/13733654/19321337/9e26f8a6-9082-11e6-8a06-a839d5d44ecf.png) 

The list generated as described above indicates all of the scans that have yet to be signed off on at a given point in time. Our system looks for new scans, and adds to this list, once every day. When a scan is signed off on, it will be removed from the list in real-time (you'll have to rerun `dm-qc-todo.py` to regenerate the list).

Note... If a scan that you expect to see on the basis of incoming 'scan completed' emails isn't here next day, likely something wrong with naming. Tell us, we'll see if in XNAT.

Various staff and students have been assigned to QC incoming scans for a particular study. Look out for the study name that you've been assigned in the third component of the path, and a given subject's ID in the fifth and sixth components of the path `archive/data-2.0/STUDYNAME/qc/SUBJECTID/qc_SUBJECTID.html`

### :file_folder:  Opening a QC document

➕  For ease of use, right click on the terminal screen and split the screen. This allows you to keep the QC list intact while working in a separate window  
➕  In the QC list window, copy the entire path (starting at `archive` and ending at `.html`) of a QC document. You'll need to use the mouse, not the keyboard, to copy  
➕  In the separate working window, type 'firefox' and paste the path. Again, use the mouse to paste

#### What am I looking at?

What you've done in the terminal should look something like [this](https://cloud.githubusercontent.com/assets/13733654/19322005/4511204a-9085-11e6-943c-c4a5b0daa333.png), and when you press enter, you should see a new window open. This is the QC document. It has 3 distinct components: (i) a header, which lists all expected acquisition types, (ii) a link to Tech Notes, and (iii) visualizations of all collected data. 

### :thought_balloon:  Evaluating Scan Completeness

An important aspect of QC is to make sure that we have all our data - and a lot can go wrong here. Basically, we need to track down any missing data that really exists, and have an explanation for any data that really is absent.

#### What should I be doing?

:white_small_square: Review the _header_ of the QC document. If you see "Missing" in the 'Notes' column, cross-reference with the Tech Notes (and RA notes, if applicable). If the Tech Notes indicate that that acquisition was not collected, that explains why we don't have it - you'll make a note on `checklist.csv`, and that's that (discussed further below). If the Tech Notes indicate that the acquisition _was_ collected, something has gone wrong. Email your QC contact or post an issue on our [GitHub issues page](https://github.com/tigrlab/admin/issues). We'll fix things up so that the QC document can find it  
:white_small_square: Review the _body_ of the QC document, i.e., the visualizations. If you see a file name that is not proceeded by associated images, it may be that something is wrong with the file itself or our image generation. Again, email your QC contact or post an issue on our [GitHub issues page](https://github.com/tigrlab/admin/issues). We'll fix things up. Please note that, at present, we do not have visualizations for FMAPS and MRS scans, so it should be expected that those files names are not proceeded by any images.
:white_small_square: Review the _body contents_ of the QC document at a more micro level...

### :thought_balloon:  Evaluating Scan Quality
In addition to making sure our data is complete, we need to have an idea of the data's quality. Poor quality might be the result of participant behaviour (motion, metal), MRI Tech error (FOV positioning, header differences), and/or scanner/computational problems (usually related to head coil and reconstruction). We have several automatic processes that help identify problematic data at a later stage, by some things are best - and most quickly - detected by eye. 

#### What should I be doing?

When we evaluate scan quality, we're essentially taking a quick look over the data to ensure that everything looks as it should, and notifying the appropriate parties if it doesn't. 

#### Identifying artifacts

Common artifacts include:

▪️T1    
▪️T2  
▪️fMRI    
▪️...    
▪️...  

For visualizations of these artifacts, see a helpful QC manual from Stanford [here].

#### Interpreting header differences. 
These are printed out on the QC document. Generated by a comparison of the parameters of a given scan to one of the earlier, correct scans. 
Some differences aren't consequential. 
Gradually, building a list of differences that are't important so that flags aren't raised.
If you see any, email your QC contact or post an issue on our [GitHub issues page](https://github.com/tigrlab/admin/issues).  

#### Discarding data

Tech Notes might indicate that a particular acquisition was repeated due to scanner malfunction or participant behaviour. You'll see another indication of this as "Repeat" will be noted in the Notes column of the header. If the second acquisition was successful, they might recommend that we "discard" the first. 

In extreme cases, might also want to delete data because its quality is so poor that it's unusable without question. 

#####Deleting
➕ In the terminal, navigate to your study's data folder by typing `cd ~/../../archive/data/STUDYNAME/data`    
➕ Copy the file name of the acquisition, _without _the `.nii.gz` extension, from the header of the QC document    
➕ In the terminal, type `find . -name FILENAME*`  
➕ If everything was worked, you'll see at least one file printed to the screen,like [this]  
➕ Confirm that you have entered the right file name. When content, type the same command you did before, with `-exec rm -r {} + ` appended to the end (press the 'up' arrow key so that you don't have to type the first command twice)  
➕ Ensure that the data is deleted by rerunning the original find command `find . -name FILENAME*`  

If you've made a mistake, don't panic. Deleting data from our file system doesn't mean it's gone forever. But please let us know right away.

#####Blacklisting
If you followed the steps above, you've successfully deleted the data. Now, we need to ensure that the data doesn't come back in (our system looks for discrepancies between our file system and database, and it brings back in what it assumes to be missing). Can prevent this by adding file to blacklist.

➕ In the terminal, navigate to `cd ~/../../archive/data/STUDYNAME/metadata`  
➕ Open `blacklist.csv` by typing `nano blacklist.csv` (you can use a text editor other than nano, such as vi, if you'd prefer).    
➕ Scroll to the bottom of the list, and paste the file name of the acquisition, _without_ the `.nii.gz` extension, as you did above  
➕ Indicate the reason that the scan has been blacklisted  
➕ When complete, type `Ctrl``X`, `Y`, and then `Enter` to save and exit blacklist.csv    

### :pen: Signing off 

Once you are certain that (i) the scan in our system is complete and (ii) you have clarified/resolved any issues, you can sign off on the scan.  Do not sign off on a scan until you are certain. Missing data found or explained. Any image quality questions resolved. Signing off triggers various pre-processing pipelines.

➕ Split the terminal screen  
➕ Navigate to the given study folder by typing `cd ~/../../archive/data/STUDYNAME`  
➕ Open the given study's checklist by typing `nano metadata/checklist.csv` (you can use a text editor other than nano, such as vi, if you'd prefer). What you've done should look something like [this](https://cloud.githubusercontent.com/assets/13733654/19323089/8e918f1c-9089-11e6-9504-3c654e171f6a.png)  
➕ When you press enter, your current window will be replaced with a list of all past and present QC documents that have been/need to be signed off on. Your window should look something like [this](https://cloud.githubusercontent.com/assets/13733654/19323346/84fb4ec4-908a-11e6-8ad3-af2b78c7f092.png)  
➕ Navigate to the given subject ID (displayed alphabetically, and generated automatically)  
➕ Type your initials    
➕ If applicable, include brief notes about (i) scan quality, (ii) missing or extra scans, (iv) 'blacklisted' scans, and (iv) participant behaviour as reported by MRI Tech or RA    
➕ When complete, type `Ctrl``X`, `Y`, and then `Enter` to save and exit checklist.csv  

### 💌 Communication 

It's essential to keep in mind that several of the issues you encounter while QCing may be of interest to others. For instance, if you notice that many participants exhibit extensive motion during an experimental task, you should inform the study RA that they might better emphasize the importance of staying still. If you notice MRI Tech or scanner-caused artifacts, you need to inform us and the MRI Centre, so that these artifacts are scrutinized elsewhere, and corrected. If you find that a protocol is often not completed for lack of time, you should ensure that the PI knows the frequency with which final series are being dropped. Or, if a particular participant's scan is virtually unusable due to poor quality (especially if the poor quality is _not_ a result of participant behaviour), the PI might want to be notified, so that the possibility of rescanning the participant can be considered.

These are but a few examples. The important point is that you communicate any findings that bear on others reliably and quickly.

#####Summary of links
QC manual
TIGRlab QC staff contacts
TIGRlab GitHub 'issues' page
TIGRlab 'scan completed' survey
CAMH REDCap account request form
Helpful linux commands