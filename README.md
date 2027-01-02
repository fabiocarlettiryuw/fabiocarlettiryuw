# Fabio Carletti aka Ryuw

       .----------------------------------------------------------.
       |  .----------------------------------------------------.  |
       |  |                                                    |  |
       |  |  $ whoami                                          |  |
       |  |  fabio carletti aka ryuw                           |  |
       |  |                                                    |  |
       |  |      _____   ___   ___      __                     |  |
       |  |     | _ \ \ / / | | \ \    / /                     |  |
       |  |     |   /\ V /| |_| |\ \/\/ /                      |  |
       |  |     |_|_\ |_|  \___/  \_/\_/                       |  |
       |  |                                                    |  |
       |  |  $ uptime                                          |  |
       |  |  20+ years in security, still curious              |  |
       |  |  $ _                                               |  |
       |  '----------------------------------------------------'  |
       |  [ i like unix ;-) ]                           (o)  ===  |
       '----------------------------------------------------------'
              \____________________________________________/
       .----------------------------------------------------------.
      / [_][_][_][_][_][_][_][_][_][_][_][_][_][_][_][_][_][_][_]  \
     /  [__][_][_][_][_][_][_][_][_][_][_][_][_][_][_][_][_][___]   \
    /   [___][_][_][_][__________________________][_][_][_][____]    \
    '----------------------------------------------------------------'

**Pentester Lead · Cybersecurity consultant and trainer · Digital forensics**

Cybersecurity is my job and my passion. GNU/Linux and open source are how I live
it every day.

I have spent more than 20 years in this field: testing systems, running SOC
operations, designing security and advising the people who have to decide. After
all this time I still like taking things apart to see how they work, and then
explaining it to someone else.

## Why open source

I trust what I can read, check and improve. That is why I publish my tools,
write guides that anyone can follow at home, and keep old PCs working with
Debian instead of throwing them away. Knowledge that is shared makes everyone
harder to attack.

## What I do

- **Offensive security:** penetration testing and vulnerability management.
- **Digital forensics:** technical consultant for the parties in legal cases
  (in Italy, *consulente tecnico di parte*).
- **Governance:** ISO/IEC 27001 and CISO-level advisory.
- **Training:** courses on cybersecurity and GNU/Linux.

## Open source projects

Every project page is available in English and Italian.

