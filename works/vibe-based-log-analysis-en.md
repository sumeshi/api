# Vibe-Based Log Analysis
Wait, it's all vibes?

## Introduction

Reviewing logs from the systems involved is a common part of **incident investigations**.

The goal is to establish who did what, when, where, why, and how, and use those findings to guide the response.  
In practice, someone tells us, "We've been attacked," and we investigate **whether anything actually happened, when it happened, and what was done**.

This post covers the things that make log investigations painful, and what to do about them.

## What Are Logs?

Records of events and actions in a system or application. Like these.

```log
192.0.2.11 - - [01/Dec/2026:12:34:51 +0900] "GET /index.html HTTP/1.1" 200 4521 "-" "Mozilla/5.0"
192.0.2.11 - - [01/Dec/2026:12:34:52 +0900] "GET /style.css HTTP/1.1" 200 1024 "-" "Mozilla/5.0"
192.0.2.10 - - [01/Dec/2026:12:34:56 +0900] "GET / HTTP/1.1" 200 4521 "-" "${jndi:ldap://example.com/a}"
192.0.2.12 - - [01/Dec/2026:12:34:58 +0900] "GET /favicon.ico HTTP/1.1" 404 196 "-" "Mozilla/5.0"
192.0.2.11 - - [01/Dec/2026:12:35:02 +0900] "POST /login HTTP/1.1" 302 0 "-" "Mozilla/5.0"
192.0.2.11 - - [01/Dec/2026:12:35:03 +0900] "GET /dashboard HTTP/1.1" 200 8192 "-" "Mozilla/5.0"
```

There are all sorts of logs.  
The example above is an Apache HTTP Server access log. It records things like "At this time, this IP address requested this resource."

