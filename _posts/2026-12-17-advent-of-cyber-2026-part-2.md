---
title: TryHackMe — Advent of Cyber 2026 (Part 2)
date: 2026-12-17 05:00:00 +0100
categories:
  - Writeups
  - TryHackMe
tags:
  - advent-of-cyber
  - aoc2026
  - soc
  - malware
  - network-traffic-analysis
  - wireshark
  - log-analysis
image:
  path: /assets/img/posts/advent-of-cyber-2026-part-2/cover.png
  alt: Advent of Cyber 2026 Part 2
---

This is the second part of my writeup of TryHackMe's Advent of Cyber 2026, with a new room unlocking every day from 1 December, 24 in total. It picks up at Day 13; the first days are in [Part 1](/posts/advent-of-cyber-2026/). Like Part 1, this part grows as I work through the days. The table shows how far it goes.

| Field | Details |
|-------|---------|
| Platform | TryHackMe |
| Event | Advent of Cyber 2026 |
| Rooms covered so far | Days 13–20 |

Advent of Cyber also runs a Side Quest next to the daily rooms. TryHackMe's event rules ask players not to share Side Quest questions or hints while the competition is on, so I am holding those writeups back and will publish them once the event is over.

## Day 13 — Neighbourhood Watch

Day 13 shows a small slice of SOC work. It puts a short alert queue in front of you in McSkidy's SOC. An event log keeps moving, one alert needs to be analysed and correlated with what is around it, and the task is to decide which parts matter for an escalation, write them into a hand-off and pass the alert on for investigation.

On the way, the room walks through the terms in short form: SOC, SIEM, logs, detection rules, alerts, incidents. Its picture of the chain is the part I took with me. Thousands of events happen each day, a detection rule turns a handful of them into alerts, and only what an analyst can prove becomes an incident.

<img src="/assets/img/posts/advent-of-cyber-2026-part-2/advent-of-cyber-2026-part-2_01.png" width="700" alt="The room's diagram of event, alert and incident: a device records an action, a detection rule flags it, and analyst judgement decides whether it is a confirmed problem">

The role of the analyst sits in the middle of that chain, between the alert and the investigation. The job is to close the false positives and to pass real or suspicious activity on to someone who can investigate it further. That triage step is the one I built [sift](/posts/sift/) around, a tool that clusters and prioritises a SIEM export so the alerts worth a closer look surface first.

The example I liked best is the generator. McSkidy opens the maintenance schedule before judging what the generator is doing. An analyst does not always know what normal looks like on a network, and access to a critical host can be completely routine during a planned maintenance window. The same access in the middle of the night, from an unknown IP and maybe an unusual location, should look suspicious. In the room the generator alert was closed because the check matched its schedule. The other one, an unapproved destination contacted three times with the heartbeat stopping right afterwards, went into the hand-off.

The room's summary of the hand-off splits it into what is known (the destination, the three connections, the timing) and what is not proven yet (who or what made the connection, how they reached the controller, what travelled across it). The room's point is that the hand-off records the lead and does not name a cause the evidence cannot support.

<img src="/assets/img/posts/advent-of-cyber-2026-part-2/advent-of-cyber-2026-part-2_02.png" width="700" alt="Two columns from the room: what we have as a lead (unapproved destination contacted, connection made three times, heartbeat stopped straight afterwards, timing recorded) and what is not proven yet for a confirmed incident (who made the connection, how they reached the controller, what travelled across it, whether anything else was affected)">

The closing screen shows how far the room narrowed things down: 2,481 records collected by the SIEM, four events on the controller timeline, two pieces of evidence that mattered, one alert escalated. The cause stays open on purpose. The room says the next Blue Team lesson follows this lead, so I will find out there.

<div style="width:700px;max-width:100%;aspect-ratio:823/360;overflow:hidden"><img src="/assets/img/posts/advent-of-cyber-2026-part-2/advent-of-cyber-2026-part-2_03.png" style="width:100%;max-width:none;margin:-23.09% 0 0 0" alt="Final screen of the Wareville Watch investigation console: the expected generator alert closed because it matched its schedule, the grid alert escalated, the cause marked as unknown"></div>