| Project | What it is |
|---|---|
| [SecDebDroneOS](https://github.com/fabiocarlettiryuw/secdebdroneos) | Debian-based live distribution for drone and UAV security |
| [TuxLifeguard](https://github.com/fabiocarlettiryuw/tuxlifeguard) | Debian-based rescue live system for Linux and Windows PCs: boot repair, data recovery, passwords and an experimental read-only forensic mode |
| [Vespaio](https://github.com/fabiocarlettiryuw/vespaio) | Debian-based honeypot and honeynet ISO for virtual machines, for training labs and small businesses |
| [WebForensicPage](https://github.com/fabiocarlettiryuw/WebForensicPage) | Forensic capture of web pages and chats, with hashes, timestamps and a report |
| [Lanterna](https://github.com/fabiocarlettiryuw/lanterna-av) | Free malware scanner for Windows 11 and Linux with a simple interface, built on ClamAV and YARA |
| [Ascoltario](https://github.com/fabiocarlettiryuw/ascoltario) | Android app that searches what is said in a video and starts playing from that sentence, with a synced transcript and timestamped notes. Also in [my F-Droid catalogue](https://fabiocarlettiryuw.github.io/fdroid/) |
| [nmap-medical-discover](https://github.com/fabiocarlettiryuw/nmap-medical-discover) | Nmap script that finds medical devices on a network (DICOM, HL7/MLLP), for authorized checks in hospitals |
| [luks2-recupero-pq](https://github.com/fabiocarlettiryuw/luks2-recupero-pq) | Post-quantum recovery of LUKS2 disks for companies: credentials encrypted with age, LUKS left untouched. Experimental |
| [Vedetta LAN](https://github.com/fabiocarlettiryuw/vedetta-lan) | Home network lookout: nmap plus a local AI agent, strictly read-only |
| [Clessidra](https://github.com/fabiocarlettiryuw/clessidra) | Firefox extension for group chats that vanish when you close them |
| [Fabio C. aka ryuw adBlock](https://github.com/fabiocarlettiryuw/fabioblock) | Ad and tracker blocker for Firefox, built on the Ghostery engine |
| [cyber-wordlists-lab](https://github.com/fabiocarlettiryuw/cyber-wordlists-lab) | Password wordlists for labs and training |
| [cyber-brute](https://github.com/fabiocarlettiryuw/cyber-brute) | Interactive launcher for nmap brute-force using the cyber-wordlists-lab wordlists, for authorized tests |
| [sqli-injection-wordlists](https://github.com/fabiocarlettiryuw/sqli-injection-wordlists) | Detection-only SQL injection wordlists for authorized tests |

## Contributions to other projects

- **[fwknop](https://github.com/mrash/fwknop/pull/395)** (Single Packet
  Authorization): fix for GPG mode with Curve25519 encryption keys, tested with
  real keys. Pull request open, under review.
- **[IPFire](https://bugzilla.ipfire.org/show_bug.cgi?id=15221)** (firewall
  distribution): tested the new TLS settings of the web interface, with
  post-quantum key exchange, on a running system and with real browsers.
- **[OpenVPN](https://gerrit.openvpn.net/c/openvpn/+/2466)**: tested a proposed
  change that tells scripts which key exchange each client uses, including
  post-quantum ones. Reported a reproducible defect with a suggested fix. In review.
- **[ZAP](https://www.zaproxy.org/evangelists/)** (Zed Attack Proxy): I am one of
  the ZAP Evangelists.
- **[ForensicsTools](https://github.com/mesquidar/ForensicsTools/pull/35)** (list
  of free forensic tools): added WebForensicPage. Merged.
- **[Debianizzati](https://guide.debianizzati.org/)** (Italian Debian community):
  author of the guides listed below.

## Writing

- **Guides, in Italian, on the Debianizzati wiki:**
  - [Honeypots in plain words: what you learn by watching attackers](https://guide.debianizzati.org/index.php/Honeypot:_che_cosa_si_impara_osservando_chi_attacca)
  - [Rootless containers with Podman on Debian, security first](https://guide.debianizzati.org/index.php/Podman)
  - [Home security lab with Debian](https://guide.debianizzati.org/index.php/Laboratorio_domestico_di_sicurezza_informatica_con_Debian)
  - [An old PC as a NAS with post-quantum SSH](https://guide.debianizzati.org/index.php/NAS_con_SFTP,_SSH_post-quantistico_e_backup)
- **Articles, in Italian:** I write for
  [ICT Security Magazine](https://www.ictsecuritymagazine.com/author/fabio-carletti-aka-ryuw/).
  - *Security tools:* [OWASP ZAP](https://www.ictsecuritymagazine.com/articoli/zap-attack-web-app/),
    [honeypots](https://www.ictsecuritymagazine.com/articoli/honeypot-barattoli-di-miele-per-cracker/),
    [Wireshark](https://www.ictsecuritymagazine.com/notizie/wireshark-2-6-3-lo-sniffer-per-professionisti/).
  - *Distributions:* [SecBSD](https://www.ictsecuritymagazine.com/articoli/secbsd-distro-for-security-specialist/),
    [CSI Linux](https://www.ictsecuritymagazine.com/articoli/csi-linux-una-distro-linux-per-le-investigazioni-online/),
    [IPFire](https://www.ictsecuritymagazine.com/articoli/ipfire-routerfirewall-ips/).
  - *Privacy and encryption:* [Tailscale](https://www.ictsecuritymagazine.com/articoli/tailscale-vpn-open-source/),
    [VeraCrypt](https://www.ictsecuritymagazine.com/articoli/veracrypt-crittografia-for-paranoid-people/),
    [ProxyChains with Firefox](https://www.ictsecuritymagazine.com/articoli/webanon-con-proxychain-e-firefox/),
    [online anonymity](https://www.ictsecuritymagazine.com/articoli/strumenti-la-privacy-lanonimato-online/).
- **Also in:** [Paged Out!](https://pagedout.institute/)

## Education and certifications

- **Education:** Ph.D. in Cybersecurity & AI and master's degree in ML & AI
  Engineering, Università Leonardo Da Vinci. Now completing a master's degree in
  Criminology and Forensic Sciences.
- **Security:** CompTIA CySA+, EXIN ISO/IEC 27001, EXIN Privacy & Data Protection,
  EIPASS IT Security, EIPASS Cybercrimes (computer crime law).
- **Linux and systems:** CompTIA Linux+ and Tech+, Zyxel ZCNA and ZCNE.
- **Cloud and services:** EXIN DevOps, EXIN Cloud Computing, ITIL v5.
- **AI and agile:** EXIN BCS Artificial Intelligence Foundation (AIF),
  Agile Scrum Master.
- **English:** C1 level, ESaT Malta.
- **Member of:** CLUSIT, AICIS, ANCRIM.

## Get involved

I am working on the next releases of SecDebDroneOS and
TuxLifeguard, and I am looking for testers and contributors: people who can try
them on real PCs, and anyone into drones, digital forensics or Firefox
extensions. Issues and pull requests are welcome, in English or Italian.

## In italiano

La sicurezza informatica è il mio lavoro e la mia passione, GNU/Linux e l'open
source sono il modo in cui la vivo ogni giorno. Da oltre 20 anni mi occupo di
penetration test, SOC, informatica forense, consulenza e formazione. Pubblico
strumenti e guide perché credo che la conoscenza condivisa renda tutti più
sicuri.

## Contacts

[LinkedIn](https://www.linkedin.com/in/fabio-carletti-ryuw/) · [fabiocarletti.it](https://fabiocarletti.it)
