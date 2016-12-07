[Intro] (https://github.com/TIGRLab/documentation/wiki/QC---dashboard/_edit#idea-intro)  
[Logging in](https://github.com/TIGRLab/documentation/wiki/QC---dashboard/_edit#--logging-in)  
[Navigating the Dashboard](https://github.com/TIGRLab/documentation/wiki/QC---dashboard#computer-navigating-the-dashboard)  
 [Overview](https://github.com/TIGRLab/documentation/wiki/QC---dashboard#one-overview-)  
 [Session QC](https://github.com/TIGRLab/documentation/wiki/QC---dashboard#two-session-qc-)  
 [Sessions](https://github.com/TIGRLab/documentation/wiki/QC---dashboard#three-sessions-)
 [Phantoms](https://github.com/TIGRLab/documentation/wiki/QC---dashboard#four-phantoms-)  
 [Subjects](https://github.com/TIGRLab/documentation/wiki/QC---dashboard#five-subjects-)  
[Communication](https://github.com/TIGRLab/documentation/wiki/QC---dashboard#e-mail--communication)  
[Feedback](https://github.com/TIGRLab/documentation/wiki/QC---dashboard#--feedback)  
[Important links]https://github.com/TIGRLab/documentation/wiki/QC---dashboard#important-links)  

---

### 💡 Intro

The QC Dashboard was developed in the Kimel Lab and released in December 2016 in an effort to better conduct MRI QC. It provides a unified interface for viewing longitudinal trends, examining individual participant data in detail, and offers an integrated way to communicate issues with others.

---

### 🔓 : Logging in

The Dashboard is found at [http://srv-dashboard.camhres.ca/](http://srv-dashboard.camhres.ca/)

The Dashboard login uses a GitHub authentication, which means that, if you do not have a GitHub account already, you will need tp [make one](https://webmail.camh.net/owa/redir.aspx?C=ifPDfrqja6VdzrQPzHSSh-GSKUl8E7qGvc9H6JWcPsxJ6nJPJh7UCA..&URL=https%3a%2f%2fgithub.com%2fjoin%3fsource%3dheader-home). Then, email us at [tigrlab@camh.ca](tigrlab@camh.ca) with your GitHub user name, and we'll add you with the appropriate permissions. 

Once we've set you up, go to the [Dashboard](http://srv-dashboard.camhres.ca/). You'll see a [login screen](https://github.com/TIGRLab/documentation/blob/master/2.png?raw=true) where you'll need to enter your GitHub name and password, and, just for your first time, you'll need to [authorize the application](https://github.com/TIGRLab/documentation/blob/master/2.png). Once you do so, you should be in!

---

###:computer: Navigating the Dashboard

On the Dashboard's landing page, you will see a list of the studies that you have been granted access to.

#### :one: Overview ![overview](https://cloud.githubusercontent.com/assets/13733654/20948416/11d0c1a8-bbe2-11e6-9a35-440d689e55a2.png)

The 'Overview' tab is just that; it provides some basic READ-ME-type information about the study, such as study name, and PI and study RA contact information.

You should add any information here that you think is essential for others conducting QC to see. 

#####What you should be doing here.  

---

#### :two: Session QC ![sessionqc](https://cloud.githubusercontent.com/assets/13733654/20948434/23fdc088-bbe2-11e6-9272-a0e0bad0004b.png)

From the study overview, clicking on the "QC to-do list" tab will indicate all of the scans that have yet to be signed off on at a given point in time. Our system looks for new scans once per day and adds to this list. When a scan is signed off on, it will be removed from the list in real-time.

If a scan that you expect to see, on the basis of your knowledge of the MRI schedule or a 'scan completed' email, doesn't appear on the list the day _after_ the scan was completed, something has gone wrong, likely with the naming convention that our system relies on. Email your QC contact or post an issue on our [GitHub issues page](https://github.com/tigrlab/admin/issues).

Clicking on one of these sessions will take you to the session overview page. This is the QC document. It has 3 distinct components: (i) a header, which lists all expected acquisition types, (ii) a link to Tech Notes, and (iii) visualizations of all collected data. 

#####What you should be doing here.  

This is where the bulk of the work happens. Look at data from a scan on an individual level.

##### :thought_balloon:  Evaluating Scan Completeness. 

An important aspect of QC is to make sure that we have all our data - and a lot can go wrong here. Basically, we need to track down any missing data that really exists, and have an explanation for any data that really is absent. **Header.** Review the header of the QC document. If you see "Missing" in the 'Notes' column, cross-reference with the Tech Notes (and RA notes, if applicable). If the Tech Notes indicate that that acquisition was not collected, that explains why we don't have it - you'll make a note on `checklist.csv`, and that's that (discussed further below). If the Tech Notes indicate that the acquisition _was_ collected, something has gone wrong somewhere along the way, and we will have to hunt the file down. **Body.** Review the body of the QC document, i.e., the visualizations. If you see a file name that is not proceeded by associated images, it may be that something is wrong with the file itself or our image generation. Usually, where the images should be will be encased by a border or filled with blank space, but not always.  

Please note that, at present, we do not have visualizations for FMAPS and MRS scans, so it should be expected that those files names are not proceeded by any images.

##### :thought_balloon:  Evaluating Scan Quality
In addition to making sure our data is complete, we need to have an idea of the data's quality. Poor quality might be the result of participant behaviour (motion, metal), MRI Tech error (FOV positioning, header differences), and/or scanner/computational problems (usually related to head coil and reconstruction). We have several automatic processes that help identify problematic data at a later stage, by some things are best - and most quickly - detected by eye. 

When we evaluate scan quality, we're essentially taking a quick look over the data to ensure that everything looks as it should, and notifying the appropriate parties if it doesn't. More specifically, we are looking out for (i) images that are not biologically plausible, (ii) geometric-looking distortions, and (iii) obvious and unexpected pathology. 

Common issues of this sort are nicely illustrated [here](https://github.com/TIGRLab/documentation/files/530007/qual-qc-manual.pdf). If you're unsure if what you're seeing is a problem, post an issue on our [GitHub issues page](https://github.com/tigrlab/admin/issues)

##### :thought_balloon: Interpreting header differences.  

Header differences are printed on the QC document. Header differences flag any unexpected difference between the parameters of a given scan and an earlier, "gold standard" scan that is known to represent correct parameters. 
Some differences aren't consequential. However, some differences are integral, as diverging parameters of some kinds mean that data cannot be compared across subjects. Gradually, we are expanding our list of differences that can be safely ignored so that only important header difference flags are raised. If your QC documents indicate any header differences, please email your QC contact or post an issue on our [GitHub issues page](https://github.com/tigrlab/admin/issues).

In some unusual cases, flagged header differences that we know to be important can be ignored. For example, when a scan is repeated (due to scanner issues or participant behaviour), some scan parameters may be altered by the MRI Tech for want of time. Flags that can be ignored in this circumstance will related to number of excitations (NEX) value, and include `NumberOfAverages` and `PercentSampling`.
 
##### 🙅 Blacklisting data
Sometimes, data should be discarded, or "blacklisted". The first, most common example of when this is the case is if the Tech Notes indicate that a particular scan was re-acquired (usually due to scanner malfunction or participant behaviour). If the second acquisition was successful, the Tech Notes might recommend that the scan's first instance should be "discarded". You'll see another indication of this as "Repeat" will be noted beside the scan's second instance in the 'Notes' column of the QC document header. The second situation in which you might want to delete data is if an acquisition's quality is so poor that it's unusable without question, even if the particular scan has not been re-acquired.

Blacklist by clicking on the pencil icon beside the series you would like to blacklist. You need to enter a reason for blacklisting.

_Note: _If familiar with QC in the terminal (our prior system), used to delete data. No longer the case. We are writing our blacklist such that sessions indicated on it are automatically removed and prevented from re-appearing. So, for all intents and purposes, consider blacklisting data to be equivalent to deleting.

##### 🙋 Posting an Issue

If follow-up work needs to be done related to this session (e.g., a PI needs to be notified that a scan is unusable), or if it's unclear if you should blacklist a scan and want to bring the session to someone's attention, the best way to do this is through a GitHub issue. GitHub is primarily used to share open-source software repositories between developers, but we are using it here (in addition to authentication) for its "Issue Tracking" capability. Whenever you create an issue, it will be emailed to members of the lab, and others will be able to make comments on it and "close" it when the issue has been dealt with.

Press the "Create GitHub Issue" button in the top-right corner of the session overview page, and a pop-up will appear; make sure you leave the session name in the textbox (but you may add further details, in brief, in the issue title before pressing OK). Another pop-up will appear, allowing you to explain the issue with this session in more detail. If successful, a "Issue '<session name>' created!" message will appear. Returning to this session page in the future, the "Create GitHub Issue" button will be replaced with "Go to open GitHub Issue". All future discussion about this session should take place on GitHub, and the issue should be closed when it is resolved. 

##### :pen: Signing off 

Once you are certain that (i) the participant's scan in our system is as complete as it will ever be and (ii) you have clarified/resolved any issues, you can sign off on the scan.  Do not sign off on a scan until all issues have been resolved, as the act of signing off triggers various processing pipelines.

---

#### :three: Sessions ![sessions](https://cloud.githubusercontent.com/assets/13733654/20948439/2afdc838-bbe2-11e6-9830-eca6890fcc22.png)

It is possible to find any session associated with the study from the "Sessions" tab. Clicking this tab will display a paginated list of sessions, which can be filtered by using the search box in the top-right corner. Clicking on any of these session names will bring you to that session's overview.

So, this is where you go if you want to review individual participant's data on scans you've already signed off on, as well as those you haven't.
Check mark indicates it has been, pencil and paper indicates it is still outstanding. 

Contains both human subject data and phantom data (if applicable). 

At present, p

---

#### :four: Phantoms ![phantoms](https://cloud.githubusercontent.com/assets/13733654/20948445/32bb9ac8-bbe2-11e6-81ca-1cd89d518c2d.png)

Longitudinal over time

Less likely you'll be looking at this, but it is the exact analogue of what appears in the `Subjects` tab.

Select scan type: FMRI, DTI, T1
FMRI: rdc, sfnr
DTI: AVENyqratio
T1: c1, c2, c3, c4

If applicable, 

---

#### :five: Subjects ![subjects](https://cloud.githubusercontent.com/assets/13733654/20948375/d6648280-bbe1-11e6-8098-8d8dda6c6210.png)

After the 'Session QC' tab, this is where you will spend a lot of time. Indicates if any given participant deviates significantly from others.

If you would like to view QC metrics over time for human subjects (as will usually be the case), click on the Subjects tab from a study overview page (the Phantoms tab allows you to view metrics for phantoms). You will then need to select a scan type, subtype, and metric type, and at least one site. Once all of these options have been selected, a graph will appear, showing the values of that metric for all human subjects in the given study (if no graph appears, this means that there is no data for the options you selected). Scrolling the mouse wheel on the graph will allow you to expand and contract the x-axis and make out individual points more clearly. You can also hover over the site name in the legend (at the bottom of the graph) to highlight data for only that site. 

:negative_squared_cross_mark:FMRI   
  :heavy_multiplication_x: ScanLength  
  :heavy_multiplication_x: mean_fd  
   :heavy_multiplication_x:mean_sfnr   
:negative_squared_cross_mark:DTI  
   :black_small_square:#ndirs  
   :black_small_square:meanRELrms  
   :black_small_square:tsnr_bX  

also need to indicate scan subtype, and sites, if applicable. 

##### :thought_balloon:  Evaluating Scan Completeness

Importantly, you are able to view a session's page by clicking on the data point of interest in the graph. For example, you might be looking at "#ndirs" for DTI scans, and notice that one session has a reduced number of directions compared to the others, suggesting a truncated scan. You can click this data point, and proceed with QC as usual by looking at that session's QC doc.

##### :thought_balloon:  Evaluating Scan Quality

---

### :e-mail:  Communication 

It's essential to keep in mind that several of the issues you encounter while QCing may be of interest to others. For instance, if you notice that many participants exhibit extensive motion during an experimental task, you should inform the study RA that they might better emphasize the importance of staying still. If you notice MRI Tech or scanner-caused artifacts, you need to inform us and the MRI Centre, so that these artifacts are scrutinized elsewhere, and corrected. If you find that a protocol is often not completed for lack of time, you should ensure that the PI knows the frequency with which final series are being dropped. Or, if a particular participant's scan is virtually unusable due to poor quality (especially if the poor quality is _not_ a result of participant behaviour), the PI might want to be notified, so that the possibility of rescanning the participant can be considered.

These are but a few examples. The important point is that you communicate any findings that bear on others reliably and quickly.

---

### 🔧 Feedback

Please, please, please give us some, about anything that you like, don't like, aren't sure how to do, or want to see. You can file a GitHub issue directly on the lab's page [here](https://github.com/TIGRLab/documentation/admin) or email [tigrlab@camh.ca](tigrlab@camh.ca).

---

###Important links
