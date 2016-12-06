###Welcome to the new QC Dashboard!

The QC Dashboard was developed in the Kimel Lab and released in December 2016 in an effort to better conduct MRI QC. It provides a unified interface for viewing longitudinal trends, examining individual participant data in detail, and offers an integrated way to communicate issues with others.

### :computer: Logging in

The Dashboard is found at [http://srv-dashboard.camhres.ca/](http://srv-dashboard.camhres.ca/)

The Dashboard login uses a GitHub authentication, which means that, if you do not have a GitHub account already, you will need [make one](https://webmail.camh.net/owa/redir.aspx?C=ifPDfrqja6VdzrQPzHSSh-GSKUl8E7qGvc9H6JWcPsxJ6nJPJh7UCA..&URL=https%3a%2f%2fgithub.com%2fjoin%3fsource%3dheader-home). Then, email us at [tigrlab@camh.ca](tigrlab@camh.ca) with your user name, and we'll add you with the appropriate permissions. 

Once we've set you up, go to http://srv-dashboard.camhres.ca/. You'll see a login screen that looks [like this](https://github.com/TIGRLab/documentation/blob/master/2.png?raw=true). And, if it's your first time, you'll see a [request](https://github.com/TIGRLab/documentation/blob/master/2.png) to authorize the application.

Once you authorize the application, and you will be redirected to the main Dashboard page.

When you're in, you will see a list of the studies that you have been granted access to.

###What you're looking at

#### Overview

#### Session QC

#### Sessions

#### Phantoms

#### Subjects
You can select a study from the list on the main page or from the dropdown menu in the top-right corner. You will see a study overview page that looks like this:

![](https://github.com/TIGRLab/documentation/blob/master/5.png)

Note that the overview page will only display studies for which you have permission to access, and thus the list will likely appear smaller for you.

#"QC to-do list" tab

From the study overview, clicking on the "QC to-do list" tab will display which sessions have not been signed off on for this study (unless all sessions have been signed off on). Clicking on one of these sessions will take you to the session overview page:

![](https://github.com/TIGRLab/documentation/blob/master/4.png)

From here, you can click the QC Doc link to view scan slices, tech notes, and simple metrics. Returning to the session overview page, you can also sign off on scans immediately by pressing the pencil icon next to "QC Comment", and leaving a comment in the following format: `yourinitials -- comments about scan`. For example: `djo -- no FLAIR exists`.

It is also possible to blacklist scans from this page, by clicking on the pencil icon beside the series you would like to blacklist. You will then need to enter a reason for blacklisting.

If follow-up work needs to be done related to this session (e.g., a PI needs to be notified that a scan is unusable), or if it's unclear if you should blacklist a scan and want to bring the session to someone's attention, the best way to do this is through a GitHub issue. In case you are wondering, GitHub is primarily used to share open-source software repositories between developers, but we are using it here (in addition to authentication) for its "Issue Tracking" capability. Whenever you create an issue, it will be emailed to members of the lab, and others will be able to make comments on it and "close" it when the issue has been dealt with.

Press the "Create GitHub Issue" button in the top-right corner of the session overview page, and a pop-up will appear; make sure you leave the session name in the textbox (but you may add further details, in brief, in the issue title before pressing OK). Another pop-up will appear, allowing you to explain the issue with this session in more detail. If successful, a "Issue '<session name>' created!" message will appear. Returning to this session page in the future, the "Create GitHub Issue" button will be replaced with "Go to open GitHub Issue". All future discussion about this session should take place on GitHub, and the issue should be closed when it is resolved. 

![](https://github.com/TIGRLab/documentation/blob/master/3.png)

#"Sessions" tab
From the study overview, it is possible to find any session associated with the study from the "Sessions" tab. Clicking this tab will display a paginated list of sessions, which can be filtered by using the search box in the top-right corner. Clicking on any of these session names will bring you to that session's overview.

#Viewing QC Metrics ("Phantoms" and "Subjects" tabs)

If you would like to view QC metrics over time for human subjects (as will usually be the case), click on the Subjects tab from a study overview page (the Phantoms tab allows you to view metrics for phantoms). You will then need to select a scan type, subtype, and metric type, and at least one site. Once all of these options have been selected, a graph will appear, showing the values of that metric for all human subjects in the given study (if no graph appears, this means that there is no data for the options you selected). Scrolling the mouse wheel on the graph will allow you to expand and contract the x-axis and make out individual points more clearly. You can also hover over the site name in the legend (at the bottom of the graph) to highlight data for only that site. 

![](https://github.com/TIGRLab/documentation/blob/master/1.png)

Importantly, you are able to view a session's page by clicking on the data point of interest in the graph. For example, you might be looking at "#ndirs" for DTI scans, and notice that one session has a reduced number of directions compared to the others, suggesting a truncated scan. You can click this data point, and proceed with QC as usual by looking at that session's QC doc.