What I like about defensive security is that it is detective work: you look for clues, connect single events and uncover an incident, based on facts and with documentation. That is what the logs are for.

## Day 14 — The Pickpocket

Day 14 is a malware awareness room, with a small lab at the end where a demo infostealer runs on the machine. The room first explains what malware is, short for malicious software, and how the kinds differ. Its table gives each one an everyday comparison, and the infostealer is the pickpocket going through your pockets unnoticed, which is where the room's name comes from.

<img src="/assets/img/posts/advent-of-cyber-2026-part-2/advent-of-cyber-2026-part-2_04.png" width="700" alt="The room's table of malware types with a plain-English description and an everyday analogy: virus, worm, trojan, ransomware, spyware or infostealer, and adware">

The section "no such thing as free software" makes the point that if an offer looks too good to be true, it probably is. It is about what you download and where you download it from. Official sites publish file hashes, and comparing that value with the one of the downloaded file tells you whether something is wrong: if they differ, the file is not the one that was published.

The lab shows what an infostealer does with a browser. The room says an infostealer takes the saved passwords out of the browser's database so they can be cracked later. I had seen the aftermath of exactly that in [New Hire, Old Artifacts](/posts/newhireoldartifacts/), where a browser cookie thief showed up in a machine's Sysmon logs. The script on the machine is full of comments saying it only illustrates this, and that it is a decryption routine at its core. I ran it and it listed the saved logins of the demo browser with site, username and password. I am not showing the output or the script here. The room's point is that a real infostealer works unnoticed, while the demo prints its result so you can see it.

The room's countermeasures are short. A password manager holds long, random passwords, and you only remember one master password. MFA means that even if one way in is compromised, the attacker still lacks the other factor, a code on the phone or a physical key. And awareness: when something valuable is handed to you for free, stop and ask why.

## Day 15 — Who Turned Out the Lights?

Day 15 is network traffic analysis in Wireshark. The room starts with the basics: what an IP address is, what protocols like HTTP, DNS and TCP are, and why all of it ends up in a packet capture. I had already done several Wireshark rooms — [Overpass 2](/posts/overpass2/) and [h4cked](/posts/h4cked/) both hand you a PCAP of an attack to reconstruct — so for the GUI part with the training capture I applied a few filters and filled in the answers.

The second capture, `blackout.pcap`, is the actual task, and the questions are kept simple on purpose. The User-Agent I could read straight out of the HTTP packets. For the page that was used for the blackout I searched the packet details for a string. The room suggests words like grid, power or offline, and searching for `offline` led me to a request on an `/admin` path.

Next came the question of which credentials were used. Here it helps that the traffic is plain HTTP. The request carried them in an Authorization header, and Wireshark lists them under Tools → Credentials, so there was nothing to crack. I looked it up afterwards: the Authorization header here is HTTP Basic authentication, which as I understand it is only the username and password base64-encoded. That is the same encoding-is-not-encryption point as on Day 9.

<img src="/assets/img/posts/advent-of-cyber-2026-part-2/advent-of-cyber-2026-part-2_05.png" width="700" alt="Wireshark with blackout.pcap open: a Find in packet details for the string offline, the Credentials window listing two HTTP Basic entries, and the packet details of the selected POST request; user name, credentials, header values and User-Agent pixelated">

The last question points at following the streams. The thieves also abuse an IDOR, the same weakness as Day 9 and the [IDOR room](/posts/idor/) I started out with. They iterate through the id parameter of a check-in request, one number after the other, and one of the values returns the flag. I did the same thing by hand on Day 9, in the browser. In the packet list of this capture, one of the requests stands out: its response is a different size than the responses of all the others.

<div style="width:700px;max-width:100%;aspect-ratio:3/1;overflow:hidden"><img src="/assets/img/posts/advent-of-cyber-2026-part-2/advent-of-cyber-2026-part-2_06.png" style="width:100%;max-width:none;margin:-11.43% 0 0 0" alt="Wireshark packet list of blackout.pcap: a series of GET requests to the check-in endpoint with increasing ids, each answered with a small JSON response; one response is longer than the rest; the packet details and bytes below the list are pixelated"></div>

