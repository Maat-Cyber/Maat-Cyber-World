# Dunkle Materie Walkthrough

## Intro
Welcome to the Dunkle Materie challenge, here is the link to the [room](https://tryhackme.com/room/dunklematerieptxc9) on TryHackMe.
In this challenge we will be analyzing logs of a ransomware attack using *ProcDot* and a network capture with *WireShark*.

### Scenario
The firewall alerted the Security Operations Center that one of the machines at the Sales department, which stores all the customers' data, contacted the malicious domains over the network. When the Security Analysts looked closely, the data sent to the domains contained suspicious base64-encoded strings. The Analysts involved the Incident Response team in pulling the Process Monitor and network traffic data to determine if the host is infected. But once they got on the machine, they knew it was a ransomware attack by looking at the wallpaper and reading the ransomware note.

Can you find more evidence of compromise on the host and what ransomware was involved in the attack?
<br/>

Whenever you feel ready click on "Start Machine" and the box will appear in "split-view" in your browser.
Let's begin!

<br/>
<br/>

## The Challenge
First thing first start *ProcDot* from the application bar; here we load the `logfile.csv` and the  `traffic.pcap` in the "Monitoring Logs", respectively `Procmon` and `Windump`. The log files are located in the Desktop's directory called "Analysis Files".
Now under `Render Configuration` click the 3 dots to make it analyze the logs and when done it will open a window with a string search functionality.

1. **Provide the two PIDs spawned from the malicious executable. (In the order as they appear in the analysis tool)**
	In the string search field we just got, search for `explorer.exe`, we get 2 results, get their PIDs.
--> REDACTED
<br>

2. **Provide the full path where the ransomware initially got executed? (Include the full path in your answer)**
	From the same window, we can now double click on system (PID 4), since we are looking for a new thread being created from another process. Then click `Refresh` to generate and load the interactive graph (it will take a moment).
	Once loaded search for the second PID we located in Q1, we need to zoom in and we find a typo-squatted executable.
--> REDACTED
<br>

3. **This ransomware transfers the information about the compromised system and the encryption results to two domains over HTTP POST. What are the two C2 domains? (no space in the answer)**
	Still in the graph move to the right side and we find the 2 domains.
--> REDACTED
<br>

4. **What are the IPs of the malicious domains? (no space in the answer)**
	Same location as Q3, under the domains we find their IPs.
--> REDACTED
<br>

5. **Provide the user-agent used to transfer the encrypted data to the C2 channel.**
	With the info we collected so far we can now open the `traffic.pacap` with *WireShark*, here we can filter for HTTP traffic, and the IP addresses we found in Q4, then follow the HTTP stream and view the header value.
```
http &&  ip.addr==146.112.61.108 
```
--> REDACTED
<br>

6. **Provide the cloud security service that blocked the malicious domain.**
	In the previous stream we can see the second request with a status code `303` -> `403` , check the `Server` header to answer.
--> REDACTED
<br>

7. **Provide the name of the bitmap that the ransomware set up as a desktop wallpaper.**
	Here we need to change the render config to get the graph of the sutffs related to process `7128` (the second PID of Q1), then click `Refresh` and wait for the new graph. Finally we can search for "Wallpaper" and follow the arrow to the right to locate the file (it ends wit `.mbp` since is a bitmap file).
 --> REDACTED
<br>

8. **Find the PID (Process ID) of the process which attempted to change the background wallpaper on the victim's machine.**
	Continuing from the previous step we now follow the graph backwards to the left and locate the initial PID.
--> REDACTED
<br>

9. **The ransomware mounted a drive and assigned it the letter. Provide the registry key path to the mounted drive, including the drive letter.**
	This key is located in the group to the right of the PID found in Q8, you could also look for "Mounted".
--> REDACTED
<br>

10. **Now you have collected some IOCs from this investigation. Provide the name of the ransomware used in the attack. (external research required)**
	We can search the domains and IPs in *VirusTotal*, in the community section we can see a list of 2/3 probable ransomwares, we can then search them up and compare those IOCs with the ones we have found in this investigation and find the right one.
--> REDACTED


<br/>
<br/>

Congratulations, you have successfully applied your analysis skills using a bunch of tools to investigate the Windows's system and uncover all the signs of malicous activity.

Hope you had fun following along and completing the challenge.

Catch you in the next CTF 😃 
