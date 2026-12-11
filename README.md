<img src="terminal.svg" alt="Terminal: file ./nasser describes an offensive security student in Muscat, Oman. Status: 2nd place in the Oman National Cybersecurity CTF 2026, 1st place at the MoE National Olympiad, currently on HTB CPTS." width="100%">

I'm Nasser, a Grade 10 student in Muscat. I do offensive security: pentesting, reverse engineering, and slowly working my way into exploit development. My team درع عمان came 2nd in the Oman National Cybersecurity CTF 2026.

<details>
<summary><code>$ nmap -sV nasser</code></summary>

```
PORT      STATE     SERVICE           VERSION
80/tcp    open      web-exploitation  SSRF, JWT, SQLi, XSS, SSTI, file upload, IDOR
1337/tcp  open      reversing         Ghidra, pwndbg, ltrace/strace
2222/tcp  open      forensics         Wireshark/tshark, disk, memory, stego
8443/tcp  open      crypto            RSA, AES, XOR (CryptoHack, picoCTF)
445/tcp   filtered  active-directory  learning now (HTB CPTS)
3389/tcp  filtered  machine-hacking   Linux + Windows privesc, in progress
```
</details>

<details>
<summary><code>$ strings ./nasser | grep -i tools</code></summary>

```
burpsuite
ghidra
pwndbg
pwntools
wireshark
tshark
nmap
kali
blackarch
c++
vulkan
python
```
</details>

<details>
<summary><code>$ cat achievements.txt</code></summary>

```
[+] 2nd place   Oman National Cybersecurity CTF 2026 (team درع عمان)
[+] 1st place   MoE National Olympiad, AI-Enhanced Applications
                (GreenGuard-AI, built in under 12 hours)
[+] selected    ISRO YUVIKA programme, one of eight Omani students
[+] taught      STEM Week 2026
```
</details>

### Repos worth opening

| Repo | What it is |
| --- | --- |
| [CTF-writeups](https://github.com/Nsr-Alhabsi/CTF-writeups) | 16 PortSwigger walkthroughs (SSRF, JWT, auth), custom PCAP and blind SSTI labs, picoCTF solves |
| [GreenGuard-AI](https://github.com/Nsr-Alhabsi/GreenGuard-AI) | 1st place at the MoE National Olympiad. Built in under 12 hours. |
| [Simple_Vulkan_SolarSystem](https://github.com/Nsr-Alhabsi/Simple_Vulkan_SolarSystem) | Solar system simulation in C++ and Vulkan |
| [Blackhole_Simulation](https://github.com/Nsr-Alhabsi/Blackhole_Simulation) | Black hole simulation in Python and OpenGL |

[LinkedIn](https://www.linkedin.com/in/nasseralhabsi)

<!-- TlNSe3YxM3dfczB1cmMzXzFzX3IzYzBufQ== -->
<sub>there's a flag in this README. found it? tell me on LinkedIn.</sub>
