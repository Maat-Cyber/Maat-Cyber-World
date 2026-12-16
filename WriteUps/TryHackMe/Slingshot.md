# Slingshot Walkthrough

## Intro
Welcome to the Slingshot challenge, here is the link to the [room](https://tryhackme.com/room/slingshot) on TryHackMe.
In this challenge we are gonna be analyzing logs with *Elastic* to uncover malivious avtivity on an e-commerce web-server.

### Scenario
Slingway Inc., a leading toy company, has recently noticed suspicious activity on its e-commerce web server and potential modifications to its database. To investigate the suspicious activity, they've hired you as a SOC Analyst to look into the web server logs and uncover any instances of malicious activity.

To aid in your investigation, you've received an Elastic Stack instance containing logs from the suspected attack. Below, you'll find credentials to access the Kibana dashboard. Slingway's IT staff mentioned that the suspicious activity started on **July 26, 2023**.

By investigating and answering the questions below, we can create a timeline of events to lead the incident response activity. This will also allow us to present concise and confident findings that answer questions such as:
- What vulnerabilities did the attacker exploit on the web server?
- What user accounts were compromised?
- What data was exfiltrated from the server?

<br/>

Whenever you feel ready press on "Start Machine" and connect via OpenVPN or by using the AttackBox.
Let's begin!

<br/>
<br/>

## The Challenge
We can reach the Elastic instance by navigating to `http://MACHINE_IP`, then log in with the following credentials: `elastic:raCK0W**BLlW66oNlKAk`.

Once logged-in go to "Discover" and here we can start our log analysis.

The first thing we need to fix is the date filter on the right side, it is currently set to "last 15 minutes" which displays 0 results, since i don't know the events timeline yet as a safe bet you can set something such as "last 100 years", this should cover all the logs that could have been collected for the incident.
<br>

1. **What was the attacker's IP?**
	For this first question a quick win is to check the `transaction.remote_address` field, we can see that every IP address covers around 0.5% to 1% of the traffic, except one which covers 85% of the logs, that's is an obviously suspicious amount, and is worth investigate this one further.
--> REDACTED
<br>

2. **What was the first scanner that the attacker ran against the web server?**
	We can now filter for that value either by clicking on that IP address or with the query:
```
transaction.remote_address: 10.0.2.15
```
A way to spot the tool used for a scan we can look for user agents, there is a field for that called `request.headers.User-Agent`, we can find a bunch of commonly used tools for enumeration, the first one being:
--> REDACTED
<br>

3. **What was the User Agent of the directory enumeration tool that the attacker used on the web server?**
	Of the tools we have just seen, one is used for directory enumeration, it starts with the letter G.
--> REDACTED
<br>

4. **In total, how many requested resources on the web server did the attacker fail to find?**
	When we try to reach a web resource that does not exist we are presented with the famous 404, we can add this in the query: 
```
transaction.remote_address: 10.0.2.15 response.status: 404￼
```
--> REDACTED
<br>

5. **What is the flag under the interesting directory the attacker found?**
	Since to see the flag the page must has existed we can switch to the response code 200, also  we will click on `http.url` to add it as a column. The flag can be found as and the  `flag` URL parameter value.
```
transaction.remote_address: 10.0.2.15 response.status: 200￼
```
--> REDACTED
<br>

6. **What login page did the attacker discover using the directory enumeration tool?**
	Still in the same view as the previous question we can find a login page in the URL.
--> REDACTED
<br>

7. **What was the user agent of the brute-force tool that the attacker used on the admin panel?**
	We have already found this in question 2/3, there we have chosen to submit the tool related to directory scan, here we will submit the one used for brute-forcing.
--> REDACTED
<br>

8. **What username:password combination did the attacker use to gain access to the admin page?**
	Let's now add in the filter the login page we have found in question 6.
```
transaction.remote_address: 10.0.2.15 AND http.url: /admin-login.php 
```
We can notice the header `Authorization:"Basic BASE64_DATA_HERE`, we can copy that encoded data and decode it to restore the credentials:
```bash
 echo "YWRtaW46dGh....REDACTED" | base64 -d
```
--> REDACTED
<br>

9. **What flag was included in the file that the attacker uploaded from the admin directory?**
	Looking at the URLs, previously i have spot the `/admin/upload.php`, also we know that TryHackMe likes to make flags in the format `THM{}` but we don't know where the flag might be, it could be again in an URL parameter, in an header, in the body, so we can build this query:
```
transaction.remote_address: 10.0.2.15 AND http.url: /admin/upload.php*
```
This gives only 2 events, and it turns out it was in the body.
--> REDACTED
<br>

10. **What was the first command the attacker ran on the web shell?**
	In the body of the previous event (for question 9) we can also spot an interesting file name suggesting that the attacker uploaded a web-shell:
```
transaction.remote_address: 10.0.2.15 AND  easy-simple-php-webshell.php NOT request.headers.User-Agent: Mozilla/5.0 (Gobuster)
```
This leaves us with 7 events to check, and who could have guessed which command was the first one...
--> REDACTED
<br>

11. **What file location on the web server did the attacker extract database credentials from using Local File Inclusion?**
	I believe that when scrolling for `http.url` results we had already seen this, anyway we can either find it again by looking at all the URLs or looking for patters of LFI such as `../../` in the URL:
```
transaction.remote_address: 10.0.2.15 AND http.url: *../../*
```
This leaves us with 6 events, only ones contain a database instantly recognizable by the name.
--> REDACTED
<br>

12. **What directory did the attacker use to access the database manager?**
	Looking at the logs, it is really part of Q11 answer...
--> REDACTED
<br>

13. **What was the name of the database that the attacker exported?**
	To export a database in phpmyadmin we use `/export.php`, add this in the query:
```
transaction.remote_address: 10.0.2.15 AND http.url:*/export.php*
```
This shows only 1 result, and the answer can be found looking at the body.
--> REDACTED
<br>

14. **What flag does the attacker insert into the database?**
	Same method as Q13 but for this job `import.php` is needed:
```
transaction.remote_address: 10.0.2.15 AND http.url:*/import.php*
```
--> REDACTED

<br/>
<br/>

## Conclusion
After completing the log investigation, you can present confident findings that an attacker compromised the web server and database. You managed to follow the timeline of events, allowing for a clearer understanding of the incident and actions performed.

In response to this incident, Slingway Inc. should address the identified vulnerabilities promptly to enhance the security of its web server. Furthermore, the company should take appropriate steps to notify affected customers about the data breach and implement proactive security measures to mitigate future attacks.

Your investigation's comprehensive findings and actionable insights will enable Slingway Inc. to mitigate the damage caused by the compromised server, bolster its cyber security posture, and safeguard its customers' trust. Well done!

<br/>
<br/>

Congratulations, you have successfully uncovered all the attacker's steps.

Hope you had fun following along and completing the challenge.
Catch you in the next CTF 😃 
