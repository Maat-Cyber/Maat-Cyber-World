# Conti Walkthrough 
## Intro
Welcome to the Conti challenge, here is the link to the [room](https://tryhackme.com/room/contiransomwarehgh) on TryHackMe.
This is a log analysis challenge using Splunk, there are 10 questions we need to answer about a suspected ransomware event.

### Scenario
Some employees from your company reported that they can’t log into Outlook. The Exchange system admin also reported that he can’t log in to the Exchange Admin Center. After initial triage, they discovered some weird readme files settled on the Exchange server.
**Warning**: Do **NOT** attempt to visit and/or interact with any URLs displayed in the ransom note.   

Read the latest on the Conti ransomware [here](https://www.bleepingcomputer.com/news/security/fbi-cisa-and-nsa-warn-of-escalating-conti-ransomware-attacks/).
**Task**: You are assigned to investigate this situation. Use Splunk to answer the questions below regarding the Conti ransomware.
<br/>

Whenever you feel ready click on "Start Machine" and connect using OpenVPN or via the AttackBox.
Let's begin!

<br/>
<br/>

## The Challenge
Let's navigate to the Splunk interface using the browser `http://MACHINE_IP:8000`, wait a couple of minutes so that it will be fully loaded.
Creds: `bellybear:password!!!`
Once ready go on "search and reporting" and change the time frame on the top right.


1. **Can you identify the location of the ransomware?**
	We can search for newly created files with `EventCode` 11, looking through the results we can spot a supposedly windows one that is not located in the default directory
```
index=* EventCode=11 
| uniq 
| table Image
```
--> REDACTED
<br>

2. **What is the Sysmon event ID for the related file creation event?**
	I have already gave the spoiler in the previous question...
--> REDACTED
<br>

3. **Can you find the MD5 hash of the ransomware?**
	We can add in the search the `Image` path found in Q1 and also filter for md5 hashes. The filter will result only in 1 result, inspect it.
```
index=* Image="c:\\Users\\Administrator\\Documents\\cmd.exe" Hashes="*MD5=*"
```
--> REDACTED
<br>

4. **What file was saved to multiple folder locations?**
	I took a shortcut here, but i was investigating logs of other ransomware attacks in the past and often we see the readme file in multiple locations, it is the one containing the instructions to pay the ransom and gets the system restored.
```
index=* EventCode=11 *readme*
```
--> REDACTED
<br>

5. **What was the command the attacker used to add a new user to the compromised system?**
	A common CMD command to manage users is `net user`, we can filter for this keywords in the `CommandLine` field, it will show 4 events, the third one containing the new user name and the password.
```
index=* CommandLine="*net*user*"
```
--> REDACTED
<br>

6. **The attacker migrated the process for better persistence. What is the migrated process image (executable), and what is the original process image (executable) when the attacker got on the system?**
	Here we can filter for `EventCode=8` which shows events related to a new thread being created. The query shows only 2 results, check the `Image` filed, and put them into the answer.
```
index=* EventCode=8
```
--> REDACTED
<br>

7. **The attacker also retrieved the system hashes. What is the process image used for getting the system hashes?**
	When dealing with authentication and system hashes we usually involve `lsass.exe` we can confirm it was the case here looking at the events:
```
index=* *lsass*
```
--> REDACTED
<br>

8. **What is the web shell the exploit deployed to the system?**
	Looking at `sourcetype` we can spot "iis" which is Internet Information Service, the web server used by MS Windows Servers. We also know that shells in this framework usually have `.aspx` extension, let's try to see if that's the case:
```
index=* sourcetype=iis *.aspx*
```
Now check the `cs_uri_stem`, here we can spot a very odd file name.
--> REDACTED
<br>

9. **What is the command line that executed this web shell?**
	From the previous question we know the name of the web-shell, we can now filter for that name in the `CommandLine` field. This query will show only 1 event:
```
index=* CommandLine="*i3gfPctK1c2x.aspx*"
```
--> REDACTED
<br>

10. **What three CVEs did this exploit leverage? Provide the answer in ascending order.**
	Searching online for the "conti ransomware" i found this report from [SentinelOne](https://www.sentinelone.com/anthology/conti/) where it lists the 3 CVEs exploited.
--> REDACTED

<br/>
<br/>


Congratulations, you have successfully analyzed the logs and uncovered the malicious events using Splunk.

Hope you had fun following along and completing the challenge.
Catch you in the next CTF 😃 
