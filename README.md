# TryHackMe Write-ups

Hi, I'm Courage Dadirai, a Computer Science student at the National University of Science and Technology (NUST), Zimbabwe, expected to graduate in 2028.

I'm building my cybersecurity skills through TryHackMe, starting with the Pre Security path. This repo holds my notes on what I learn.

> All notes are from TryHackMe labs and other authorised practice environments. No flags, answers or credentials are shared.

## Skills
- Programming: Python, Java, C++, C#
- Web: HTML, CSS, JavaScript
- Networking: LAN/WAN
- Databases: MySQL, PostgreSQL
- Operating systems: Windows, macOS, Linux

## Goals
- Finish the Pre Security path, then move on to Jr Penetration Tester
- Build a career in cybersecurity, with a focus on threat intelligence and network security
- Earn an entry-level certification such as CompTIA Security+

## Contact
[LinkedIn: Courage Dadirai](https://www.linkedin.com/in/courage-dadirai)
## Pre Security Path
Process and lessons only, no flags or answers.

### Introduction to Cyber Security
**Defensive vs Offensive Security**
- Defensive: detecting, preventing and responding to attacks on systems.
- Offensive: simulating real attacks to find weaknesses before criminals do.
- Only practise on labs or targets I have explicit permission to attack.

**Tool: dirb**
- Command-line scanner that brute-forces hidden web directories using a wordlist.
- Usage in a lab: `dirb http://fakebank.thm`
- Status `200` means the page exists, `301` means a redirect.
- A hidden path is opened by adding it to the base URL, e.g. `http://fakebank.thm/bank-transfer`.

**Fake Bank attack flow (lab only)**
1. Run dirb against the base URL to find hidden paths.
2. Open the discovered path in the browser.
3. Note my account number from the account page.
4. Use the unauthenticated transfer page to make a deposit.

**Takeaways**
- Pages with no authentication are a serious flaw.
- Hiding a path is not security.
- Defenders fix this with authentication, access control and logging.

### Progress
- [x] Offensive Security Intro
- [x] Defensive Security Intro
- [ ] Network Fundamentals
- [ ] How the Web Works
- [ ] Linux Fundamentals
- [ ] Windows Fundamentals