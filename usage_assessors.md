## Usage and Instructions

You should familiarize yourself with each Project specific assessment administration based on visit (see sidebar under "Project Specific Listing of administered NP assessments")

When you log in to begin scoring, you will need to mount the NP drive (which should already be set up).

Mounted NP drive:
note: the letter after the path may be different for you.
![np drive](np_path.png)

The relevent scripts are in the main Neuropsych folder:

![scripts](scripts.png)

---

Initializing PID folder and adding scoring templates for relevant visit

On the Assessment Computer:

![example](tempsnip.png)  

1. Click on the the icon "00_CREATE_SCSNL_PID_FOLDER.bat" icon on desktop
2. Enter in PID ####
3. Enter in Visit #
4. Enter project name exactly as listed in the template folders (see [requirements](requirements.md) for each project's format)
5. Confirm that the information is correct and press any key
6. Navigate to folder for specific PID entered and check for accuracy
7. begin scoring!

**do not rename any of the templates!!!**

##### Example usage of [Create SCSNL PID Visits][scsnl_create_npvisit_batchfiles] script:

![Main_script](image.png)  

---

### Adding a MET participant's tutoring templates under [pid]/visit1

On the Assessment Computer:   

![tutoring_script](tempsni1p.png)

1. Click on the the icon "0_ADD_MET_TUTORING_SCORING_TEMPLATES.bat" icon on desktop
2. Enter in PID ####
3. Enter the tutoring group exactly as listed on the screen (spt or vnt)
4. Confirm that the information is correct and press any key
5. Navigate to the folder for specific PID entered and check for accuracy!

##### Example usage of [Adding MET Tutoring Folder][met_tutoring] script


![Tutoring](tutoring1.png)


---


##### If at any point you have entered incorrect information, just EXIT and close the window, the script must run to completion and end on its own for it to carry out subject folder creation/actions.

##### If you enter in the wrong information, you will get a notification in the window:

![already_exists](already_exists.png)

[scsnl_create_npvisit_batchfiles]:https://github.com/daelsaid/scsnl_create_npvisit_batchfiles/blob/master/scsnl_pid_visits/CREATE_SCSNL_PID_FOLDER.bat  
[met_tutoring]:https://github.com/daelsaid/scsnl_create_npvisit_batchfiles/blob/master/scsnl_pid_visits/ADD_MET_TUTORING_SCORING_TEMPLATES.bat  