Flag: `[redacted]`

## Day 16 — Footprints in the Snow

Day 16 starts with SSH, which is both the way in for legitimate remote access and a way in for someone who should not have it. The room explains the two ways to authenticate. A password is quick and simple but can be brute-forced. Keys are cryptographically stronger but need good key management. The room also mentions a recent vulnerability called \*sshole and links a Cloudflare Radar page on it; the score I read for it was a CVSS of 8.1 as of 17 December 2026. I did not look into the vulnerability itself. The room explains why SSH issues usually score high: access gives a direct command line and code execution, which is what an attacker is after in the end.

The next task covers brute forcing with hydra and why weak passwords are a problem (wordlists, reused passwords, OSINT). Then the lab: the `auth.log` files on the machine.

I first wanted to know whether there had been a brute force at all. `cat /var/log/auth.log` printed only a few lines, and only for my own current SSH session. So the logs had been rotated, and I had to read the rotated files as well, with a wildcard.

```
grep -ie "failed" /var/log/auth.* | uniq | wc -l
```

That gave 1201, so yes. Changing the command slightly showed which accounts were targeted, three names starting with `it-`, and the log lines showed that the attempts came from an internal address, `192.168.130.54`.

This is where I had to correct my own command. I cut the log lines down to the account name with `cut` on one field and counted. The result listed two of the accounts but showed the IP address where the third should have been.

<img src="/assets/img/posts/advent-of-cyber-2026-part-2/advent-of-cyber-2026-part-2_07.png" width="700" alt="Terminal: grep for Failed in the auth logs piped through uniq, cut on field 9 and uniq -c; the counts list two account names and an IP address in place of the third account">

The lines for the third account were formatted differently, so the account name was not in the same field. I widened the cut to several fields (`-f6-9`) and sorted the counts. The output was less tidy but showed all three, and with it I had the answer to that question.

<img src="/assets/img/posts/advent-of-cyber-2026-part-2/advent-of-cyber-2026-part-2_08.png" width="700" alt="Terminal: the same grep with cut on fields 6 to 9, uniq -c and sort -r; most lines read for invalid user followed by an account name, the third account appears in a line of the form for the account name from the internal IP, and one line carries a key fingerprint">

To see which of the three accounts really exists on the machine, I checked `/etc/passwd` with another `grep`:

```
sudo grep -iE 'it-(admin|backup|support)' /etc/passwd
```

It returned a single line.

I wanted to answer the last question in one go. I could have piped one `grep` into another, but I wanted to get a bit more practice with `awk`, so I used that:

```
awk '/it-support/ && /Accepted/' /var/log/auth.* | tail -n 5
```

<img src="/assets/img/posts/advent-of-cyber-2026-part-2/advent-of-cyber-2026-part-2_09.png" width="700" alt="Terminal: awk filtering the auth logs for lines containing it-support and Accepted, tail showing two Accepted password lines from the same internal address about six and a half minutes apart">

Two accepted logins came back from the same internal address, a bit over six minutes apart. The log shows that a password worked. It does not show how the machine at that address got there or what it did after logging in. I did not go further in this room.

## Day 17 — Unwrap the Evidence

Day 17 is digital forensics. The room frames it as examining a file the way a detective looks at a crime scene, reading what was left behind and what someone tried to hide. It worked through four things on a single file: how a computer actually recognises a file, repairing a broken one by hand, reading the metadata a file keeps about itself, and pulling out data hidden inside it.

The first part is magic bytes. The start of a file is a kind of ID card, a few bytes that say what the file really is, regardless of its extension. The room gives a short table.

| File type | Magic bytes (hex) | Readable marker |
|-----------|-------------------|-----------------|
| JPEG image | `FF D8 FF` | JFIF / Exif |
| PNG image | `89 50 4E 47` | PNG |
| PDF document | `25 50 44 46` | %PDF |
| ZIP archive | `50 4B 03 04` | PK |

