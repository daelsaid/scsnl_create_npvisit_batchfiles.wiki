## Usage and Instructions

---

#### General Information and Setup  

You should familiarize yourself with each project's specific assessment administration based on visit (see sidebar under "Project Specific Listing of administered NP assessments")(see sidebar under "Project Specific Listing of administered NP assessments")  

![np_network](np_network.png)  

When you log in to begin scoring, you will need to mount the NP drive (which should already be set up).  

**Mounted NP drive:**  

note: the letter after the path may be different for you.  
![np drive](np_path.png)

The relevent scripts are in the main Neuropsych folder:

![scripts](script.png)

---

#### Study name entry and format:  
	→ Projects must be entered exactly as they are listed below  WITHOUT any spaces or capital letters!!!!  

```
asd_memory
asd_whiz
asd_speech
math_fun
adhd
asd_whiz
met
met_asd
```

→ the MET project has an additional prompt that asks the user to enter the appointment's timepoint  

	_Example:_  **MET participant just completed their first 6 month followup visit and needs the scoring templates specific to that appointment.**

		PID entered: 9999
		Visit number entered: 3
		Project Entered: met
		Timepoint entered: followup
			→ **Since the PID folder already exists with pre and post visit folders already, a followup folder will be created based off of the visit # entered and will include 6 month followup NP templates to score**


---

### INSTRUCTIONS for initializing PID with scoring templates for relevant project's visit

On the Assessment Computer:

![example](script_icon.png)    

1. Navigate to the mounted Neuropsych Computer drive
2. Double click on the the icon "0_CREATE_SCSNL_PID_FOLDER.bat" icon  
3. Follow the prompts that appear on the screen (no spaces or capital letters)  
		a. Enter in PID ####
		b. Enter in Visit #
		c. Enter study name exactly as listed in the prompt without spaces or capitals (options are below)

			i. asd_memory
			ii. asd_whiz
			iii. asd_speech
			iv. math_fun
			v. met
			vi. met_asd (listed, not set up yet)
			vii. adhd
			viii. asd_whiz

		d. If you entered met as the study name:
			i. Enter the relevant appointment's timepoint

				i. pre (includes np1, np2, and pre-measures)
					- If your appointment is np2 or pre-measures, make sure a pid visit folder has not already been created.
					- If you find that the folder exists, score your appointment's templates.
				ii. post (includes post-measures 1, post-measures 2)
				iii. followup (includes 6 month followup 1 and 6 month followup 2)

		e. Re-enter the PID and Visit Number
		f. Confirm that the information is correct and press any key
4. Navigate to folder for specific PID entered and check for accuracy  
	- When a visit folder is initialized, the templates will have the PID and visit # added already at the end of the filename, don't assume it has been scored!

5. Begin scoring your appointment's templates  

##### **Important information and safety checks (examples are listed below)**

##### Study specific information:
1. VISIT # determines folder creation only
2. For all studies **except MET and ASD_MET**, the visit number entered will be used to create the PID/visit folder, and the templates are all copied into that respective visit
3. For **MET and ASD_MET, the appointment time point determines the content that is copied from the template folders**  
	- pre,post,followup are the options to select from   
	- tutoring folder is generated using a separate script  

##### Fail safes to prevent user-error:
1. If the visit number entered matches an existing folder with the same visit number, you will be informed to check the folder and make sure that the visit # is accurate
2. If  the initial PID # and confirmation PID numbers differ you will be informed of the discrepancy and asked to restart the program and re-enter the participants information
3. If  the initial visit and confirmation visit numbers differ you will be informed of the discrepancy and asked to restart the program and re-enter the participants information
4. If the visit number entered matches an existing folder with the same visit number, you will be informed to check the folder and make sure that the visit # is accurate
5. If the project name is entered incorrectly and does not match the options listed, the program will exit and the window will close

---


##### Example usage of [Create SCSNL PID Visits][scsnl_create_npvisit_batchfiles] script:


*Example 1: Perfect Case Scenario -- All information is entered in incorrectly*

![ex1_img1](ex1_img1.png)  
![ex1_img2](ex1_img2.png)  


---

*Example 2: Discrepancy between user-entered initial and confirmation PID and/or visit #*  

- PID DISCREPANCY  
![wrongpid](wrongpid.PNG)  

- VISIT DISCREPANCY
![wrongvisit](wrongvisit.PNG)  

---

*Example 3: The folder already exists*

**This specific error can arise due to a number of scenarios:**  
1. Accidentally entered the wrong project name  
2. Visit Number was accidentally entered incorrectly for the particular study  
3. PID was enrolled in another study at the lab and the visit number entered already exists/has NP data  
4. PID was already initialized  

![already_exists](alreadyhasfolder.PNG)  

---


---


#### *NOT IMPLEMENTED YET: Adding a MET participant's tutoring templates under [pid]/visit1*

*On the Assessment Computer:*   

![tutoring_script](tempsni1p.png)

*1. Click on the the icon "0_ADD_MET_TUTORING_SCORING_TEMPLATES.bat" icon on desktop*  
*2. Enter in PID ####*  
*3. Enter the tutoring group exactly as listed on the screen (spt or vnt)*  
*4. Confirm that the information is correct and press any key*  
*5. Navigate to the folder for specific PID entered and check for accuracy!*  

##### Example usage of [Adding MET Tutoring Folder][met_tutoring] script


![Tutoring](tutoring1.png)


--

[scsnl_create_npvisit_batchfiles]:https://github.com/daelsaid/scsnl_create_npvisit_batchfiles/blob/master/scsnl_pid_visits/CREATE_SCSNL_PID_FOLDER.bat  
[met_tutoring]:https://github.com/daelsaid/scsnl_create_npvisit_batchfiles/blob/master/scsnl_pid_visits/ADD_MET_TUTORING_SCORING_TEMPLATES.bat  
