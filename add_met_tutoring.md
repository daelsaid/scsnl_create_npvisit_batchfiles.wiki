## Usage and Instructions

---

##### General Information and Setup  

You should familiarize yourself with each project's specific assessment administration based on visit (see sidebar under "Project Specific Listing of administered NP assessments")   
![np_network](np_network.png)  
When you log in to begin scoring, you will need to mount the NP drive (which should already be set up).  

*username: assessor*  
*password: ask an RA or check the drawer*

**Mounted NP drive:**  
note: the letter after the path may be different for you.  
![np drive](np_path.png)  

The relevant scripts are in the main Neuropsych folder:  
![script_tutoring](script_image.PNG)

---

#### Intervention/Tutoring type - entry and format:  
→ Intervention/tutoring type must be entered exactly as they are listed below WITHOUT any spaces or capital letters!!!!  
	`spt`  
	`vnt`  
→ The tutoring folder should be added the participants "first visit" folder under lab experiments.   
→ The tutoring game scoring templates are in the tutoring folder.  
→ Learning Curve can be found in MET's the "pre" visit folder and will already be in the visit folder  

	Example:
		PID entered: 00000
		Tutoring Group: vnt
		Enter the Visit Number (#) that the tutoring folder should be created in: 1  

![visit_folder](folder.PNG)  

---

### INSTRUCTIONS: Adding the tutoring folder to the appropriate Visit #

#### On the Assessment Computer:
![tutoring_script_icon](tutoring_script_icon.png)
```
1. Navigate to the mounted Neuropsych Computer drive
2. Double click on the the icon "ADD_MET_TUTORING_FOLDER.bat" icon and click "Run"  
```
![popup](popup.PNG)  
```
3. Follow the prompts that appear on the screen (no spaces or capital letters)  
	a. Enter in PID ####
	b. Enter in Tutoring Group (spt or vnt)
	c. Enter the Visit # that where the tutoring folder should be added to exactly as listed in the prompt without spaces or capitals (options are below)
		i. vnt
		ii. spt
	d. Re-enter the PID, Tutoring group and Visit Number
	e. Confirm that the information is correct and press any key
4. Navigate to the participant's visit folder and check for accuracy

** NOTE: When a tutoring folder is added, the templates will have the PID and visit
number added already at the end of the filename, don't assume it has been scored!

5. Begin scoring the templates!
```
---

##### **Important information and safety checks (examples are listed below)**

*Study specific information:*  
1. VISIT # determines where the tutoring folder will be added

*Fail safes to prevent user-error:*  
1. If the visit number entered matches an existing folder with the same visit number, you will be informed to check the folder and make sure that the visit # is accurate
2. If  the initial PID # and confirmation PID numbers differ you will be informed of the discrepancy and asked to restart the program and re-enter the participants information
3. If  the initial visit and confirmation visit numbers differ you will be informed of the discrepancy and asked to restart the program and re-enter the participants information
4. If there is a tutoring folder already in the visit you listed, you will be informed to check the folder and make sure that the visit # is accurate
5. If the project name is entered incorrectly and does not match the options listed, the program will exit and the window will close

---

EXAMPLES of [ADD MET Tutoring templates Visits][met_tutoring] script outputs

*Example 1: Perfect Case Scenario -- All information is entered in incorrectly*  

![firststep](firststep.PNG)  

![second_step](second_step2.PNG)  

![cropped_all3](cropped_all_3_steps.png)

*Example 2: Discrepancy between user-entered initial and confirmation PID and/or visit #*  

- PID DISCREPANCY  
![wrongpid](pid_wrong2.PNG)    

- VISIT DISCREPANCY  
![wrongvisit](wrongvisit_tutoring2.PNG)

- TUTORING TYPE DISCREPANCY  
![wrong_tutoring_type](wrong_tutoring_type2.PNG)
---

*Example 3: The folder already exists*  

**This specific error can arise due to a number of scenarios:**  
1. Accidentally entered the wrong project name  
2. Visit Number was accidentally entered incorrectly for the particular study  
3. PID was enrolled in another study at the lab and the visit number entered already exists/has NP data  
4. PID was already initialized  

![already_exists](folder_exists.PNG)  


[met_tutoring]:https://github.com/daelsaid/scsnl_create_npvisit_batchfiles/blob/master/scsnl_pid_visits/00_ADD_MET_TUTORING_FOLDER.bat
---