If the magic bytes are damaged, the system cannot read the file, but you can often repair them. The task file was `grid_dump`. `file grid_dump` just called it `data`, and `xxd grid_dump | head -2` showed the first bytes were zeros, even though the readable marker a bit further along said `JFIF`. So it was meant to be a JPEG, but the first bytes did not match.

<img src="/assets/img/posts/advent-of-cyber-2026-part-2/advent-of-cyber-2026-part-2_10.png" width="700" alt="Terminal: file grid_dump reports the file as data, and xxd of the first two lines shows the opening bytes are zeros while the readable marker JFIF appears later in the line">

I fixed that in a hex editor. On my own Kali machine I like ImHex; on the lab machine the room uses `hexedit`. I changed the first bytes to `FF D8 FF`, the JPEG magic bytes.

<img src="/assets/img/posts/advent-of-cyber-2026-part-2/advent-of-cyber-2026-part-2_11.png" width="700" alt="hexedit open on grid_dump: the first bytes at offset 0 selected for editing, with the hex and ASCII panes side by side">

After that, `file grid_dump` read it as a JPEG, and it opened in an image viewer: an isometric power plant with "OPERATION-BLACKOUT" written across it.

<img src="/assets/img/posts/advent-of-cyber-2026-part-2/advent-of-cyber-2026-part-2_12.png" width="700" alt="The repaired file opens as a JPEG in an image viewer, an isometric illustration of a power plant with OPERATION-BLACKOUT written across the bottom">

Next I ran `exiftool grid_dump` to read the metadata. A file remembers a lot about itself: this one had timestamps and GPS coordinates. Phone cameras write where a photo was taken into the file, and bigger cameras can add the author and the camera details as well. Reading a file's metadata came up once before, on Day 5 in [Part 1](/posts/advent-of-cyber-2026/), where a PDF's author field handed over a username; this time it was a photo's location.

<img src="/assets/img/posts/advent-of-cyber-2026-part-2/advent-of-cyber-2026-part-2_13.png" width="700" alt="exiftool output for grid_dump listing the JPEG metadata, including the capture timestamp and GPS latitude, longitude and position">

New to me was reading the GPS straight out in decimal form:

```
exiftool -c "%.6f" -GPSPosition grid_dump
```

That gave `51.507400 N, 0.127800 W`, which is Trafalgar Square in London.

<div style="width:700px;max-width:100%;aspect-ratio:1591/871;overflow:hidden"><img src="/assets/img/posts/advent-of-cyber-2026-part-2/advent-of-cyber-2026-part-2_14.png" style="width:100%;max-width:none;margin:-3.65% 0 0 0" alt="The decimal GPS coordinates from the photo shown on a map, the pin sitting on Trafalgar Square in London"></div>

Then the room points at `strings`, which prints the readable text inside a file. Among it was a filename, `orders.txt`, and a note that handed over the archive's password (`[redacted]`). So something else was packed into the image. `binwalk grid_dump` confirmed it: past the JPEG data sat a Zip archive, encrypted, containing `orders.txt`. Prising hidden content out of a file was the whole point of the [Confidential room](/posts/confidential/) as well, where a QR code sat layered inside a PDF.

I extracted it with `binwalk -e` and unzipped the archive. The password was the one `strings` had already revealed, so there was nothing to crack. Inside, `orders.txt` named the GET Bandits' C2 server and a line about disabling the grid lockout to restore power.

<img src="/assets/img/posts/advent-of-cyber-2026-part-2/advent-of-cyber-2026-part-2_15.png" width="700" alt="Terminal: unzip of the extracted archive inflates orders.txt, and cat orders.txt prints a line naming the GET Bandits C2 server with the address pixelated">

## Day 18 — Homemade