Other familiar examples include [Windows event logs](https://learn.microsoft.com/en-us/windows/win32/wes/windows-event-log) and [Linux Audit](https://wiki.archlinux.org/title/Audit_framework). Then there are logs from network devices and EDR products. If they're available, I'll look at them.

## Log Analysis Is a Pain

"Logs are meant for humans to read. How hard can it be?" Fair question. But once you start digging into logs, you'll run into all sorts of pain points.

| Pain level | Reason |
| --- | --- |
| **Low** | Volume. Enough to make you want to flip a table. Around 100 GB per machine is nothing unusual. |
| **Medium** | Every log has a different format. The contents and level of detail vary just as much. |
| **High** | You look for information and come up empty. What even is this log? |
| **Critical** | It takes a physical toll. Especially on the eyes. |

Every time I do this, I think: no human should have to do this.

### Low: Too Many Logs

Log volumes can get ridiculous, especially on servers that have been running for a long time.

My reaction to anything under 1 GB is "Nice, that's small." Around 10 GB: "About what I'd expect." Over 100 GB: "That's too much. I'll need to narrow it down."

If 100 GB of logs is hard to picture, those six lines of Apache logs above come to `586 bytes`, including line breaks. Multiply that by about 170 million. At roughly the same line length, it takes **about a billion lines** to reach 100 GB. You've got to be kidding me.

I can't possibly read all of that, so I narrow the scope as follows.

#### Narrowing the Scope

##### 1. Start with a Likely Event Time

If a user tells me something like "There's been a weird icon on my desktop since yesterday," that's a starting point.
But people can misremember things or deliberately lie, so corroborate what they tell you. **Cognitive bias is the biggest trap in this kind of investigation.**

Without that kind of lead, I start with antivirus records or common signs of suspicious activity.

##### 2. Look at What Happened Around It

Suppose I find a suspicious file, `weird_icon.lnk`. I'd ask: **What else was created or modified around its creation, modification, or access times? Are there other files in the same directory?**

A single event often leaves multiple traces through the activity leading up to and following it.  
Keep looking around it, and you may find the next lead.

##### 3. Build a Timeline and Narrow Down the Window

Once I've gathered enough information, I **put it in chronological order to identify a likely time window**.

For example, with a timeline like the one below, December 1 through 5, 2026 would be a reasonable place to focus first.

| Timestamp (JST) | Summary | Source |
| --- | --- | --- |
| 2026/12/01 12:34:56 | Suspicious HTTP request received | Apache Access Log |
| 2026/12/01 12:35:08 | `update.exe` created | $MFT |
| 2026/12/01 12:35:12 | Evidence of `update.exe` execution | Prefetch |
| 2026/12/02 03:12:45 | Communication with an external IP address | Firewall Log |
| 2026/12/03 10:21:09 | New user account created | Windows Event Log |
| 2026/12/04 09:15:32 | `weird_icon.lnk` created | $MFT |
| 2026/12/05, morning | User notices a suspicious icon | User interview |

Using time as a common axis to establish the order of events and investigate possible causal relationships is called **timeline analysis**.  
Of course, two events being next to each other on a timeline doesn't necessarily mean they're related.

At this stage, I still don't know whether these events are related or when the suspicious activity began.  
When looking for other suspicious activity around these events, it helps to leave a margin of a week or even a month before the earliest trace and after the latest one.

If that isn't enough, widen the window.

#### How to Investigate

Early in an investigation, I need to search large volumes of unfamiliar logs repeatedly. For text logs organized into lines, a quick search with `grep` and a few notes is a perfectly good starting point.

[ripgrep](https://github.com/BurntSushi/ripgrep) is useful for searching text files quickly. [ripgrep-all](https://github.com/phiresky/ripgrep-all) is useful when you also want to search inside archives and other file types.

Once the time window is reasonably narrow, you can pull out the log entries for that period.  
Something like this.

```bash
rg '^2026-(11|12)-' example.log > example_2026-11_12.log
```

### Medium: Log Formats

Log formats vary wildly.

Before deciding how to reshape the data, look at what fields exist and what values they contain.  
And what, exactly, counts as one record?

#### Fields

It often isn't obvious from the log what each field represents.  
This example has three IP addresses. Which is the source? Which is the destination?

```
2026/12/01 12:34:56 192.0.2.10 198.51.100.20 203.0.113.30 GET /index.html 200
```

This happens a lot with customized log formats.  
If the configuration is still available, read it to find out what you're looking at. Usually, it isn't.

#### What Counts as One Record?

Sometimes a single event produces multiple records. Linux Audit is one example.

```
type=SYSCALL msg=audit(1796096096.123:842): syscall=257 success=yes items=1
type=CWD msg=audit(1796096096.123:842): cwd="/etc"
type=PATH msg=audit(1796096096.123:842): item=0 name="config.ini"
```

These three records share a timestamp and serial number (`1796096096.123:842`) and together form one event. Searching or extracting individual lines can leave out other records belonging to that same event.

You can also have multiple timestamps in a single record. For example, one line might contain a file's creation, modification, and access times.

When necessary, split that record into separate entries for each type of timestamp.
Just be aware that the data can grow several times larger.

#### Timestamps

If you've worked in software development, you probably know that date and time formats are an absolute nightmare.
Here are just some of the ones you run into.

| Format | Value |
| --- | --- |
| Year/month/day (Japan) | `2026/12/01 12:34:56` |
| Month/day/year (US) | `12/01/2026 12:34:56 PM` |
| Day/month/year (Europe) | `01/12/2026 12:34:56` |
| ISO 8601 (basic format) | `20261201T033456Z` |
| RFC 3339 | `2026-12-01T12:34:56+09:00` |
| Apache | `01/Dec/2026:12:34:56 +0900` |
| BSD Syslog | `Dec  1 12:34:56` |
| Unix time (seconds) | `1796096096` |
| Unix time (milliseconds) | `1796096096000` |
| Unix time (microseconds) | `1796096096000000` |
| Unix time (nanoseconds) | `1796096096000000000` |
| Windows FILETIME | `134405696960000000` |
| Chrome / WebKit Time | `13440569696000000` |
| Apple Cocoa Time | `817788896` |

What am I even looking at?

And then you have to account for time zone offsets.

##### Time Zones

Some logs use UTC (Coordinated Universal Time), while others use local time.  
~~You may also come across GMT (Greenwich Mean Time) notation on older systems.~~

Japan Standard Time (JST) is UTC+9, so the same event on the same machine can appear in different logs with timestamps nine hours apart.

| Timestamp | Date and time in JST |
| --- | --- |
| `2026-12-01T12:34:56Z` | 2026/12/01 21:34:56 |
| `2026-12-01T12:34:56+09:00` | 2026/12/01 12:34:56 |
| `2026-12-01T12:34:56` | Can't tell |

The third one is a real pain. From that value alone, you can't even tell whether it's UTC or local time.

If the product documentation or system settings tell you, great. Otherwise, you have to infer it by comparing timestamps for events recorded in multiple logs, such as a shutdown.

Then there's **daylight saving time**.

In some regions, the UTC offset changes with the season.  
New York, for example, uses UTC-5 during standard time and UTC-4 during daylight saving time.

The clock moves forward an hour when daylight saving time starts and back an hour when it ends.  
That leaves local times that never occur and others that occur twice. Seriously, you've got to be kidding me.

##### Sorting

With some formats, even a simple sort doesn't work the way you want.

This format starts with the day, so a string sort compares **the day before the month or year**. The result: November 30 comes after December 1 and 2.

```
01/Dec/2026:00:00:01
01/Dec/2026:00:00:03
02/Dec/2026:09:15:00
30/Nov/2026:23:59:58
30/Nov/2026:23:59:59
```

And to top it off, there's this. The timestamp isn't even at the beginning of the line.  
It has its own format, too, with a colon between the year and the time.

```
192.0.2.12 - - [30/Nov/2026:23:59:58 +0900] "GET /index.html HTTP/1.1" 200 4521
192.0.2.10 - - [30/Nov/2026:23:59:59 +0900] "GET /login HTTP/1.1" 200 1024
192.0.2.11 - - [01/Dec/2026:00:00:01 +0900] "POST /login HTTP/1.1" 302 0
192.0.2.10 - - [01/Dec/2026:00:00:03 +0900] "GET /dashboard HTTP/1.1" 200 8192
192.0.2.12 - - [02/Dec/2026:09:15:00 +0900] "GET / HTTP/1.1" 200 4521
```

To get these into the right order, you end up with a command like this. Doing that every time the format changes isn't realistic.

```bash
LC_ALL=C sort -k4.9b,4.12bn -k4.5b,4.7bM -k4.2b,4.3bn -k4.14b,4.21b proxy.log
```

#### How to Investigate

At some point, you have to accept that you won't make every field and its meaning consistent across all logs.

My priority is to get the data into a manageable ~~(debatable, I know)~~ format such as CSV, and normalize the timestamp format and UTC offset.

I often write a throwaway Python parser.  
The key is to write any lines it can't parse to a separate file. That helps me spot parser bugs and unexpected log entries.

This parser takes the access logs from the sorting example above.

```python
import csv
import re
import sys
from pathlib import Path
from datetime import datetime, timezone

path = Path(sys.argv[1])
pattern = r'(\S+) (\S+) (\S+) \[(.*?)\] "(\S+) (\S+) (\S+)" (\d{3}) (\d+|-)'

writer = csv.writer(sys.stdout)
writer.writerow([
    "timestamp", "client_ip", "ident", "user",
    "method", "path", "protocol", "status", "bytes"
])

with path.open() as f, path.with_suffix(".errors.log").open("w") as err:
    for line in f:
        try:
            match = re.fullmatch(pattern, line.rstrip())
            if not match:
                raise ValueError("Invalid format")

            ip, ident, user, ts, *rest = match.groups()
            ts = datetime.strptime(ts, "%d/%b/%Y:%H:%M:%S %z")
            ts = ts.astimezone(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ")

            writer.writerow([ts, ip, ident, user, *rest])

        except ValueError:
            err.write(line)
```

The output looks like this. Once you've got this far, aggregation and sorting become much less of a headache.

```csv
timestamp,client_ip,ident,user,method,path,protocol,status,bytes
2026-11-30T14:59:58Z,192.0.2.12,-,-,GET,/index.html,HTTP/1.1,200,4521
2026-11-30T14:59:59Z,192.0.2.10,-,-,GET,/login,HTTP/1.1,200,1024
2026-11-30T15:00:01Z,192.0.2.11,-,-,POST,/login,HTTP/1.1,302,0
2026-11-30T15:00:03Z,192.0.2.10,-,-,GET,/dashboard,HTTP/1.1,200,8192
2026-12-02T00:15:00Z,192.0.2.12,-,-,GET,/,HTTP/1.1,200,4521
```

Generative AI can write a parser in no time, but be careful about leaking information by feeding it raw logs. Just describe the format, and it should give you something usable.

### High: You Can't Find Any Answers

I often hear, "We've never investigated these logs before and don't have the expertise (so please do it for us)."  
My first thought is, "Well, neither have I..." But there are still things I can do.

In forensic work, many of the artifacts I encounter are ones I've never seen before.

#### What Logs Are Written For

Application logs often record internal details like "function X was called." Working out what that means and what might have happened takes some hypothesis-building and testing.

This is especially common in end-user applications: the logs may be written for developers or support staff, with no expectation that users will read them.

Take this, for example.

```
12/03-09:43:12.180821 140253980714752 DBG Filesystem notification. Root: Documents Path: report.xlsx [fs.cpp:792]
12/03-09:43:12.180842 140253980714752 DTL Scanning: /home/user/MEGA/Documents/report.xlsx in=0 full=0 l=(NULL) [sync.cpp:1266]
12/03-09:43:12.180913 140253980714752 DBG New localnode. Parent: Documents [sync.cpp:1654]
12/03-09:43:12.181052 140253980714752 DBG Saving LocalNode database: additions=1 deletions=0 [sync.cpp:953]
12/03-09:43:12.181094 140253980714752 DBG DB transaction BEGIN /home/user/.local/share/MEGAsync/statecache12_ID3.db [sqlite.cpp:309]
12/03-09:43:12.181283 140253980714752 DBG DB transaction COMMIT /home/user/.local/share/MEGAsync/statecache12_ID3.db [sqlite.cpp:321]
12/03-09:43:12.184021 140253980714752 DTL syncops: 1100 [megaclient.cpp:2721]
12/03-09:43:12.184062 140253980714752 DBG Running syncdown on demand [megaclient.cpp:2876]
12/03-09:43:12.392816 140253980714752 DBG Unsynced remote node in syncdown: /Documents/report.xlsx Nsize: 48256 Nmtime: 1796258500 Nhandle: bX9kT2pL [megaclient.cpp:12740]
12/03-09:43:12.392891 140253980714752 DBG LocalNode is newer: report.xlsx LNmtime: 1796262100 Nmtime: 1796258500 [megaclient.cpp:12628]
12/03-09:43:12.393024 140253980714752 DBG Running syncup on demand [megaclient.cpp:2734]
12/03-09:43:12.518026 140253980714752 DBG Waiting for the upload delay: report.xlsx 382614 [megaclient.cpp:13199]
12/03-09:43:13.621083 140253980714752 DBG Caching transfer [megaclient.cpp:9691]
12/03-09:43:14.183206 140253980714752 DBG Contiguous progress: 32768 (0) [transferslot.cpp:1308]
12/03-09:43:14.183420 140254294941440 INFO Current state. Paused=0 Indexing=0 Waiting=0 Syncing=1 [:-1]
```

Sure, I can read the words and get the general idea.  
Something happened to `Documents/report.xlsx`, apparently.

But ask me, "So is this evidence that the file was exfiltrated?" and suddenly it's not so easy to answer.

Or this one.

```
2026/12/05 21:08:42.182  4120  5248 S0   CommandHandlerRouting[42]::CreatePassiveSession(): incoming session via router.example.com, protocol Tcp
2026/12/05 21:08:42.213  4120  6204 S0   CTcpConnectionBase[43]::HandleResolveSuccess(): endpoint resolved to 192.0.2.10
2026/12/05 21:08:42.214  4120  6204 S0   TcpConnectorv4[43]::ConnectEndpoint(): Connecting to endpoint 192.0.2.10:5938
2026/12/05 21:08:42.328  4120  5248 S0   Activating Router Carrier
2026/12/05 21:08:42.381  4120  5248 S0   CParticipantManagerBase::SetMyParticipantIdentifier(): pid=[123456789,-182736451]
2026/12/05 21:08:42.418  4120  6204 S0   Estimated RTT to 0: 42 ms, Reliability: 3, Carrier: 1
2026/12/05 21:08:42.519  4120  5248 S0   CLoginServer::CheckIfConnectionIsAllowed()
2026/12/05 21:08:42.520  4120  5248 S0   CLoginServer::AuthenticateServer()
2026/12/05 21:08:42.683  4120  5248 S0   AuthenticationPublicKey_Passive::Verify: Success
2026/12/05 21:08:42.712  4120  5248 S0   CPersistentParticipantManager::AddParticipant: [987654321,-283746512] type=3 name=CLIENT01
2026/12/05 21:08:42.713  4120  5248 S0   CPersistentParticipantManager::AddParticipant: [123456789,-182736451] type=6 name=DESKTOP01
2026/12/05 21:08:43.028  4120  6204 S0   ConnectionGuard: incoming remote control in sessions: 182736451(1)
2026/12/05 21:12:18.612  4120  6204 S0   Estimated RTT to 0: 86 ms, Reliability: 2, Carrier: 1
2026/12/05 21:16:32.185  4120  5248 S0   SessionManagerDesktop::SessionTerminate: removing session with TVSessionID = -182736451
2026/12/05 21:16:32.201  4120  6204 S0   IConnection[43]::~IConnection(): Count: 1
```

It says `ConnectionGuard: incoming remote control in sessions`, so it looks like a remote connection was established.

Being able to say that with confidence is another matter, though.

#### How to Investigate

If the product is open source and I can read the code for the relevant version, I can check the conditions under which the message is logged.

If that isn't enough, I test the same version of the product with the same settings, or cross-check against other artifacts, such as how much network traffic that process generated at the time, to see whether the hypothesis holds up.

Test environments and investigative techniques are hard to build from scratch when you suddenly need them. It pays to develop them as you go.

### Critical: It Wears You Out

Search, find something, look at what happened before and after it, then search for something else.  
Keep that up, and your brain hits its context limit.

- Where was that artifact I found a minute ago?
- Have I already checked this log entry?
- What was I doing again?

Assume you won't remember any of it. Write down what you find, where it came from, and why you reached a particular judgment, so it will still make sense when you return to it later.

When you have a lot to investigate, repeating the same task hundreds of times also means more mistakes.
Once the investigation is far enough along, turn the repeatable parts into detection rules or scripts and apply them in bulk.

This is the least exciting part, but it matters the most.

## Analysis Tools

I've spent a lot of time complaining about log analysis, but **I actually find it pretty enjoyable**. You get to see traces the attacker failed to erase, and sometimes their process of trial and error.

Typing away at the command line is fine, but using a tool designed for analysis makes the work more reliable.

One well-known option is [Timeline Explorer](https://ericzimmerman.github.io/), a log viewer with an Excel-like interface. It has search, filtering, grouping, and plenty of other analysis features.

I've used it for years, but there were a few things I wanted it to do differently for my own workflow.

- Flag records separately as suspicious, not suspicious, or "not sure yet, but worth a look."
- Apply flags in bulk to records that share certain characteristics.
- Bookmark a record I want to use as a starting point and jump back to it.
- Add hashtags and annotations to individual records.
- Get an overview of how those flags are distributed.

Looking back at that list, I think what I really wanted was log triage.  
My impression of Timeline Explorer, meanwhile, is that its focus is on grouping logs in different ways to identify patterns.

After thinking about what to do, I decided I might as well build a tool that did what I wanted.

[https://github.com/sumeshi/trivium](https://github.com/sumeshi/trivium)

I designed it as a simple CSV/JSON log viewer and called it **Trivium**.

The name is Latin for a three-way junction (tri = three, via = road), and apparently also gives us the English word `trivial`, meaning commonplace or insignificant. A fitting name for something as trivial as log analysis.

![trivium](https://github.com/user-attachments/assets/c6263b7c-3e9c-4b37-92ad-c547f835d699)

Search for terms that catch your attention, look at the surrounding events, and flag anything that seems suspicious to keep things organized.

![trivium-grouping](https://github.com/user-attachments/assets/ff538882-9c35-4198-97ad-38d48e4c3f16)

You can also group records by a particular column to see patterns in the values, or use those values as filters.

![trivium-timeline](https://github.com/user-attachments/assets/b6849aeb-6536-4b3a-995a-75b99354c3ac)

Once you've flagged some suspicious events, step back to look at the overall picture, then focus on the time periods that look interesting.

It's now usable enough that I'm improving it while using it in actual log investigations.  
It's still a work in progress, but give it a try if you're interested.

## Wrapping Up

These basics carry over to most log investigations.

Even with logs you've never seen before, you can make progress by forming hypotheses based on events you've already identified and testing them carefully. What matters is persistence and an open mind.

**Always has been.**
