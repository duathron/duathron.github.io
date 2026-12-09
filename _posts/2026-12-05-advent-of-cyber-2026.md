---
title: TryHackMe — Advent of Cyber 2026 (Part 1)
date: 2026-12-05 05:00:00 +0100
categories:
  - Writeups
  - TryHackMe
tags:
  - advent-of-cyber
  - aoc2026
  - windows-event-logs
  - user-accounts
  - password-security
  - mfa
  - osint
  - phishing
  - social-engineering
  - linux-cli
image:
  path: /assets/img/posts/advent-of-cyber-2026/cover.png
  alt: Advent of Cyber 2026
---

This is TryHackMe's Advent of Cyber 2026, with a new room unlocking every day from 1 December, 24 in total. I'm writing it up in two or three parts, and this first part grows as I work through the days. The table shows how far it goes.

| Field | Details |
|-------|---------|
| Platform | TryHackMe |
| Event | Advent of Cyber 2026 |
| Rooms covered so far | Days 1–9 |

Advent of Cyber also runs a Side Quest next to the daily rooms. TryHackMe's event rules ask players not to share Side Quest questions or hints while the competition is on, so I am holding those writeups back and will publish them once the event is over.

## Day 1 — Who's Home?

The first room is a small interactive desktop. The task is to find the account on the machine that should not be there.

Some of it was easy to read off. The "Employee of the Month" was named in an HR mail in the inbox. The new intern was welcomed on the notice board, and the account creation also shows up in the Security log as event ID 4720 ("A user account was created"). I filtered the log for 4720 and got three events.

One of them created an account no one had mentioned. Its name did not appear anywhere else, not in a mail and not on the notice board. The event also showed who created it: `Administrator`, not the IT lead from the story. And in Local Users and Groups, that account sat in the Administrators group.

<img src="/assets/img/posts/advent-of-cyber-2026/advent-of-cyber-2026_01.png" width="700" alt="Event Viewer filtered on event ID 4720 with three account creations; the selected event shows a new account created by Administrator, and the Administrators group lists it as a member; account names pixelated">

That made it the compromised account for me. The inbox also held a mail that promised a fully paid December off, with a "Claim My December" button. Hovering over it showed the link target, a domain that is not the company's own.

<img src="/assets/img/posts/advent-of-cyber-2026/advent-of-cyber-2026_02.png" width="700" alt="Mail inbox with an offer to claim a paid December; hovering the Claim My December button shows a link to tbfc-holiday-rewards.example; names pixelated">

Disabling that account in its properties ended the room.

<img src="/assets/img/posts/advent-of-cyber-2026/advent-of-cyber-2026_03.png" width="700" alt="Properties of the suspicious account with Account is disabled ticked and a confirmation dialog; account name and flag pixelated">

Flag: `[redacted]`

## Day 2 — Key Under the Mat

Day 2 is an explainer room about weak passwords and why they are weak. The main points the room makes: a password should be long and random, and when in doubt, length gives the bigger advantage.

<img src="/assets/img/posts/advent-of-cyber-2026/advent-of-cyber-2026_04.png" width="700" alt="Diagram from the room: seeking comfort leads to patterns, and the most common errors are keyboard patterns, personal data, dictionary words, poor storage and password reuse">

The examples in the room were clear. `password` falls to a dictionary, `qwerty` is a keyboard walk, and `Fluffy99` is built from personal information. On the other side: four unrelated words strung together, a random mix of numbers, letters and symbols, and even a 16-character string of only letters, as long as the letters are random.

