# Water Bottle Walkthrough

## Intro

Welcome to the Water Bottle challenge, here is the link to the official [room](http://tryhackme.com/room/waterbottle) on TryHackMe.
This  is an easy challenge to test your OSINT skills to find the flag.

### Context
*After returning to my hometown, I needed a water refill from a station I frequently used until 2014, but I've forgotten its name and contact number. I only remember that it is a twelve-digit contact number starting with 63922.
While driving near Boni Avenue, I noticed a new water refilling establishment now stands where the original station used to be. Can you help me find the name and contact number of the original water station?
Flag format:
THM{Water Station name in lowercase + _ + Contact Number}


Let's begin!

<br/>
<br/>

## The Challenge

No machine to start here, everything is done from the browser: search engines, map services and business directories. The whole investigation follows this flow:

```mermaid
flowchart LR
    A[Boni Avenue] --> B[Pinpoint the location] --> C[Find the NEW station] --> D[Track down the ORIGINAL one] --> E[Apply the 12-digit filter] --> F[Flag]
```

<br/>

### Pinpoint the location

The first thing to notice is that `Boni Avenue` is not a common street name, a quick search shows it is a road in **Mandaluyong City**, Metro Manila, Philippines. So the "hometown" of the scenario is Mandaluyong and we can start looking for water refilling stations along Boni Avenue.

Searching for `water refilling station Boni Avenue Mandaluyong` gives us a few candidates for the *new* establishment:

| Station | Address |
|---|---|
| Hydroyal Water Refilling Station | Unit 101 RPM Bldg, 614/616 Boni Ave |
| Aqua Safe - Boni Avenue | 450 Boni Avenue, New Zaniga |
| Water JAM Water Refilling Station | Boni Ave, Plainview district |

We are looking for the one standing exactly where the old station used to be, so let'ss check the Facebook pages and map pins of each of them. The pin of `Water JAM Water Refilling Station` (`14.578967, 121.032311`) drops right on Boni Avenue in the Plainview district, the spot our scenario points to. This is our *new* station.

<br/>

### Track down the original station

Now we need what used to be on that spot. The clue that helps the most is the phone prefix: a twelve-digit number starting with `63922` is nothing more than the Philippine country code `63` followed by a `0922...` mobile number.

Searching for old water stations in Mandaluyong with a `0922` number (or just digging through local business directories and page mirrors) leads us to a `contact.page` mirror of a Facebook page named `Aquabest - Mandaluyong, Boni`:

```bash
https://ph248574-aquabest-mandaluyong-boni.contact.page
```

The page lists the address (`Unit D, Villa Maria Apartment, 31 Mayon Street, Boni, Mandaluyong City`) and the contact numbers:

```bash
63 2 531 6**XX
63 916 414 1**XX
63 922 872 1228**XX
```

`Aquabest` is also a long running water refilling franchise in the Philippines with hundreds of outlets, which fits perfectly with a station "frequently used until 2014".

<br/>

### Assemble the flag

The room asks for a twelve-digit number starting with `63922`, so out of the three numbers above only one fits the format:

```bash
63 922 872 1228 -> 639228721228
```

The flag format wants the station name in lowercase followed by the contact number, so we have everything we need:

--> REDACTED

<br/>
<br/>

Congratulations, you have successfully tracked down the old water station and completed the challenge.

In this new writeups i'm experimenting with flowcharts, let me know if they help you more following through.

Hope you had fun following along and completing the challenge.

Catch you in the next CTF 😃 !
