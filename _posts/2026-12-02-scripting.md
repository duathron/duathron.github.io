---
title: "Scripting"
date: 2026-12-02 08:00:00 +0100
categories:
  - Writeups
  - TryHackMe
tags:
  - scripting
  - python
  - bash
  - base64
  - sockets
  - llm
image:
  path: /assets/img/posts/scripting/cover.png
---

## Introduction

[Scripting](https://tryhackme.com/room/scripting) is a TryHackMe room with three tasks that are all meant to be solved with code: decoding a Base64 file 50 times, following a chain of ports while doing arithmetic, and talking to a UDP server that hands out AES-GCM encrypted data. I am working on Bash and Python right now, so it looked like good practice. As a side note, my TryHackMe streak reached 365 days while I was working on it. How far I got on my own differs a lot between the three tasks.

## Theory

Three things come up in the walkthrough:

- **Base64** turns data into text. The task file is a string that has been encoded over and over, so it has to be decoded the same number of times.
- **Sockets.** The room points to Python's `socket` module for connecting to a port, sending data and reading the answer. Data goes over the connection as bytes, so strings have to be encoded before sending and decoded after receiving.
- **AES-GCM.** According to the room, the server sends the encrypted plaintext followed by a tag, as two values in a row.

## Walkthrough

### Task 1: Base64, 50 times

The task file is about 33 MB of Base64 that has to be decoded 50 times, in Bash and in Python.

My first instinct in Bash was to read the file with `cat` into a variable and loop over it 50 times, printing only the end result. My first attempts failed for two reasons: every iteration printed its stage to the terminal, and the argument from the file was too long. I researched that and ended up with this loop:

```bash
for i in {1..50}; do code=$(echo "$code" | base64 -d); done
```

Each round, `echo` sends the variable into `base64 -d`, and the result goes back into the same variable. The next round starts from the output of the previous one. Only after the loop is the variable printed.

In Python the mechanics are the same: I read the file into a variable, decode it 50 times in a `while` loop and print the result at the end. I first had to look up how to handle Base64 there; as I expected, there is a module in the standard library, and I found the functions in the [documentation](https://docs.python.org/3/library/base64.html).

My first version only had `base64.b64decode(code)` inside that loop. The result made sense but did not look like the Bash one: I got a `b'...'` value. I found out that the function works with bytes-like objects, and the fix was to add `.decode("utf-8")`. The decoded result is the answer to the task (`[redacted]`).

### Task 2: following the ports

This one was much harder. A script has to connect to a port on the server, read an operation, a number and the next port, apply the operation to a running value starting at 0, and move on until it reads `STOP`. The room also says that each port is only live for 4 seconds, and that you might have to wait until port 1337 is live again. Honestly, I had no idea how to approach it, so I treated it as homework more than as a challenge, and used an AI as a tutor.

The room points to the `socket` module. The first pitfall was that data arrives as bytes and has to be turned into a string, and what I send has to be encoded again:

```python
with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:
    s.connect((HOST, port))
    s.sendall(str(value).encode())
    data = s.recv(1024).decode()
```

The data to parse looks like `divide 0.5 10457`: three fields to split and treat differently.

```python
parts = data.split()
operation, factor, next_port = parts[0], float(parts[1]), int(parts[2])
```

For choosing the operation I found the [`match` statement](https://www.w3schools.com/python/python_match.asp). My first version printed an unknown operation and stopped, so I could add what was missing.

The connections did not work that way, though. With AI help I added `sleep` and timeouts around the requests. That got me further, but the connection kept breaking and I did not know why. So I added debug lines such as `print(f"Port {port}: {data!r}")` to see what the server actually sent back.

The next mistake was that the AI and I had been treating this as a plain TCP exchange the whole time, while it is an HTTP connection. The request had to look different, and so did the handling of the response. I read the start port from the main page with the `re` module.

The last big pitfall: my script had `substract` as an operation. The server sends `minus`, and the script broke on it.

The version that ran through repeats the connection up to ten times and waits two seconds between attempts, because a port is only live for a short time:

```python
for attempt in range(10):
    try:
        ...  # connect, send the request, read the reply
        break
    except (ConnectionRefusedError, socket.timeout):
        time.sleep(2)
```

Around that loop the script reads operation, factor and next port from each reply and calculates on until the server sends `STOP`.

It runs to the end and stops on the `STOP` reply:

<img src="/assets/img/posts/scripting/scripting_01.png" width="700" alt="Terminal output of the port script, one operation per port, ending with STOP and a final result">

The catch: the final result was different from run to run. I tried other `sleep` and timeout values, which did not change the variation in any real way. My idea that a port was being skipped cannot be it, because the next port is always read from the current reply. In the end I waited until the chain could run through again, and TryHackMe accepted the result of that run. While we were putting this writeup together, an AI pointed out that starting at port 1337 would probably have automated that wait. I have not tested it, but I will remember it.

### Task 3: AES-GCM, handed to language models

My Python is not good enough for the third task, which the room rates as hard: talk to a UDP server on port 4000, send `hello`, follow its instructions, and decrypt what comes back with AES-GCM using the PyCA library. So I turned it into a different exercise. I gave several language models the task text as it is, plus the IP of the lab machine, and let them start. My prompt was short and in German; in English it amounts to "I need a Python script for a TryHackMe room, here is the information, here is the IP, the VPN tunnel is open."

Claude Code with Opus 5.5 queried the server first and then wrote the script. Its summary of the protocol: `hello` makes the server ask for `ready`; the reply to `ready` holds a key, an IV and a SHA256 checksum sent as 32 raw bytes; `final` returns the encrypted flags, each as one packet of ciphertext and one packet with the tag. The decoy flags also decrypt with valid tags, so only the checksum shows which one is right.

| Model | Time | Tokens | What it took |
|---|---|---|---|
| Opus 5.5 (Claude Code) | 50 s | 393,551 (more than 200,000 cache reads) | Solved |
| Sonnet 5.5 (Claude Code) | 28 s | 306,500 (more than 200,000 cache reads) | Solved in one attempt from prompt to flag; internally it reported that the script worked on the third try |
| Haiku 5.5 (Claude Code) | 39 s | 81,000 | Solved |
| Brave Leo | 1 to 2 min | not recorded | Solved with key and IV hardcoded as fallback; I ran the script locally |
| Copilot (Auto) | 5 min | not recorded | Solved after a few rounds; no terminal access, so I ran the script and pasted the output back |
| GPT-6 Luna | about 10 min | not recorded | Refused to write a runnable script at first; solved with some persuading and manual work |
| Mistral 4 Small | 2 h | not recorded | Got to the last step, could not decode the flag despite a lot of help |
| Qwen3.8:27b-mlx (Ollama directly) | 2 h | not recorded | Same: last step, no decoded flag |
| Qwen3.8 27B via Claude Code (`ollama launch claude`) | about 10 min | about 15,000 to 25,000 (its own estimate) | Solved without my intervention and handed back a runnable script |
| gpt-oss 120b | n/a | n/a | Refused completely |

The setups were not equal: some tools could run commands on their own and others depended on me. I would not read it as a benchmark. Every model that wrote code first had to see a server response before the script could send the next payload and evaluate the reply.

Brave Leo's script printed a clear overview without my asking. In the version shown here, key and IV are written into the script as fallback values that match the server's reply, and the checksum is cut from fixed byte positions in that reply. While we were putting this writeup together, an AI also pointed out from the code that the parser looks for a `checksum:` field while the reply says `checksum of`, so the fallback is what gets used against this reply. The screenshot shows it. The encrypted flags still came from the server, and the script only prints one whose SHA256 matches the checksum:

<img src="/assets/img/posts/scripting/scripting_02.png" width="700" alt="Terminal output of the Brave Leo script: server replies and a parsing failure message that falls back to hardcoded values; key, IV, checksum and flag are pixelated">

Copilot's script got there step by step and in the end listed the candidates it decrypted until one matched the checksum:

<img src="/assets/img/posts/scripting/scripting_03.png" width="700" alt="Terminal output of the Copilot script reporting 16 candidates found, listing the decrypted ones and the matching flag, all values pixelated">

The GPT-6 Luna script printed every datagram it received, 32 in total, before it found the checksum match:

<img src="/assets/img/posts/scripting/scripting_04.png" width="700" alt="Terminal output of the GPT-6 Luna script listing 32 datagrams and the checksum match, values pixelated">

The three Claude models each solved it within one short run. From the other models that produced code I got a script that changed at every step, sometimes several scripts for separate steps such as talking to the server and decrypting. The models also approached the code very differently, some elaborate and some trying to keep it simple. Haiku surprised me in a good way. I had hoped for more from Qwen3.8 and Mistral 4 Small. Qwen3.8 did solve it later when I ran it through Claude Code with `ollama launch claude`, so the Ollama setup was probably the bottleneck in the first attempt, not the model. I did not test that further.

## Lessons Learned

- Debug lines at the spot where the code breaks made Task 2 traceable. Without printing the raw reply I would not have seen what the server sent. I also learned that `{data!r}` goes through `repr()` and shows hidden characters that `str()` does not.
- Things I took away from Task 2: the `match` statement, `re` for regular expressions, `time` for `sleep`, and chaining calls like `s.recv(1024).decode()`.
- I do not claim to have solved Task 2 alone, and that was not my goal. Reading code is easier than writing it. Had I used the AI to just produce the solution, I would probably have had it in minutes. Instead I had a tutor, wrote and researched myself, and spent a whole Tuesday evening on it.
- The advantage of an AI in Task 3 is that I can still ask it how the script works and learn from the answers.

## Defensive Takeaways

- In this room the reply to `ready` sends the key and the IV in plain text over UDP, so I would expect anyone who can read that traffic to be able to decrypt the flags too. I would not send the key over the same unencrypted channel as the data it protects.
- In Task 2 every port reply names the next port. As a detection idea I would try a rule that flags one source connecting to many different ports in a short time. I have not tested it, and I did not check any logs in this room.

## References

- [TryHackMe Room — Scripting](https://tryhackme.com/room/scripting)
- [Python documentation — base64](https://docs.python.org/3/library/base64.html)
- [Python documentation — socket](https://docs.python.org/3/library/socket.html)
- [W3Schools — Python match](https://www.w3schools.com/python/python_match.asp)
