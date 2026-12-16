# Biohazard Walkthrough

## Intro
Welcome to the Biohazard challenge, here is the link to the [room](https://tryhackme.com/room/biohazard) on TryHackMe.
This is a web challenge about enumeration and encoding/decoding + some Linux utilities.
It is divided in 4 parts, here is the index:
- [Biohazard Walkthrough](#biohazard-walkthrough)
  - [Intro](#intro)
  - [The Challenge](#the-challenge)
    - [The Mansion](#the-mansion)
    - [The Guard House](#the-guard-house)
    - [The Revisit](#the-revisit)
    - [Underground Laboratory](#underground-laboratory)

Whenever you feel ready click on "Start Machine" and connect using OpenVPN or via the AttackBox.
Let's begin!

<br/>
<br/>

## The Challenge
We can start with a port scan:
```bash
 rustscan -a 10.80.164.212 -r 0-65535  --ulimit 5000 -- -sV -sC
```

It finds 3 open ports:
```
PORT   STATE SERVICE REASON  VERSION
21/tcp open  ftp     syn-ack vsftpd 3.0.3
22/tcp open  ssh     syn-ack OpenSSH 7.6p1 Ubuntu 4ubuntu0.3 (Ubuntu Linux; protocol 2.0)
| ssh-hostkey:
|   2048 c9:03:aa:aa:ea:a9:f1:f4:09:79:c0:47:41:16:f1:9b (RSA)
| ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDM1/tmq8Lrur25evbyyI7/+nxDlhbVbMMiRfz5a0eI7Sq9yODJGCVNMPJGKOwtgA/BlPi7V3TKyYJVeH1QOzP8mPLVgfYom6ovelJiLiR6VrO4dqxx+G3ir+tj/OOSc4MpmdnqCvQKtAeJ4e5bbWakFihXyy14yi++oOzqp2VDlqMNN+d2k0uSAx1rDbngwP3UvRfE1E1TaSYhljnb9kvWRxBABhpdkUjbcRLwxBAQFBm9Vm+yQYPurC9YJ1BUlJzOFesYnbS27bG1vVCcuPQN3YjcljVCXBdd0qIvZdYlez4+mVUcJJh1iWl83sfgo+wZRmfHsedjdL1eWNrkt+ed
|   256 2e:1d:83:11:65:03:b4:78:e9:6d:94:d1:3b:db:f4:d6 (ECDSA)
| ecdsa-sha2-nistp256 AAAAE2VjZHNhLXNoYTItbmlzdHAyNTYAAAAIbmlzdHAyNTYAAABBBNy83txF27peDYxMhrPqfipXwZtBNY9H4fww7f2FRCkt09tEcp5f5BKhOE4cNo033XYpmaowy1r4qgFpIqKjf64=
|   256 91:3d:e4:4f:ab:aa:e2:9e:44:af:d3:57:86:70:bc:39 (ED25519)
|_ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIMhTmk6F06eyLfM0j07nUcnqMqGdgOfFqsp3eLdbwwn0
80/tcp open  http    syn-ack Apache httpd 2.4.29 ((Ubuntu))
| http-methods:
|_  Supported Methods: HEAD GET POST OPTIONS
|_http-server-header: Apache/2.4.29 (Ubuntu)
|_http-title: Beginning of the end
Service Info: OSs: Unix, Linux; CPE: cpe:/o:linux:linux_kernel
```

<br/>

### The Mansion
Let's take a look at the website at `http://10.80.164.212` and in the meantime we start a directory scan in the background:
```bash
gobuster dir -u http://10.80.164.212  -w /usr/share/SecLists/Discovery/Web-Content/common.txt
```

This was a small list, i am sure there are many more directories that it has not detected, but before trying again with a bigger one let's see if analyzing the website by hand we can find them anyway faster.
```
/attic                (Status: 301) [Size: 314] [--> http://10.80.164.212/attic/]
/css                  (Status: 301) [Size: 312] [--> http://10.80.164.212/css/]
/images               (Status: 301) [Size: 315] [--> http://10.80.164.212/images/]
/index.html           (Status: 200) [Size: 692]
/js                   (Status: 301) [Size: 311] [--> http://10.80.164.212/js/]
/server-status        (Status: 403) [Size: 278]
```

In the homepage we find the message:
```
July 1998, Evening
The STARS alpha team, Chris, Jill, Barry, Weasker and Joseph is in the operation on searching the STARS bravo team in the nortwest of Racoon city.
Unfortunately, the team was attacked by a horde of infected zombie dog. Sadly, Joseph was eaten alive.
The team decided to run for the nearby mansion and the nightmare begin..........
```
Here we get the team name:
--> REDACTED

Looking at the page source code we can find `/mansionmain` navigating there:
```
The team reach the mansion safe and sound. However, it appear that Chris is missing
Jill try to open the door but stopped by Weasker
Suddenly, a gunshot can be heard in the nearby room. Weaker order Jill to make an investigate on the gunshot. Where is the room?
```

In the source code we find another directory `/diningRoom/`:
```
After reaching the room, Jill and Barry started their investigation
Blood stein can be found near the fireplace. Hope it is not belong to Chris.
After a short investigation with barry, Jill can't find any empty shell. Maybe another room?
There is an emblem slot on the wall, put the emblem?
```

In the source code we find a base64 encoded string, let's decode it:
```bash
echo "SG93IGFib3V0IHRoZSAvdGV...REDACTED..." | base64 -d
```

This shows "How about the `/teaRoom`", time to visit that one.
There we find this one in `emblem.php`:
--> REDACTED
<br>

It also tells us to go back in the diningRoom and refresh the page, here we can now submit that emblem and we get the message "nothing happens".

In the teaRoom we also find:
```
What the freak is this! This doesn't look like a human.
The undead walk toward Jill. Without wasting much time, Jill fire at least 6 shots to kill that thing
In addition, there is a body without a head laying down the floor
After the investigation, the body belong to kenneth from Bravo team. What happened here?
After a jiff, Barry broke into the room and found out the truth. In addition, Barry give Jill a Lockpick.

Barry also suggested that Jill should visit the /artRoom/
```

The lock pick is `http://10.80.164.212/teaRoom/master_of_unlock.html`:
--> REDACTED
<br>

Time to visit the `artRoom`:
```
A number of painting and a sculpture can be found inside the room
There is a paper stick on the wall, Investigate it? YES
```

Clicking on "YES" we land on `http://10.80.164.212/artRoom/MansionMap.html` where we find a list of all supposedly the rooms/directories:
```
/diningRoom/
/teaRoom/
/artRoom/
/barRoom/
/diningRoom2F/
/tigerStatusRoom/
/galleryRoom/
/studyRoom/
/armorRoom/
/attic/
```

Moving now to the `barRoom` we can submit there the lock pick and get the message:
```
Also, you found a note that written as "moonlight somata", read it? READ
```

Insider there:
```
Look like a music note
NV2XG2LDL5ZWQZLFOR5TGNRSMQ3TEZDFMFTDMNLGGVRGIYZWGNSGCZLDMU3GCMLGGY3TMZL5
```

We can decode this base32 string and get the music flag:
--> REDACTED
<br>

Refreshing the page we can see `http://10.80.164.212/barRoom357162e3db904857963e6e0b64b96ba7/` where we can submit that flag which redirects us to `http://10.80.164.212/barRoom357162e3db904857963e6e0b64b96ba7/barRoomHidden.php` where we can click on "YES" to get the gold emblem:
--> REDACTED
<br>

Refreshing the previous page we can get a form to submit the flag and get the message "rebecca".

If we go back into the dining room and submit that golden emblem we see `http://10.80.164.212/diningRoom/emblem_slot.php` which presents a string `klfvg ks r wimgnd biz mpuiui ulg fiemok tqod. Xii jvmc tbkg ks tempgf tyi_hvgct_jljinf_kvc` which is Vigenere encoded, but since we have the "rebecca" which is probably the key we can decode it using *CyberChef* to get the message:
```
there is a shield key inside the dining room. The html page is called the_great_shield_key
```

We can now view that file visiting `http://10.80.164.212/diningRoom/the_great_shield_key.html` here we get the shield key:
--> REDACTED
<br>

Time to move to `http://10.80.164.212/diningRoom2F/`:
```
Once Jill reach the room, she saw a tall status with a shiining blue gem on top of it. However, she can't reach it
```

In the source code here we find this string `Lbh trg gur oyhr trz ol chfuvat gur fgnghf gb gur ybjre sybbe. Gur trz vf ba gur qvavatEbbz svefg sybbe. Ivfvg fnccuver.ugzy` this is ROT13, again we can restore the original message with *CyberChef*:
```
You get the blue gem by pushing the status to the lower floor. The gem is on the diningRoom first floor. Visit sapphire.html
```

To find the gem we can visit `http://10.80.164.212/diningRoom/sapphire.html` here we get the blue jewel:
--> REDACTED
<br>

Moving to the next room we are now in `/tigerStatusRoom/` here we submit the jewel and get:
```
crest 1:
S0pXRkVVS0pKQkxIVVdTWUpFM0VTUlk9
Hint 1: Crest 1 has been encoded twice
Hint 2: Crest 1 contanis 14 letters
Note: You need to collect all 4 crests, combine and decode to reavel another path
The combination should be crest 1 + crest 2 + crest 3 + crest 4. Also, the combination is a type of encoded base and you need to decode it
```

This is base64 and then base32 encoded:
```bash
echo "S0pXRkVVS0pKQkxIVVdTWUpFM0VTUlk9" | base64 -d | base32 -d
```

Crest 1: RlRQIHVzZXI6IG

Entering now in `/galleryRoom/` we can examine a note containing:
```
crest 2:
GVFWK5KHK5WTGTCILE4DKY3DNN4GQQRTM5AVCTKE
Hint 1: Crest 2 has been encoded twice
Hint 2: Crest 2 contanis 18 letters
Note: You need to collect all 4 crests, combine and decode to reavel another path
The combination should be crest 1 + crest 2 + crest 3 + crest 4. Also, the combination is a type of encoded base and you need to decode it
```

This time is base58 and base32 encoded, which decoded 
Crest 2: h1bnRlciwgRlRQIHBh

Next to `/studyRoom/` here we need an elmet symbol, but we dont have it, so onto the next in `/armorRoom/` where we can submit the shield key and read another note:
```
crest 3:
MDAxMTAxMTAgMDAxMTAwMTEgMDAxMDAwMDAgMDAxMTAwMTEgMDAxMTAwMTEgMDAxMDAwMDAgMDAxMTAxMDAgMDExMDAxMDAgMDAxMDAwMDAgMDAxMTAwMTEgMDAxMTAxMTAgMDAxMDAwMDAgMDAxMTAxMDAgMDAxMTEwMDEgMDAxMDAwMDAgMDAxMTAxMDAgMDAxMTEwMDAgMDAxMDAwMDAgMDAxMTAxMTAgMDExMDAwMTEgMDAxMDAwMDAgMDAxMTAxMTEgMDAxMTAxMTAgMDAxMDAwMDAgMDAxMTAxMTAgMDAxMTAxMDAgMDAxMDAwMDAgMDAxMTAxMDEgMDAxMTAxMTAgMDAxMDAwMDAgMDAxMTAwMTEgMDAxMTEwMDEgMDAxMDAwMDAgMDAxMTAxMTAgMDExMDAwMDEgMDAxMDAwMDAgMDAxMTAxMDEgMDAxMTEwMDEgMDAxMDAwMDAgMDAxMTAxMDEgMDAxMTAxMTEgMDAxMDAwMDAgMDAxMTAwMTEgMDAxMTAxMDEgMDAxMDAwMDAgMDAxMTAwMTEgMDAxMTAwMDAgMDAxMDAwMDAgMDAxMTAxMDEgMDAxMTEwMDAgMDAxMDAwMDAgMDAxMTAwMTEgMDAxMTAwMTAgMDAxMDAwMDAgMDAxMTAxMTAgMDAxMTEwMDA=
Hint 1: Crest 3 has been encoded three times
Hint 2: Crest 3 contanis 19 letters
Note: You need to collect all 4 crests, combine and decode to reavel another path
The combination should be crest 1 + crest 2 + crest 3 + crest 4. Also, the combination is a type of encoded base and you need to decode it
```

Here we need to use from base64 > from binary > from hex and we get
Crest 3: c3M6IHlvdV9jYW50X2h

Now in the `/attic/` we submit the shield again and read the note:
```
After Jill reached the attic, she was instanly attacked by a giant snake
Jill fired at least 10 shotgun shell before the snake retreat
She found another body lying on the ground which belongs to Richard, another STARS bravo member.
In additional, there is a note inside the pocket of the body
```

```
crest 4:
gSUERauVpvKzRpyPpuYz66JDmRTbJubaoArM6CAQsnVwte6zF9J4GGYyun3k5qM9ma4s
Hint 1: Crest 2 has been encoded twice
Hint 2: Crest 2 contanis 17 characters
Note: You need to collect all 4 crests, combine and decode to reavel another path
The combination should be crest 1 + crest 2 + crest 3 + crest 4. Also, the combination is a type of encoded base and you need to decode it
```

Here base58 > hex
Crest 4: pZGVfZm9y...REDACTED...

Combining the 4 crests we get `RlRQIHVzZXI6IGh1bnRlciwgRlRQIHBhc3M6IHlvdV...REDACTED...`:
```bash
echo "RlRQIHVzZXI6IGh1bnRlciwgRlRQIHBhc3M6IHlvdV9jYW5...REDACTED..." | base64 -d
```

And this gives us the ftp credentials:
--> REDACTED

<br/>

### The Guard House 
With the credentials we can now connect to the FTP server:
```bash
ftp 10.80.164.212
```

Here we can `ls` and get all the files:
```
-rw-r--r--    1 0        0            7994 Sep 19  2019 001-key.jpg
-rw-r--r--    1 0        0            2210 Sep 19  2019 002-key.jpg
-rw-r--r--    1 0        0            2146 Sep 19  2019 003-key.jpg
-rw-r--r--    1 0        0             121 Sep 19  2019 helmet_key.txt.gpg
-rw-r--r--    1 0        0             170 Sep 20  2019 important.txt
```

```bash
get important.txt
```

Then on our machine:
```bash
cat important.txt
```

There is a letter:
```
Jill,
I think the helmet key is inside the text file, but I have no clue on decrypting stuff. Also, I come across a /hidden_closet/ door but it was locked.

From,
Barry
```

--> REDACTED

We can now navigate to `http://10.80.164.212/hidden_closet/` here we need to submit the helmet we do not have yet.

We have downloaded 3 images, let's check for any interesting metadata:
```bash
exiftool IMAGE
```

In the comment we can see  this string `cGxhbnQ0Ml9jYW` and  `5fYmVfZGVzdHJveV9`.

Another common thing to do with images in CTFs is to embed files inside, we can check with `steghide` 
```bash
steghide --info 003-key.jpg
```

We can extract the embedded with with *binwalk*:
```bash
binwalk -e 002-key.jpg
```

```bash
cat key-003.txt
```

Here we get another string `3aXRoX3Z...REDACTED`.

Combining the 3 together `cGxhbnQ0Ml9jYW5fYmVfZGVzd...REDACTED` if we decode this base64 string we get:
--> REDACTED

Which is probably the key for the last file, the encrypted one, we can use `gpg` to decrypt it:
```
gpg -d helmet_key.txt.gpg
```

And we finally get the helmet:
--> REDACTED

<br/>

### The Revisit
Time to go back into the `/hidden_closet` here we can finally submit the helmet get redirected to `http://10.80.164.212/hiddenCloset8997e740cb7f5cece994381b9477ec38/` and follow the 2 links to:
- `http://10.80.164.212/hiddenCloset8997e740cb7f5cece994381b9477ec38/wolf_medal.txt` --> REDACTED
- `http://10.80.164.212/hiddenCloset8997e740cb7f5cece994381b9477ec38/MO_DISK1.txt` which contains this string `wpbwbxr wpkzg pltwnhro, txrks_xfqsxrd_bvv_fy_rvmexa_ajk` this is vigenere  but we miss the key at the moment.

We still miss the SSH username, going back on the notes i found that `/studyRoom` was left incomplete because we missed the helmet, we can now got there and submit it.
Here we can click on EXAMINE and a file gets downloaded.

Since it is an archive file we can extract it:
```bash
tar -xf doom.tar.gz
```
```bash
cat eagle_medal.txt
```
--> REDACTED

We can now SSH into the target:
```bash
ssh umbrella_guest@10.80.164.212
```

<br/>

### Underground Laboratory
Inside we can spot an odd hidden directory called `.jailcell`, going inside we find a text file:
```bash
cat chris.txt
```

```
Jill: Chris, is that you?
Chris: Jill, you finally come. I was locked in the Jail cell for a while. It seem that weasker is behind all this.
Jil, What? Weasker? He is the traitor?
Chris: Yes, Jill. Unfortunately, he play us like a damn fiddle.
Jill: Let's get out of here first, I have contact brad for helicopter support.
Chris: Thanks Jill, here, take this MO Disk 2 with you. It look like the key to decipher something.
Jill: Alright, I will deal with him later.
Chris: see ya.

MO disk 2: albert
```

The last line rings a bell, the previously encoded string was on `MO_DISK1.txt` and we missed the key. Trying to decode it with "albert" works and we get the traitor password:
--> REDACTED
<br>

Seems there is a traitor, let's check other users:
```bash
ls -la /home
```

We find `weasker` and `hunter`, in the traitor home there is another text file:
```bash
cat weasker_note.txt
```

```
Weaker: Finally, you are here, Jill.
Jill: Weasker! stop it, You are destroying the  mankind.
Weasker: Destroying the mankind? How about creating a 'new' mankind. A world, only the strong can survive.
Jill: This is insane.
Weasker: Let me show you the ultimate lifeform, the Tyrant.

(Tyrant jump out and kill Weasker instantly)
(Jill able to stun the tyrant will a few powerful magnum round)

Alarm: Warning! warning! Self-detruct sequence has been activated. All personal, please evacuate immediately. (Repeat)
Jill: Poor bastard
```

--> REDACTED
<br>

We can now switch user, since we have found weasker password previously.
```bash
su weasker
```

Check if he can run any command as root:
```bash
suod -l
```

Yep it can run any:
```
User weasker may run the following commands on umbrella_corp:
    (ALL : ALL) ALL
```

We can now get the last flag:
```bash
sudo cat /root/root.txt
```

```
In the state of emergency, Jill, Barry and Chris are reaching the helipad and awaiting for the helicopter support.

Suddenly, the Tyrant jump out from nowhere. After a tough fight, brad, throw a rocket launcher on the helipad. Without thinking twice, Jill pick up the launcher and fire at the Tyrant.

The Tyrant shredded into pieces and the Mansion was blowed. The survivor able to escape with the helicopter and prepare for their next fight.

The End

flag: 3c5794...REDACTED...
```

--> REDACTED

<br/>
<br/>

Congratulations, you have succesfully been through all the rooms, played the investigator and found the traitor and leveraged all the information collected to gain root access back.

Hope you had fun following along and completing the challenge.

Catch you in the next CTF 😃 
