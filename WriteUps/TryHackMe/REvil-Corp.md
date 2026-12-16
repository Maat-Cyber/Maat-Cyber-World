# REvil Corp Walkthrough

## Intro
Welcome to the REvil Corp challenge, here is the link to the [room](https://tryhackme.com/room/revilcorp) on TryHackMe.
In this challenge we will use Redline to investigate an artifact, of a compromised system, already captured for us.
### Scenario
**Scenario**: One of the employees at Lockman Group gave an IT department the call; the user is frustrated and mentioned that all of his files are renamed to a weird file extension that he has never seen before. After looking at the user's workstation, the IT guy already knew what was going on and transferred the case to the Incident Response team for further investigation.

**You** are the incident responder. Let's see if you can solve this challenge using the infamous Redline tool. Happy Hunting, my friend!

<br/>

Whenever you feel ready click on "Start Machine" and the machine will appear in "split-view" in your browser.
Let's begin!

<br/>
<br/>

## The Challenge
On the desktop there is a directory called `Analysis File`, we can open it and double click on the first file to load *Redline*.

1. **What is the compromised employee's full name?** <br>
	We can navigate on the left to `Users` here the culprit is the one that last logged in, also the other ones are the default users. <br>
--> REDACTED
<br>

2. **What is the operating system of the compromised host?** <br>
	We go on the `System Information` menu on the left and under "Operating System Information" we can find the Windows version.  <br>
--> REDACTED
<br>

3. **What is the name of the malicious executable that the user opened?** <br>
	Go to the `Timeline` on the left we can see on the 7th entry that an executable file gets downloaded. <br>
--> REDACTED
<br>

4. **What is the full URL that the user visited to download the malicious binary? (include the binary as well)**<br> 
	Same place as Q3. <br>
--> REDACTED
<br>

5. **What is the MD5 hash of the binary?** <br>
	Double clicking on the event we can find the location on the machine `C:\Users\John Coleman\Downloads\WinRAR2021.exe`, we can go on `FileSystem` on the left, and scroll down to locate it, then double click and view the hash. <br>
--> REDACTED
<br>

6. **What is the size of the binary in kilobytes?** <br>
	Still there it also tells us the binary size  and a whole bunch of other info. <br>
--> REDACTED
<br>

7. **What is the extension to which the user's files got renamed?** <br>
	Still under `FileSystem` we can spot a very uncommon extension. <br>
--> REDACTED
<br>

8. **What is the number of files that got renamed and changed to that extension?** <br>
	In the `Timeline` filter the "Summary" colon for entries that ends with the extension we found in Q7, check for duplicates and odd ones. <br>
--> REDACTED
<br>

9. **What is the full path to the wallpaper that got changed by an attacker, including the image name?** <br>
	Here i am looking for an image, JPG, PNG or BMP, wallpapers are also saved in the `AppData` directory, combining this filters we can reach the right file. <br>
--> REDACTED
<br>

10. **The attacker left a note for the user on the Desktop; provide the name of the note with the extension.**<br>
	Back into the `FileSystem` view we can actually find this file in multiple locations. Anyway looking in the Desktop folder for a `.txt` file is quick. <br>
--> REDACTED
<br>

11. **The attacker created a folder "Links for United States" under C:\Users\John Coleman\Favorites\ and left a file there. Provide the name of the file.** <br>
	Still in the same view we can scroll down to locate the line containing this path. <br>
--> REDACTED
<br>

12. **There is a hidden file that was created on the user's Desktop that has 0 bytes. Provide the name of the hidden file.** <br>
	Same thing as the previous questions but this time we need to pay attention at the `Size` column, there is only one file of 0 bytes. <br>
--> REDACTED
<br>

13. **The user downloaded a decryptor hoping to decrypt all the files, but he failed. Provide the MD5 hash of the decryptor file.** <br>
	Again in the `FileSystem` view there is a file called "decryptor.exe" (not exactly written like this), we double click on it to view the info and the hash. <br>
--> REDACTED
<br>

14. **In the ransomware note, the attacker provided a URL that is accessible through the normal browser in order to decrypt one of the encrypted files for free. The user attempted to visit it. Provide the full URL path.** <br>
	Finally we can change view and move to the `Browser URL History` on the left. We can also filter of a keyword such as "decrypt", this gives 3 matches. <br>
--> REDACTED
<br>

15. **What are some three names associated with the malware which infected this host? (enter the names in alphabetical order)** <br>
	We can take the file hash of the "decryptor" and do a search on VirusTotal, and who could have guessed it, one of the names is the tile of this challenge. <br>
--> REDACTED

<br/>
<br/>

Congratulations, you have successfully you have successfully investigated all the logs and artifacts using *Redline* and uncovered the ransomware activity on the system.

Hope you had fun following along and completing the challenge.

Catch you in the next CTF 😃 


