# PrintNightmare - again! Walkthrough

## Intro

Welcome to the PrintNightmare - again! challenge, here is the link to the official [room](https://tryhackme.com/room/printnightmarec2bn7l) on TryHackMe.

This is an easy Windows forensics challenge following a system compromise. We will have to investigate directly on the victim machine where we can browser files and have a bunch of logs to look at.

***Scenario**: In the weekly internal security meeting it was reported that an employee overheard two co-workers discussing the PrintNightmare exploit and how they can use it to elevate their privileges on their local computers.*
***Task**: Inspect the artifacts on the endpoint to detect the exploit they used.*
*Note: Use the **FullEventLogView** tool. Go to `Options > Advanced Options` and set `Show events from all times`.*

Whenever you feel ready press on "Start Machine" and the Windows VM will appear in your browser in split-view in a couple of minutes
Let's begin!

<br/>
<br/>

## The Challenge

1. **The user downloaded a zip file. What was the zip file saved as?** <br>
	Open the Full event log viewer and search for `.zip` we can see a file that was downloaded via powershell (recordId: 398). <br>
	--> REDACTED


2. **What is the full path to the exploit the user executed?** <br>
	From the event number we have found in question one we can inspect the following bunch of ones and see a wierd powershell script being executed, the name contains the CVE number so we know this is the exploit. <br>
	--> REDACTED	
<br>

3. **What was the temp location the malicious DLL was saved to?** <br>
	Again following the events in the timeline we can see a directory containing DLL with the exploit name. Using the find funciton for `.dll` will help you get it faster without having too look at all the logs. <br>
	--> REDACTED
<br>

4. **What was the full location the DLL loads from?** <br>
	Same process as for qustion 3, we can see the DLL actually was placed in its supposed driver system dir... <br>
	--> REDACTED
<br>

5. **What is the primary registry path associated with this attack?** <br>
	Researching the vulnerability we cann find taht it usually attacks the `HKLM\System\CurrentControlSet\Control\Print\Environments\Windows x64\Drivers\` path, we do not know yet the printer name, but we can put all that in the find functionalities, following th timeline we will find it easily. <br>
	--> REDACTED
<br>

6. **What was the PID for the process that would have been blocked from loading a non-Microsoft-signed binary?** <br>
	For this one we can go in advanced options and click on show only specified providers and write `Microsoft-Windows-Security-Mitigations`, then wait a bit for it to load the new list, then we use find to locate the string "blocked" or putting the dll name we found. We will see the log message of the process gettting blocked. <br>
	--> REDACTED
<br>

7. **What is the username of the newly created local administrator account?** <br>
	We can use the advanced options again but this time to filter for eventId 4720 which is user accont creation. The result shows only 3 entries, only one being the obvious answer.
	--> REDACTED
<br>

8. **What is the password for this user?** <br>
	For this one i have decided to filter for events 4723 and 4724 which are attempts to change an user's account password. this way i found event 3312, this means that the actual password change was done one or few events before.
	The logs there show no password, so the second option is to get powershell history file. Since the attack started on the user "bmurphy" we go to: <br>
```
C:\Users\bmurphy\AppData\Roaming\Microsoft\Windows\PowerShell\PSReadLine\ConsoleHost_hitory
``` 
and inside we 	can see the password set for the new admin account. <br>
--> REDACTED
<br>

9. **What two commands did the user execute to cover their tracks? (no space after the comma**) <br>
	In the same history file as for question 8 we can see 2 other commands trying to clean some files: <br>
	--> REDACTED


<br/>
<br/>

Congratulations, you have successfully completed the investigation and unvcovered the actions of the malicous actor on the system.

Hope you had fun following along and completing the challenge.

Catch you in the next CTF 😃 !