Day 18 is about living off the land, LOLBins for short: binaries that already ship with Windows, signed by Microsoft, that an attacker uses instead of bringing their own malware. The room gives several reasons it works. The binaries are signed and legitimate, so they don't stand out at first glance; signature-based antivirus has nothing to match on a tool it trusts; and because admins run PowerShell, `certutil` or `schtasks` every day, the activity blends into normal noise. If the attack stays in memory, there is also less left on disk afterwards. The room's point is that the question shifts from "is this a malicious file?" to "is this normal behaviour?". It links the [LOLBAS project](https://lolbas-project.github.io/) for Windows and [GTFOBins](https://gtfobins.github.io/) for Linux as catalogues of which built-in binaries can be abused and how.

The scenario starts from ClickFix, a social-engineering trick where the user is talked into running the command themselves. There is no malware file to catch at the door: the person pastes the attacker's command into the Run box and executes it. I had come across ClickFix before in [Invite Only](/posts/invite-only/), where it sat at the start of a Discord-based delivery chain.

<img src="/assets/img/posts/advent-of-cyber-2026-part-2/advent-of-cyber-2026-part-2_16.png" width="700" alt="Windows Run dialog with a pasted command: powershell.exe -nop -w hidden -ec followed by a long base64 string, the dialog noting the task will run with administrative privileges">

Before the lab, the room's table walks through the red flags in a PowerShell command line: `explorer.exe` spawning `powershell.exe`, an `-EncodedCommand` that hides the command from a quick log read, `-w hidden -nop` to keep it silent, and an `IEX (...).DownloadString(...)` that runs code straight from a URL without it ever touching disk.

<img src="/assets/img/posts/advent-of-cyber-2026-part-2/advent-of-cyber-2026-part-2_17.png" width="700" alt="The room's table of PowerShell command-line signals and why each one matters: explorer spawning powershell, EncodedCommand, -w hidden and -nop, and IEX DownloadString">

The lab itself is log analysis. The first question is which process is the parent of PowerShell. From the other TryHackMe rooms I've done, these processes tend to start through a `powershell\v1.0\` path, so I searched the process-creation log (Event ID 1) for that and found a PowerShell call with `-nop -w hidden` and a base64 `-EncodedCommand`. Decoded, it was an `IEX (New-Object Net.WebClient).DownloadString(...)` pulling a stage-2 script from a URL (`[redacted]`). Walking a process's parent-child chain in Sysmon logs was also the method in [New Hire, Old Artifacts](/posts/newhireoldartifacts/).

<img src="/assets/img/posts/advent-of-cyber-2026-part-2/advent-of-cyber-2026-part-2_20.png" width="700" alt="Event Viewer filtered to Sysmon Event ID 1, the Find box searching for powershell\v1.0\, and the matched event showing a PowerShell command line with -nop -w hidden -ec and a long base64 string">

`bitsadmin` showed up in the room's list of download LOLBins next to `curl` and `mshta`. I hadn't heard of it before this room.

The base64 command ran as process ID 2880, so I searched for the children with parent process ID 2880. Two came back: one created a scheduled task for persistence, the other downloaded the stage-2 payload with `certutil`. The scheduled task ran under a deceptive name, set to run on logon and execute `stage2.exe` as `SYSTEM`. The `certutil` download showed up as its own Sysmon event.

<img src="/assets/img/posts/advent-of-cyber-2026-part-2/advent-of-cyber-2026-part-2_18.png" width="700" alt="Sysmon Event 29, File Executable Detected, rule Suspicious / Malicious Exe Download: certutil.exe writing C:\Windows\stage2.exe as SYSTEM, with the file's MD5, SHA256 and IMPHASH listed">

I took the SHA256 of `stage2.exe` from the log and checked it with my own tool [vex](/posts/vex/) against VirusTotal. It came back unknown, nothing listed, which fits a file built only for this room.

<img src="/assets/img/posts/advent-of-cyber-2026-part-2/advent-of-cyber-2026-part-2_19.png" width="700" alt="vex triage of the stage2.exe SHA256 hash: verdict UNKNOWN, 0 of 0 engines, with an error line that the hash was not found in VirusTotal">

The room closes by pointing at Metasploit from the red-team side and the Pyramid of Pain from the blue-team side, the argument being that detecting attacker behaviour is worth more than blocking individual hashes.

## Day 19 — Battle Plan

Day 19 steps away from tools and asks what makes an attack lawful. The framing is what stuck with me: the GET Bandits turn out not to be criminals but testers working under written permission to probe Wareville, and that permission is the whole difference between a pentester and an attacker in the eyes of the law. Before anything is touched, three things have to be fixed in writing — the goal (what the owner actually wants tested), the scope (which systems and actions are in bounds and which are not), and the stop condition (when to stop even when you could keep going).

The room lays the work out as a method where each step answers one question in order: do we have permission, what do we already know, how do we get in, does the path work, what proves the risk, and are we done. Writing the finding up comes after that, as its own step. The two that separate a clean test from an incident are the last pair — proving the risk and knowing when to stop — and the example made that concrete for me. To show that an approved operator account could reach the training controller, pausing its simulated heartbeat for about a minute is reversible and proportionate; deleting a config file would prove the same access but could do real harm. It also showed how a finding is written up (finding, evidence, impact, recommendation, and the limitation of what was not tested), which echoes the Day 13 hand-off and its habit of separating what is proven from what is not.

## Day 20 — Casing the Joint

Day 20 is an nmap room. I've done several nmap rooms before, so the scanning basics were familiar; the part I had not seen before was port knocking at the end.

I started with a default scan of the top 1000 ports, then a full `-p-` sweep of all 65,535. The full sweep took much longer (about 27 seconds against this host versus a second or so), but it turned up a port the quick scan had missed: 1225, filtered. Port 80 served a grid "operations dashboard" with nothing useful on the page itself, until I read the HTML source and found a comment someone had left in: a note that a grid relay was broadcasting on UDP 40311.

The scan seemed to take unusually long when I ran `nmap -sV` against port 8080, so I aborted it and started over with `-v` to see what it was doing. Service detection took about 95 seconds on its own.

A `nc` to port 3000 printed a crew-only banner with a flag in it (`[redacted]`). A UDP scan of 40311 with `sudo nmap -sUVC` returned a "grid relay beacon": it named port 1225 as the locked control channel and gave the knock to open it — ports 24, 12, 2026, hit in that order.

Port knocking was the new part for me. The room described it as a secret sequence of connection attempts, like a knock pattern on a door, that a firewall watches for before it opens another port. I sent the three knocks in order with a chain of fast scans:

```bash
nmap -Pn -n -p 24 MACHINE_IP && nmap -Pn -n -p 12 MACHINE_IP && nmap -Pn -n -p 2026 MACHINE_IP
```

`-Pn` skips host discovery and `-n` skips DNS, so each scan finishes almost instantly and the three knocks land inside the daemon's window; `&&` keeps them in order. After that 1225 went from filtered to open, and a `nc` to it returned the access banner and the second flag (`[redacted]`). I had not run into port knocking before; I'm curious when it will turn up again.

## Lessons Learned

- The Day 13 hand-off lists what the evidence supports and says plainly what is not proven yet. I want to write my own notes that way.
- On Day 15 the IDOR from Day 9 showed up from the capture side, as a run of requests that differ only in the id, with one response in a different size. I had only seen it from the browser before.
- On Day 16 my first `cut` printed an IP address where the third account should have been, because that account's lines have a different layout. I widened the fields instead of trusting the first output.
- On Day 17 I learned a file's real type lives in its first few bytes, not its name, so a file with broken magic bytes can be repaired by hand in a hex editor. Reading the GPS out in decimal with `exiftool -c "%.6f"` was new to me, and so was finding a whole Zip archive hidden past the end of an image with `binwalk`.
- On Day 18 I found the parent of PowerShell by searching the process-creation log for the `powershell\v1.0\` path, then followed the parent process ID to its child processes. `bitsadmin` as a download tool was new to me.
- Before Day 19 I thought of a pentest mostly as the techniques. The room reframed it around the paperwork that comes first — goal, scope, stop condition — and the idea that proof should be the smallest reversible action, not the most dramatic one.
- Day 20 taught me port knocking: a service that opens a port only after it sees a set sequence of connection attempts. I also caught myself aborting a service scan because it felt stuck, then learned with `-v` that `nmap -sV` detection can simply take a minute or two.
- Still open for me: who or what made the unapproved connection on Day 13. The room says the next Blue Team lesson follows that lead, so I will read on there.

## Defensive Takeaways

- In Day 13, the maintenance schedule is what separated the expected generator alert from the one that needed escalation. As the room shows it, knowing what is normal for a host helps close false positives, and the hand-off lists what is proven and what is not.
- In Day 14, the room's advice is to be careful what you download and where from: compare the published file hash with the downloaded file, and be wary of software that is too good to be true. It lists a password manager and MFA as countermeasures; with MFA, a stolen password alone is not enough.
- In Day 15, the credentials crossed the network in clear HTTP, so anyone with the capture could read them. As I understand it, TLS would have kept them off the wire. For the IDOR on the check-in id, the Day 9 point applies: the server has to check whether the requester may see that record.
- In Day 16, the failed attempts and the accepted logins both came from the same internal address in `auth.log`. I did not check how the failures against the existing account line up in time with the logins. In this lab the current log file showed only my own session, so the rotated files had to be searched too, and `/etc/passwd` showed which of the attacked names are real accounts.
- In Day 17 the image carried GPS coordinates that placed where the photo was taken, and a hidden encrypted archive whose password sat in plain text inside the same file. As the room frames it, metadata like location is written automatically, so it is worth stripping before a file is shared. Data tucked in past a file's normal end, which I found here with `binwalk`, is something a defender can look for too.
- In Day 18 every step ran through a signed, built-in Windows binary — PowerShell, `certutil`, `schtasks` — so there is no malicious file and no signature to match. As the room frames it with the Pyramid of Pain, the detection has to sit on behaviour: a base64 `-EncodedCommand` run with `-w hidden`, `certutil` fetching a remote file, or a scheduled task created to run a binary as `SYSTEM` on every logon.
- Day 19 is the defence written from the other side: the test only stayed a test because the scope and stop condition were agreed first and the proof was the smallest reversible action. The weakness it demonstrated, an approved operator account able to interrupt a controller, is the kind of over-privilege worth reviewing, and briefing the operations team before an exercise keeps a paused heartbeat from being read as a real outage.
- In Day 20 two things leaked the way in: an HTML comment on the public dashboard named an internal UDP service, and the control port was hidden behind a knock sequence rather than real access control. Comments like that should not ship on a live page, and port knocking is obscurity, not authentication — the sequence can be replayed by anyone who watches the traffic or reads the beacon that advertises it.

## References

- [TryHackMe — Advent of Cyber 2026](https://tryhackme.com/adventofcyber)
- [TryHackMe Room — Neighbourhood Watch](https://tryhackme.com/room/socfundamentals-aoc2026-ta70kvk9k1)
- [TryHackMe Room — The Pickpocket](https://tryhackme.com/room/malwareawareness-aoc2026-593d0b1e31)
- [TryHackMe Room — Who Turned Out the Lights?](https://tryhackme.com/room/networktrafficanalysis-aoc2026-f9nsphgbrg)
- [TryHackMe Room — Footprints in the Snow](https://tryhackme.com/room/loganalysis-aoc2026-84rlodr7fx)
- [TryHackMe Room — Unwrap the Evidence](https://tryhackme.com/room/digitalforensics-aoc2026-0hl4xr6ed8)
- [TryHackMe Room — Homemade](https://tryhackme.com/room/livingofftheland-aoc2026-c6bd7rx4o6)
- [TryHackMe Room — Battle Plan](https://tryhackme.com/room/offensivefundamentals-aoc2026-b9j7b9y7dh)
- [TryHackMe Room — Casing the Joint](https://tryhackme.com/room/nmap-aoc2026-qd4d569xun)
- [Magic bytes cheatsheet](https://ronaldreeves.com/reference/cheatsheets/magic-bytes-table)
- [LOLBAS Project](https://lolbas-project.github.io/)
- [GTFOBins](https://gtfobins.github.io/)
- [Cloudflare Radar — *sshole](https://radar.cloudflare.com/de-de/zero-wire/sshole)
