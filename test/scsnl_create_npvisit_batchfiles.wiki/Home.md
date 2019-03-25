Welcome to the scsnl_create_npvisit_batchfiles wiki!

This wiki is tailored to 2 specific audiences.

If you are an Assessor, feel free to navigate directly to the [[Instructions for Assessors|usage_assessors]]

**NP computer path**  

To Note: The specific drive used to access the the scripts will vary from user to user. The path used depends on:

1. Which drive was selected during setup

	Windows operating system example:
	- Path 1:`"C:\Users\[sunet]\project_template_folders"`
	- Path 2: `"Z:\Users\[sunet]\project_template_folders"`

2. Where the script is being run from  
	-- Directly from the assessor computer (local)   
	-- Accessing the mounted volume on your personal computer (remote)  
		-- Script paths on the mounted drive are treated as though they are local  
			"[drive]:\Users\[sunet]\project_template_folders"  

Because of this, variable initialization of the `parent_dir` calls ``"%HOMEPATH%"`

`%HOMEPATH%=/Users/[sunet]`


**PATH to scored PID visits**  

windows cmd: `"[selected_drive]:\"`  
linux: `/mnt/a/`  

----

Current Lab Standard for any participant visit with behavioral/neuropsychological data

```
├── [PID]
│   ├── visit[#]
│   │   └── assessments
│   │       ├── lab_experiments
│   │       │   ├── questionnaire
│   │       │   └── strategy_assessment
│   │       └── standardized_experiments
```

---

TODO:
- [ ] Add each project's NP breakdown by visits
- [ ] screen shots of assessor computer
- [ ] add "helpful links on wiki" under instructions for assessors
- [ ] After putting everything on assessor computer adn testing, update scripts and instructions if anything changes
- [ ] Print out copy of wiki as protocol

[scsnl_create_npvisit_batchfiles]:https://github.com/daelsaid/scsnl_create_npvisit_batchfiles/blob/master/scsnl_pid_visits/CREATE_SCSNL_PID_FOLDER.bat  
