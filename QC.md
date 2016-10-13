

_page in development. _:dancers: 

## Table of Contents

> > * [Generating the QC list](https://github.com/TIGRLab/documentation/wiki/QC#generating-the-qc-list)  
> > * [Understanding the QC list](https://github.com/TIGRLab/documentation/wiki/Q#understanding-the-qc-list)
> > * [Opening a QC document](https://github.com/TIGRLab/documentation/wiki/Q#opening-a-qc-document)
> > * [Anatomy of a QC document](https://github.com/TIGRLab/documentation/wiki/Q#anatomy-of-a-qc-document)
> > * [Where to go for more info](https://github.com/TIGRLab/documentation/wiki/Q#where-to-go-for-more-info)
> > * [Raising issues / notifying others](https://github.com/TIGRLab/documentation/wiki/Q#raising-issues--notifying-others)
> > * [Blacklisting on blacklist.csv](https://github.com/TIGRLab/documentation/wiki/Q#blacklisting-on-blacklistcsv)
> > * [Removing bad data](https://github.com/TIGRLab/documentation/wiki/Q#removing-bad-data)
> > * [Finally, signing off on checklist.csv](https://github.com/TIGRLab/documentation/wiki/Q#finally-signing-off-on-checklistcsv)

## Generating the QC list

1. Log into a Kimel computer in the lab or via VPN using your lab (not CAMH) ID
2. Open a terminal. (We tend to use the 'Terminator' application, as it allows us to open multiple windows.)
3. Load the necessary modules by typing `module load /archive/code/datman.module`
4. Run the necessary script by typing `dm-qc-todo.py | grep -v TGH | sort`

If everything was worked, you'll see something that looks like this: 

![](https://cloud.githubusercontent.com/assets/13733654/19321337/9e26f8a6-9082-11e6-8a06-a839d5d44ecf.png)

## Understanding the QC list

The list generated as described above indicates all of the scans that have yet to be signed off on at a given point in time. Our system looks for new scans, and adds to this list, once every day. When a scan is signed off on, it will be removed from the list in real-time (you'll have to rerun `dm-qc-todo.py` to regenerate the list).

Various staff and students have been assigned to QC incoming scans for a particular study. Look out for the study name that you've been assigned in the third component of the path, and a given subject's ID in the fifth and sixth components of the path `archive/data-2.0/STUDYNAME/qc/SUBJECTID/qc_SUBJECTID.html`

## Opening a QC document

1. For ease of use, right click on the terminal screen and split the screen. This allows you to keep the QC list intact while working in a separate window
2. In the QC list window, copy the entire path (starting at `archive` and ending at `.html`) of a QC document
3. In the separate working window, type 'firefox' and paste the path

What you've done should look something like this: 

![](https://cloud.githubusercontent.com/assets/13733654/19322005/4511204a-9085-11e6-943c-c4a5b0daa333.png)

## Anatomy of a QC document

**Header.** At the top of the QC document, you'll see a list of tags (expected acquisition types), links to files, and a column for notes, that    
**Link to Tech Notes.** At present, scanned document. If something is illegible, contact Anusha (AR), Hilary (H_), or Gary (G_) Tech Notes should be referenced while QCing
Visualizations. With a couple of exceptions (namely FMAPS and MRS scans), we've visualized every acquisition in some way.

## Where to go for more info

**Tech Notes**  

**RA 'scan completed' email**  

**Review the data more thoroughly  

## Raising issues / notifying others

**About issues specific to a given scan**
**About patterns you're noticing over time**

|      Study Code      |      PI contact      |       Study RA       |       QC staff      |
| -------------------- | -------------------- | -------------------- | ------------------- |
<sub>	ANDT	| <sub>	Aristotle Voineskos	| <sub>	Amy Miles	| <sub>	Erin Dickie
<sub>	ASDD	| <sub>	Stephanie Ameis	| <sub>	Rachael Lyon	| <sub>	Dawn Smith, Mark O'Reilly, Avideh Gharehgazlou 
<sub>	COGBD-O	| <sub>	Benoit Mulsant	| <sub>	Tatiana Nichol	| <sub>	Navona Calarco 
<sub>	COGBD-Y	| <sub>	Benoit Mulsant, Aristotle Voineskos	| <sub>	Tatiana Nichol	| <sub>	Navona Calarco 
<sub>	DBDC	| <sub>	Stephanie Ameis	| <sub>	Lee Propp	| <sub>	Dawn Smith, Rachael Lyon, Lee Propp 
<sub>	DTI	| <sub>	Aristotle Voineskos	| <sub>	Heather Brooks	| <sub>	Navona Calarco 
<sub>	PACt-MD	| <sub>	Benoit Mulsant	| <sub>	Alexandra Minea; Rhea Harduwar; Sara Gambino; Shima Ovaysikia	| <sub>	Tom Wright & Dawson Overton
<sub>	PASD	| <sub>	Stephanie Ameis	| <sub>	Avideh Gharehgazlou	| <sub>	Tom Wright & Dawson Overton
<sub>	PNS	| <sub>	Aristotle Voineskos	| <sub>	Marzena Boczulak	| <sub>	Navona Calarco 
<sub>	PRELAPSE	| <sub>	Aristotle Voineskos	| <sub>	NA	| <sub>	Erin Dickie & Joseph Viviano
<sub>	rTMSWM	| <sub>	Aristotle Voineskos	| <sub>	Sam Barbosa	| <sub>	Dawn Smith 
<sub>	SPINS	| <sub>	Aristotle Voineskos	| <sub>	Judy Kwan	| <sub>	Navona Calarco & Joseph Viviano
<sub>	STOPPD	| <sub>	Aristotle Voineskos	| <sub>	Judy Kwan| <sub>	Joseph Viviano
<sub>	VIPR	| <sub>	George Foussias	| <sub>	Jessica D'Arcey; Sarah Saperia	| <sub>	Navona Calarco
<sub>	tDCS	| <sub>	George Foussias	| <sub>	Lianne Thai; Sarah Saperia	| <sub>	Navona Calarco 

Let's say 

## Blacklisting on blacklist.csv

## Removing bad data

## Finally, signing off on checklist.csv

Once you are certain that (i) the scan in our system is complete and (ii) you have clarified/resolved any issues, you can sign off on the scan. 

1. For ease of use, right click on the terminal screen and split the screen. This allows you to keep different sorts of activities separate
2. Navigate to the given study folder by typing `cd ../../archive/data/STUDYNAME`
3. Open the given study's checklist by typing `nano metadata/checklist.csv` (you can use a text editor other than nano, such as vi, if you'd prefer)

What you've done should look something like this: 

![](https://cloud.githubusercontent.com/assets/13733654/19323089/8e918f1c-9089-11e6-9504-3c654e171f6a.png)

When you press enter, your current window will be replaced with a list of all past and present QC documents that have been/need to be signed off on. Your window should look something like this:

![](https://cloud.githubusercontent.com/assets/13733654/19323346/84fb4ec4-908a-11e6-8ad3-af2b78c7f092.png)

6. Navigate to the given subject ID (displayed alphabetically, and generated automatically).
7. Type your initials
8. If applicable, include brief notes about (i) scan quality, (ii) missing or extra scans, (iv) 'blacklisted' scans, and (iv) participant behaviour as reported by MRI Tech or RA
9. When complete, type `Ctrl``X`, `Y`, and then `Enter` to save and exit checklist.csv