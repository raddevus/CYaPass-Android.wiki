# How This Wiki Will Be Used
* I'm going to use this wiki as a way to create my backlog of work.
* I will attempt to keep it up to date as I complete work on each backlog item in my sprints.
* I will also attempt to show which Items I am working on in my current sprint.
* I will date-stamp lists and work and keep most recent work at the top of this page.
* Items marked with [X] are completed [-] are in process or partially complete, [ ] not currently being worked on

***
# 2017-09-26 Backlog
* **[X]** Convert text file which contains SiteKeys (SiteInfo in Android) to JSON <br/>
This needs to auto-convert the file if necessary and not convert it if it isn't.<br/>
That reminds me! When the user installs the new version the old SiteKeys are going to be lost.  I need a way to resolve that issue.<br/>
**2017-09-27** Completed conversion to JSON. However, there is no good way to convert the user's old keys.  This is a breaking change to those users and they will lose their keys.  It's unfortunate and really caused by my rush and bad decision to save sitekeys as comma-delimited strings.  
* **[X]** Rename SiteInfo class to SiteKey to match Windows and iOS projects.</span>
* **[X]** Add new properties to SiteKey class which are used to track values for site requirements (add uppercase, add special chars, set maxlength)  **2017-09-26** These have been added but values aren't set in them yet.  THey do get written to JSON and now the JSON matches the Windows JSON exactly.
* **[-]** add checkbox items (uppercase, special chars, max length) etc on popup Add SiteKey dialog so user can set site requirements when creating a new Site Key -- similar to how it is done on Windows app. **2017-09-27**  I've added these to the dialog box but they aren't wired up yet so not complete as of now.
