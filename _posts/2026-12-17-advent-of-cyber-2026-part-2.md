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
| Rooms covered so far | Days 13–16 |

Advent of Cyber also runs a Side Quest next to the daily rooms. TryHackMe's event rules ask players not to share Side Quest questions or hints while the competition is on, so I am holding those writeups back and will publish them once the event is over.

## Day 13 — Neighbourhood Watch

Day 13 shows a small slice of SOC work. It puts a short alert queue in front of you in McSkidy's SOC. An event log keeps moving, one alert needs to be analysed and correlated with what is around it, and the task is to decide which parts matter for an escalation, write them into a hand-off and pass the alert on for investigation.

On the way, the room walks through the terms in short form: SOC, SIEM, logs, detection rules, alerts, incidents. Its picture of the chain is the part I took with me. Thousands of events happen each day, a detection rule turns a handful of them into alerts, and only what an analyst can prove becomes an incident.

<img src="/assets/img/posts/advent-of-cyber-2026-part-2/advent-of-cyber-2026-part-2_01.png" width="700" alt="The room's diagram of event, alert and incident: a device records an action, a detection rule flags it, and analyst judgement decides whether it is a confirmed problem">

The role of the analyst sits in the middle of that chain, between the alert and the investigation. The job is to close the false positives and to pass real or suspicious activity on to someone who can investigate it further.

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

The lab shows what an infostealer does with a browser. The room says an infostealer takes the saved passwords out of the browser's database so they can be cracked later. The script on the machine is full of comments saying it only illustrates this, and that it is a decryption routine at its core. I ran it and it listed the saved logins of the demo browser with site, username and password. I am not showing the output or the script here. The room's point is that a real infostealer works unnoticed, while the demo prints its result so you can see it.

The room's countermeasures are short. A password manager holds long, random passwords, and you only remember one master password. MFA means that even if one way in is compromised, the attacker still lacks the other factor, a code on the phone or a physical key. And awareness: when something valuable is handed to you for free, stop and ask why.

## Day 15 — Who Turned Out the Lights?

Day 15 is network traffic analysis in Wireshark. The room starts with the basics: what an IP address is, what protocols like HTTP, DNS and TCP are, and why all of it ends up in a packet capture. I had already done several Wireshark rooms, so for the GUI part with the training capture I applied a few filters and filled in the answers.

The second capture, `blackout.pcap`, is the actual task, and the questions are kept simple on purpose. The User-Agent I could read straight out of the HTTP packets. For the page that was used for the blackout I searched the packet details for a string. The room suggests words like grid, power or offline, and searching for `offline` led me to a request on an `/admin` path.

Next came the question of which credentials were used. Here it helps that the traffic is plain HTTP. The request carried them in an Authorization header, and Wireshark lists them under Tools → Credentials, so there was nothing to crack. I looked it up afterwards: the Authorization header here is HTTP Basic authentication, which as I understand it is only the username and password base64-encoded. That is the same encoding-is-not-encryption point as on Day 9.

<img src="/assets/img/posts/advent-of-cyber-2026-part-2/advent-of-cyber-2026-part-2_05.png" width="700" alt="Wireshark with blackout.pcap open: a Find in packet details for the string offline, the Credentials window listing two HTTP Basic entries, and the packet details of the selected POST request; user name, credentials, header values and User-Agent pixelated">

The last question points at following the streams. The thieves also abuse an IDOR, the same weakness as Day 9. They iterate through the id parameter of a check-in request, one number after the other, and one of the values returns the flag. I did the same thing by hand on Day 9, in the browser. In the packet list of this capture, one of the requests stands out: its response is a different size than the responses of all the others.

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

## Lessons Learned

- The Day 13 hand-off lists what the evidence supports and says plainly what is not proven yet. I want to write my own notes that way.
- On Day 15 the IDOR from Day 9 showed up from the capture side, as a run of requests that differ only in the id, with one response in a different size. I had only seen it from the browser before.
- On Day 16 my first `cut` printed an IP address where the third account should have been, because that account's lines have a different layout. I widened the fields instead of trusting the first output.
- Still open for me: who or what made the unapproved connection on Day 13. The room says the next Blue Team lesson follows that lead, so I will read on there.

## Defensive Takeaways

- In Day 13, the maintenance schedule is what separated the expected generator alert from the one that needed escalation. As the room shows it, knowing what is normal for a host helps close false positives, and the hand-off lists what is proven and what is not.
- In Day 14, the room's advice is to be careful what you download and where from: compare the published file hash with the downloaded file, and be wary of software that is too good to be true. It lists a password manager and MFA as countermeasures; with MFA, a stolen password alone is not enough.
- In Day 15, the credentials crossed the network in clear HTTP, so anyone with the capture could read them. As I understand it, TLS would have kept them off the wire. For the IDOR on the check-in id, the Day 9 point applies: the server has to check whether the requester may see that record.
- In Day 16, the failed attempts and the accepted logins both came from the same internal address in `auth.log`. I did not check how the failures against the existing account line up in time with the logins. In this lab the current log file showed only my own session, so the rotated files had to be searched too, and `/etc/passwd` showed which of the attacked names are real accounts.

## References

- [TryHackMe — Advent of Cyber 2026](https://tryhackme.com/adventofcyber)
- [TryHackMe Room — Neighbourhood Watch](https://tryhackme.com/room/socfundamentals-aoc2026-ta70kvk9k1)
- [TryHackMe Room — The Pickpocket](https://tryhackme.com/room/malwareawareness-aoc2026-593d0b1e31)
- [TryHackMe Room — Who Turned Out the Lights?](https://tryhackme.com/room/networktrafficanalysis-aoc2026-f9nsphgbrg)
- [TryHackMe Room — Footprints in the Snow](https://tryhackme.com/room/loganalysis-aoc2026-84rlodr7fx)
- [Cloudflare Radar — *sshole](https://radar.cloudflare.com/de-de/zero-wire/sshole)