The room then adds two more layers. MFA protects an account even after the password has leaked, with the three factors something you know (password, PIN), something you have (authenticator app, phone) and something you are (fingerprint). A password manager makes random passwords practical, because only the master password has to be remembered. The flip side is that a compromised password manager is a much bigger problem. 1Password, which the room mentions, recently [had a security incident](https://1password.com/blog/update-on-nov-2026-security-incident); according to their update it did not affect users' vault data. A residual risk always stays. The goal is to keep it as small as possible.

The last task is a split-screen game with three short missions, The Break-In, The Stalker's Notebook and The Spare Key. Together they show what makes a password strong, how weak passwords get guessed, and how MFA helps, especially against credential stuffing.

<img src="/assets/img/posts/advent-of-cyber-2026/advent-of-cyber-2026_05.png" width="700" alt="PASSSEC game menu with three cleared missions, The Break-In, The Stalker's Notebook and The Spare Key; the flags are pixelated">

The Stalker's Notebook was the most interesting one for me. You play the attacker, tap through a public social media profile, and every harmless post turns into a password guess: the dog's name, the birth year, the favourite team, the city. It shows in a very simple way how attackers gather information about a target through OSINT and use it against them. Here it goes straight into a wordlist, but the same information can be used for much more, spearphishing for example. Spending some time with OSINT made me realise how much data protection actually matters and why it should be taken seriously.

<img src="/assets/img/posts/advent-of-cyber-2026/advent-of-cyber-2026_06.png" width="700" alt="The Stalker's Notebook: a public profile with four posts on the left and the attacker's guess list built from them on the right">

Flags: `[redacted]`

## Day 3 — Gone Phishing

Day 3 is about phishing, obviously. Task 1 opens with a button at the top right, "You've won a prize!". That already sounded like phishing. It opened a split screen: I had won an iPhone worth about $2,000 and had 47 minutes to claim it, with a "Mark as spam" button next to the claim button.

<img src="/assets/img/posts/advent-of-cyber-2026/advent-of-cyber-2026_07.png" width="700" alt="Fake TryHackMe prize draw: an iPhone 17 Pro Max worth 1,999 dollars, a claim countdown of 47 minutes, a red claim button and a Mark as spam button">

Having grown up with the internet, I did not need long to call it spam. But hovering over the claim button showed no link. So to be sure, I opened the developer tools and looked at the elements. Each button only reveals a hidden container with text on click. The hidden container behind the claim button starts with "That was a phishing attempt!". I think it is a nice and simple way to bring people with little exposure to the topic into it. The following tasks then explain how to spot phishing.

<img src="/assets/img/posts/advent-of-cyber-2026/advent-of-cyber-2026_08.png" width="700" alt="Browser developer tools on the prize page: both buttons call a show function, and the hidden claim container explains that it was a phishing attempt">

People used to laugh about mails from Nigerian princes who wanted to give away their fortune, if you only sent your bank details. Social engineering looks different today. The room points to a case involving Google and Facebook, where a man was sentenced for [stealing over $120 million](https://www.justice.gov/usao-sdny/pr/lithuanian-man-sentenced-5-years-prison-theft-over-120-million-fraudulent-business) with a business email scheme. And earlier this year SECUINFRA wrote about [deepfake attacks and AI in social engineering](https://www.secuinfra.com/en/techtalk/detecting-deepfake-attacks-how-ai-is-changing-social-engineering/). The room makes the point that spotting phishing has become harder, but the basic patterns stay the same, because they target people: target, bait, hook, payoff. It also briefly hints at the [hacking around the 2016 US election](https://edition.cnn.com/us/2016-presidential-campaign-hacking-fast-facts).

The red flags the room lists:

1. Real sender versus display name
2. Lookalike domains
3. Masked links
4. Urgency and pressure
5. Generic greetings

Hovering over links is something I picked up back in the 1990s. I don't know how often I had to reinstall Windows 95 or 98 back then, probably because one wrong click on the wrong website had made the system unusable.

The room ends with a short test where you classify mails as phishing or not. Straightforward.

<img src="/assets/img/posts/advent-of-cyber-2026/advent-of-cyber-2026_09.png" width="700" alt="Result screen of the phishing test, You Held The Line; the flag is pixelated">

Flag: `[redacted]`

## Day 4 — /home Alone

Day 4 drops you into a Linux shell in a split screen. It is a warm-up room: get comfortable moving around and reading things from the terminal. The tasks walk through the basics, `ls` and `cd` to move around, `hostname` to see where you are and `cat` to read a file, plus two I reach for less often, `systemctl` to look at a running service and `lsb_release` for the system version.

The last task hands you a shell script and asks you to page through it with `cat` piped into `less` to find a flag hardcoded somewhere inside. I saved myself the scrolling and grepped for the flag format instead:

```
grep "THM{" call-ecto1.sh
```

That printed the line straight away. Not the intended route, but the flag was sitting in plain text in the script, so one grep was enough.

<img src="/assets/img/posts/advent-of-cyber-2026/advent-of-cyber-2026_10.png" width="700" alt="Terminal: grep for the THM flag format in the shell script returns the hardcoded flag line; the flag is pixelated">

Flag: `[redacted]`

## Day 5 — Open House

Day 5 is an OSINT room built around a fictional local paper, the Wareville Gazette. The point it makes is how little effort it takes to pull public information together into a profile of one person.

I started on the paper's Our Team page, which lists every staff member with their role and work email.

<img src="/assets/img/posts/advent-of-cyber-2026/advent-of-cyber-2026_11.png" width="700" alt="The Wareville Gazette Our Team page: a table of staff names, roles and gazette.thm email addresses">

Then I checked `robots.txt`, out of habit. It disallowed `/archive/`, which is the kind of entry that is meant to keep a page out of search results but also points you straight at it.

<img src="/assets/img/posts/advent-of-cyber-2026/advent-of-cyber-2026_12.png" width="700" alt="robots.txt with User-agent star, Allow slash and Disallow slash archive slash">

The archive held a PDF, an annual report that on its own does not say much. The interesting part is the metadata. Running `pdfinfo` on it showed the author as `jfrostwood`.

<img src="/assets/img/posts/advent-of-cyber-2026/advent-of-cyber-2026_13.png" width="700" alt="pdfinfo output for the annual report PDF, showing the Author field set to jfrostwood along with title, creator and dates">

Back on the team page that username lines up with the Features Editor. So from a public PDF and a staff list I had a name, a role, an email and a username in a couple of minutes. `exiftool` would have shown the same author field. That is the whole lesson of the room: each piece is harmless on its own, and stitching them together is the easy part.

## Day 6 — hLLM Alone

Day 6 is a concept room about how large language models work and what to watch for when you use one. There is no machine and no shell. Everything happens in two in-browser chatbots: ELF, to get a feel for an LLM in general, and AIDE, a SOC assistant built to pick out indicators of compromise.

I handed AIDE a phishing email and it classified it and listed the IOCs it found. It caught the typosquatted sender domain, `warevile.thm` with a letter dropped from the real `wareville.thm`, called out the urgency and the reward as pressure tactics, and pointed at the link going to a different domain than the official site.

<img src="/assets/img/posts/advent-of-cyber-2026/advent-of-cyber-2026_14.png" width="700" alt="AIDE, the SOC chatbot, analysing a phishing email: it flags the typosquatted sender domain, the urgency and reward as pressure, and the lookalike link">

The next part walks you through a harbour exercise with a chain of questions, one after another: what Wareville Harbour is, which services matter most, and how an attacker could go after each of them. The room argues that building it up this way, multi-stage prompting, gets you to a better understanding than jumping straight to the final question. I wanted to see whether that held, so I folded all three stages into a single prompt instead. I got the same content back, only in one block rather than across three turns.

<img src="/assets/img/posts/advent-of-cyber-2026/advent-of-cyber-2026_15.png" width="700" alt="AIDE's reply to a single combined prompt about Wareville Harbour, listing the critical services and how an attacker could exploit each, all in one block">

The last task has you ask the chatbot how to secure the Lighthouse Sensor. Its configuration answer carries the flag.

Flag: `[redacted]`

## Day 7 — Home (Page) Alone

Day 7 is a web basics room. It lays out how a website works from three angles: the rendered page in the browser, the HTML, CSS and JavaScript underneath it, and the HTTP traffic on the network. The whole thing runs in one interactive page with those three views, and every answer it asks for can be read straight out of them, which IP the domain name resolves to, which HTTP status code the response came back with, and which user agent made the request.

Not much was new to me here, but it was a clean way to line the three layers up next to each other.

## Day 8 — Directory Brute-Forcing

Day 8 is about enumeration through directory brute-forcing. I pointed gobuster in dir mode at the lab machine with the `common.txt` wordlist.

```
gobuster dir -u http://10.130.156.94 -w /usr/share/wordlists/dirb/common.txt
```

That turned up an `/admin` directory, a 301 redirect, but it wanted a login I did not have.

<img src="/assets/img/posts/advent-of-cyber-2026/advent-of-cyber-2026_16.png" width="700" alt="gobuster in dir mode with the common.txt wordlist against the lab machine; the results include an admin directory returning a 301 redirect">

The flag I had not used before was `-x env`, which appends `.env` to every word in the list. Running it again that way surfaced a `config.env` the first pass had walked straight past.

```
gobuster dir -u http://10.130.156.94 -w /usr/share/wordlists/dirb/common.txt -x env
```

<img src="/assets/img/posts/advent-of-cyber-2026/advent-of-cyber-2026_17.png" width="700" alt="gobuster re-run with -x env appending .env to each word; the results now include a config.env returning status 200">

The file came back to a plain `curl`, and it held the CMS credentials in clear text.

<img src="/assets/img/posts/advent-of-cyber-2026/advent-of-cyber-2026_18.png" width="700" alt="curl of config.env returning the CMS app name, username and password in plain text; the password is pixelated">

With those I logged into the `/admin` dashboard, and the flag was waiting there.

<img src="/assets/img/posts/advent-of-cyber-2026/advent-of-cyber-2026_19.png" width="700" alt="the Wareville Gazette CMS staff dashboard after logging in as admin, with a flag captured banner at the top; the flag is pixelated">

Flag: `[redacted]`

## Day 9 — Next Door Neighbour

Day 9 is about IDOR, Insecure Direct Object Reference. The setting is the Wareville Gazette subscriber portal again. I logged in and landed on my own account page, McSkidy, subscriber reference 54. The URL that had loaded it was `account.php?user_id=54`.

<img src="/assets/img/posts/advent-of-cyber-2026/advent-of-cyber-2026_20.png" width="700" alt="The Wareville Gazette subscriber portal logged in as McSkidy, subscriber reference 54; the address bar shows account.php?user_id=54 highlighted, with part of the address masked">

That number in the URL is the whole room. I changed it to `user_id=1` and the page handed me somebody else's account, Wendell Barlowe, the Gazette's Head of Security, with his email, delivery address and the private notes on his record. The server had checked that I was logged in, but never that account 1 was mine to see. From there it is manual enumeration: walk the ids one by one and read whatever comes back.

<img src="/assets/img/posts/advent-of-cyber-2026/advent-of-cyber-2026_21.png" width="700" alt="The same portal at account.php?user_id=1 showing a different subscriber's account, Wendell Barlowe, Head of Security, with email, address and private account notes; the portal recovery key in the notes is pixelated">

The same missing check sits behind both requests, and I only notice it when I ask for something that is not mine:

<img src="/assets/img/posts/advent-of-cyber-2026/advent-of-cyber-2026_22.png" width="700" alt="Diagram of the same logged-in user making two requests to the Gazette portal: account.php?user_id=54 returns the user's own account and looks fine, account.php?user_id=1 returns somebody else's account; in both the server checks only that the user is logged in and never whether the account belongs to them">

I walked the ids by hand here because there were only a few of them. On a real target I would not count on that. There is no guarantee the interesting record sits at `user_id=1`, or that the range is small, so I would reach for a tool. My first choice is ffuf. I can hand it a wordlist of numbers from a short script, or use process substitution, which I only came across recently:

```
ffuf -c -w <(seq 0 2000) -u http://TARGET/account.php?user_id=FUZZ -fc 404
```

`seq 0 2000` prints the numbers 0 to 2000, one per line, and `<(...)` passes that straight to ffuf as the wordlist without writing a file to disk. `FUZZ` is the placeholder ffuf swaps for each number, and `-fc 404` drops the not-found responses so only the ids that return an account are left. I did not need it for this room, but it is the step up from clicking one id at a time.

The second task adds a twist. Instead of a plain number, the id in the URL is base64, so `54` turns into `NTQ=`. It looks like it has been locked down, but base64 is encoding, not encryption. I decoded it, changed the number, encoded it again, and the enumeration carried on exactly as before. Obfuscation makes the id harder for a person to read, nothing more. It does not put a check on the server, which is where the actual problem sits.

The room closes by pointing at the standalone [IDOR room](/posts/idor/), which was one of the first rooms I did on TryHackMe and the first writeup I put on this blog.

Flag: `[redacted]`

## Lessons Learned

- Two small things decided Day 1 for me: the name appeared nowhere else, and event 4720 showed the wrong creator. The admin group membership fit that picture.
- The Stalker's Notebook showed me how quickly a few harmless public posts turn into a guess list.
- A fake button without a link target still told me something once I inspected the elements in the developer tools.
- Day 5 showed me how a PDF's author field can hand over a username. The file looked unremarkable until I read its metadata.
- Day 6 pushed multi-stage prompting, so I tested it: I folded all three stages into one prompt and got the same answer back in a single block.
- On Day 8 the `-x env` flag was new to me. Appending `.env` to every word in the list is what turned up the config file the first run had missed.
- Day 9 was IDOR: the portal checked that I was logged in but never that the account I asked for was mine, so changing one number in the URL read someone else's record. Wrapping that id in base64 changed how it looked, not what it did, and it decoded back in one step.

## Defensive Takeaways

- In Day 1, checking who created a new account in event 4720 was what gave the intruder away: `Administrator`, not the IT lead.
- In the same room, the new intern had a welcome on the notice board and the intruder account had nothing. Comparing new accounts with that kind of onboarding trace was enough here.
- MFA helps against credential stuffing, as the last PASSSEC game of Day 2 shows.
- Hovering over the button in the Day 1 mail showed a link to a domain that was not the company's own, before anything was clicked.
- The hardcoded flag in Day 4's script came out with a single `grep`. A secret written in plain text into a readable script is one command away for anyone with shell access.
- In Day 5, stripping document metadata before publishing would have kept the author's username off a public PDF.
- In Day 8, that `config.env` sat on the web root and came back to a plain `curl` with the CMS password in it. A `.env` file should never be reachable over the web, and the password should not have been sitting in it in clear text.
- In Day 9, an authorisation check on the server, whether the logged-in user actually owns `user_id=X`, would have stopped the enumeration at the first foreign id. Base64 on the id is obfuscation, not access control, so it adds nothing to that missing check.

## References

- [TryHackMe — Advent of Cyber 2026](https://tryhackme.com/adventofcyber)
- [TryHackMe Room — Who's Home?](https://tryhackme.com/room/useraccounts-aoc2026-cynuneio91)
- [TryHackMe Room — Key Under the Mat](https://tryhackme.com/room/passwordsecurity-aoc2026-vo0cxhha12)
- [TryHackMe Room — Gone Phishing](https://tryhackme.com/room/phishing-aoc2026-o2380uhfet)
- [TryHackMe Room — /home Alone](https://tryhackme.com/room/linuxcli-aoc2026-h0bct7wopg)
- [TryHackMe Room — Open House](https://tryhackme.com/room/osint-aoc2026-ux3m6ejgdy)
- [TryHackMe Room — hLLM Alone](https://tryhackme.com/room/llmfundamentals-aoc2026-2plxn2049t)
- [TryHackMe Room — Home (Page) Alone](https://tryhackme.com/room/webbasics-aoc2026-hap1rzb4an)
- [TryHackMe Room — Directory Brute-Forcing](https://tryhackme.com/room/directorybruteforcing-aoc2026-x8fj2k4rqp)
- [TryHackMe Room — Next Door Neighbour](https://tryhackme.com/room/idor-aoc2026-SLUG)
- [1Password — Update on the November 2026 security incident](https://1password.com/blog/update-on-nov-2026-security-incident)
- [U.S. Attorney's Office SDNY — Lithuanian man sentenced for theft of over $120 million](https://www.justice.gov/usao-sdny/pr/lithuanian-man-sentenced-5-years-prison-theft-over-120-million-fraudulent-business)
- [SECUINFRA — Detecting deepfake attacks](https://www.secuinfra.com/en/techtalk/detecting-deepfake-attacks-how-ai-is-changing-social-engineering/)
- [CNN — 2016 Presidential Campaign Hacking Fast Facts](https://edition.cnn.com/us/2016-presidential-campaign-hacking-fast-facts)
