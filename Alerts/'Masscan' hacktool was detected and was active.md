# 'Masscan' hacktool was detected and was active

## Findings

### File IOCs

| File Path | SHA256 | Notes |
|---|---|---|
| C:\Users\administrator\Desktop\Winrar.5.31.x86_YasDL.com.exe | f9cca048664409ea9f47f4f28e94313db26d0a4f268a413babe417cc98e032f2 | Trojanised WinRAR installer. No results on VirusTotal or Cisco Talos |
| C:\Users\administrator\Desktop\\._cache_Winrar.5.31.x86_YasDL.com.exe | 86f94b8baf7cbe4b5be72b2f1326b6c153820337f399a4592d7068154fd2d596 | Neshta-infected copy (71/74 on VirusTotal) |
| C:\Users\administrator\AppData\Local\Temp\3582-490\\._cache_Winrar.5.31.x86_YasDL.com.exe | 86f94b8baf7cbe4b5be72b2f1326b6c153820337f399a4592d7068154fd2d596 | Same file as above, copied to Temp |
| C:\ProgramData\Synaptics\Synaptics.exe | 2c2005b53770cd3556983a0f2f48f16eef7250b6ad67d235d3554dee8924e501 | Linked to DarkComet (61/65 on VirusTotal) |
| C:\Windows\svchost.com | 136c5bbe8a8d5d8d9224cfa8a0d01fa37395d2311b2705fba8af0de5797c621d | Neshta persistence file, masquerades as svchost.exe |
| C:\Program Files (x86)\WinRAR\WinRAR.exe | 10abf4734c2913b3e0b509e4ad84b8caba86db30f004cbb20d70649ccf8b5724 | Installed WinRAR, Neshta detected in this file by Defender |

### Domains

- freedns[.]afraid[.]org - 67[.]220[.]81[.]150:80 - Free dynamic DNS service commonly abused for C2. Contacted by Synaptics.exe

### IP Addresses

- 94[.]26[.]68[.]54 - External. Successful administrator logon to MTS-ContractorPC1. AbuseIPDB: 100% confidence (brute force, port scanning)
- 68[.]164[.]4[.]215 - External. Successful administrator logon to MTS-ContractorPC1. AbuseIPDB: 57% confidence (brute force, port scanning)
- 87[.]192[.]224[.]230 - External. Successful administrator logon to MTS-ContractorPC1. AbuseIPDB: 80% confidence (brute force, port scanning)
- 172[.]16[.]10[.]251 - Internal. Remote session source recorded by Defender (device name "COMPUTER", unknown device)

### Other Network Connections (Context Only)

These were made by Synaptics.exe but are not confirmed as malicious:

- docs[.]google[.]com - 172[.]253[.]115[.]101:443 - May be used to retrieve C2 data (unconfirmed)
- c[.]pki[.]goog - 173[.]194[.]45[.]94:80 - Google certificate service, likely benign

## Investigation Summary

On 2026-12-04, three external IP addresses (94[.]26[.]68[.]54, 68[.]164[.]4[.]215 and 87[.]192[.]224[.]230) logged on successfully to MTS-ContractorPC1 using the local `administrator` account. All three IPs are reported on AbuseIPDB for brute forcing and port scanning. This was followed by a RemoteInteractive (RDP) logon at 11:56 [UTC].

Shortly after, a trojanised WinRAR installer (Winrar.5.31.x86_YasDL.com.exe) appeared on the administrator's Desktop and was run. The installer dropped the **Neshta** file infector, which hijacked the Windows `.exe` open handler through the registry so that every executable launched on the host now runs through the malicious C:\Windows\svchost.com. It also dropped Synaptics.exe, a file linked to the **DarkComet** remote access trojan, which made outbound connections to the dynamic DNS service freedns[.]afraid[.]org.

The newly installed WinRAR was then used to extract an archive named `mas speed.rar`, and at 12:11 [UTC] Masscan was run against port 3389 at 10,000 packets per second to find other hosts with RDP open. Defender detected Neshta at 12:14 [UTC] and raised the Masscan alert at 12:23 [UTC].

Threat hunting showed that 94[.]26[.]68[.]54 also carried out password spraying against the domain controller mts-dc.mts.local (58 failed logons on 2026-12-10) and mts-pc-2.mts.local (34 failed logons in September). No successful logons from this IP were seen on either device. However, Masscan (Massscan_GUI.exe and masscan.exe) was also found on mts-dc.mts.local on 2026-10-04, two months before this incident. A network scanning tool on a domain controller is not normal activity, so the DC may also be compromised. No Neshta, Synaptics or registry handler artefacts were found on any other device.

> **ESCALATION:** This incident must be escalated to Tier 2 / Incident Response. The activity is not limited to MTS-ContractorPC1. The domain controller (mts-dc.mts.local) has been targeted by the same malicious IP and has had Masscan present since 2026-10-04, two months before MTS-ContractorPC1 was compromised, so the DC may have been compromised first. A compromised DC puts every domain account and device at risk, so this needs urgent review beyond Tier 1.

The evidence points to an external actor using valid administrator credentials over RDP to install malware and scan for further RDP targets. How the credentials were obtained is unknown. The alerts are still in a Detected/New state rather than Remediated, so this should be treated as ongoing until the host is isolated, the IPs are blocked and the administrator account is reset.

## Who, What, When, Where, Why

### Who

- **Device:** MTS-ContractorPC1
- **Account:** `administrator` (local administrator account on MTS-ContractorPC1)
- **Source IPs:** 94[.]26[.]68[.]54, 68[.]164[.]4[.]215, 87[.]192[.]224[.]230 (external) and 172[.]16[.]10[.]251 (internal)

### What

2026-12-04 12:23 [UTC] An alert was generated for "'Masscan' hacktool was detected and was active".

2026-12-04 02:27 to 11:56 [UTC] DeviceLogonEvents shows successful logons to MTS-ContractorPC1 as `administrator` from three external IPs: 94[.]26[.]68[.]54 (02:27), 68[.]164[.]4[.]215 (04:47) and 87[.]192[.]224[.]230 (11:05 and 11:56). This was followed by a RemoteInteractive (RDP) logon at 11:56:19 [UTC] (Figure 1).

- AbuseIPDB has flagged 94[.]26[.]68[.]54 as 100% malicious as of 2026-12-10 21:02 [UTC], associated with brute force and port scanning (Figure 2).
- 68[.]164[.]4[.]215 has an AbuseIPDB confidence score of 57% for the same reasons (port scanning and brute forcing) as of 2026-12-10 21:08 [UTC] (Figure 3).
- 87[.]192[.]224[.]230 has an AbuseIPDB confidence score of 80%, also reported for brute forcing and port scanning (Figure 4).
- Hunting across all onboarded devices over the past 90 days for the three source IPs showed that 94[.]26[.]68[.]54, which logged on successfully to MTS-ContractorPC1 at 02:27 on 2026-12-04, also generated repeated failed network logons against mts-pc-2.mts.local (34 events, Sep 17 to 18) and the domain controller mts-dc.mts.local (58 events, Dec 10, 18:32 to 19:46). The accounts targeted were `admin`, `user`, `hp`, `pc` and `administrator`, which is consistent with password spraying (MITRE T1110.003). No successful logons from this IP were observed on these two devices. 68[.]164[.]4[.]215 and 87[.]192[.]224[.]230 were not observed on any other devices (Figure 5).

2026-12-04 12:07 [UTC] explorer.exe created the file Winrar.5.31.x86_YasDL.com.exe at C:\Users\administrator\Desktop\. A file created by explorer.exe indicates a manual action, such as a copy, a drag and drop, or extraction from an archive or USB (Figure 6). The telemetry shows it was executed by the `administrator` account on MTS-ContractorPC1 (Figure 7). The hash returned no results on VirusTotal or Cisco Talos, meaning the file had not been seen before (Figure 8).

- Further logs show the file dropped `._cache_Winrar.5.31.x86_YasDL.com.exe` into the same Desktop directory (Figure 9). This file then copied itself into the administrator's Temp directory at C:\Users\administrator\AppData\Local\Temp\3582-490\\._cache_Winrar.5.31.x86_YasDL.com.exe. The hash of the `._cache_` file is linked to **Neshta** on VirusTotal, with 71/74 vendors flagging it as malicious. Neshta attaches its own code to `.exe` files and maintains persistence through a file named svchost.com. It also hijacks the Windows registry `exefile` open handler so that executables launch through that file (Figure 10).
- The original file Winrar.5.31.x86_YasDL.com.exe also created and executed Synaptics.exe in C:\ProgramData\Synaptics\ (Figure 11). This executable is flagged by 61/65 vendors on VirusTotal and is linked to **DarkComet**. Network logs show it making outbound connections to:
  - freedns[.]afraid[.]org - 67[.]220[.]81[.]150:80 (a free dynamic DNS service commonly abused for C2)
  - docs[.]google[.]com - 172[.]253[.]115[.]101:443 (may be used to retrieve C2 data, unconfirmed)
  - c[.]pki[.]goog - 173[.]194[.]45[.]94:80 (Google's certificate service, likely benign)
- The `._cache_` copy in the Temp directory launched svchost.com from C:\Windows\. This file mimics the legitimate svchost.exe, which resides in C:\Windows\System32\. svchost.com (the Neshta persistence file) then launched WinRAR's `Uninstall.exe /setup`, which is consistent with the handler hijack already being active and routing process launches through it (Figure 12).
- DeviceRegistryEvents shows the value of `HKEY_LOCAL_MACHINE\SOFTWARE\Classes\exefile\shell\open\command` being set to `"C:\Windows\svchost.com "%1" %*"`. This confirms persistence: whenever any `.exe` is run, it is launched through the malicious svchost.com (Figure 13).
- explorer.exe launched the newly installed WinRAR.exe with the command line `"C:\Users\administrator\Desktop\mas speed.rar"`, running as `administrator`, indicating that the contents of the archive were extracted (Figure 14). Defender recorded this process as part of a remote session initiated from 172[.]16[.]10[.]251 (device name "COMPUTER", unknown device) (Figure 15).

2026-12-04 12:11 [UTC] A few minutes later, `._cache_masssc~1.exe` (the Neshta-wrapped Masscan GUI) launched svchost.com with masscan.exe as its argument and the following command line:

```
-iL Input.txt -oL Output.txt --open --rate 10000 -p3389 --exclude 255.255.255.255 --open-only --SendQ
```

This scans the targets listed in Input.txt for hosts with RDP (port 3389) open and writes the results to Output.txt.

- A hunt across all onboarded devices (excluding MTS-ContractorPC1) for Neshta, Synaptics, installer and toolkit artefacts, using file, process and registry events and the four known SHA256 hashes, returned one device: mts-dc.mts.local. The only matches were Massscan_GUI.exe and masscan.exe on Oct 4 between 01:07 and 01:10. No Neshta, Synaptics or registry handler artefacts were found on any other device (Figure 16).

### When

All timestamps are UTC.

| Timestamp [UTC] | Event |
|---|---|
| 2026-09-17 22:15 | mts-pc-2.mts.local: 34 failed logons from 94[.]26[.]68[.]54 |
| 2026-10-04 01:07 to 01:10 | mts-dc.mts.local: Massscan_GUI.exe and masscan.exe observed (Figure 16) |
| 2026-12-04 02:27 | First successful network logon as `administrator` from external IP 94[.]26[.]68[.]54 |
| 2026-12-04 04:47 | Successful logon as `administrator` from 68[.]164[.]4[.]215 |
| 2026-12-04 11:05 | Successful logon as `administrator` from 87[.]192[.]224[.]230 |
| 2026-12-04 11:56 | RemoteInteractive (RDP) logon as `administrator` |
| 2026-12-04 12:07 | Trojanised installer run, Neshta and Synaptics.exe dropped, `mas speed.rar` opened |
| 2026-12-04 12:11 | masscan.exe run against port 3389 at 10,000 packets/sec |
| 2026-12-04 12:14 | Defender detects Neshta in WinRAR.exe |
| 2026-12-04 12:23 | "'Masscan' hacktool was detected and was active" alert generated |
| 2026-12-10 18:32 to 19:46 | mts-dc.mts.local: 58 failed logons from 94[.]26[.]68[.]54 |

**Is it still happening?** Unknown. The alerts show Detected/New rather than Remediated, so this should be treated as ongoing until the host is isolated, the IPs are blocked and the administrator account is reset.

### Where

- **MTS-ContractorPC1** (`administrator` account), the compromised host:
  - Installer, archive and tools in `C:\Users\administrator\Desktop\`
  - Neshta copy in `C:\Users\administrator\AppData\Local\Temp\3582-490\`
  - C:\Windows\svchost.com
  - C:\ProgramData\Synaptics\Synaptics.exe
- **mts-dc.mts.local** (domain controller): failed logons from 94[.]26[.]68[.]54 on 2026-12-10 18:32 [UTC]. Masscan was also found on this device on Oct 4, so this incident must be escalated to Tier 2 / Incident Response
- **mts-pc-2.mts.local**: 34 failed logons from 94[.]26[.]68[.]54 on 2026-09-17 22:15 [UTC]

### Why

- Not confirmed. The evidence fits an external actor using valid administrator credentials over RDP to run malware, then scanning for more RDP hosts (discovery and further access).
- The actor's motive is unknown, and so is how the credentials were obtained.
- A user installing "free WinRAR" by accident is much less likely, given the external RDP logon, the Masscan run and the password spraying against other hosts.

## MITRE ATT&CK Mapping

| Tactic | Technique | Evidence |
|---|---|---|
| Credential Access | T1110.003 - Password Spraying | Failed logons against mts-dc and mts-pc-2 for several common account names |
| Initial Access / Persistence | T1078 - Valid Accounts | Successful `administrator` logons from external IPs |
| Initial Access | T1133 - External Remote Services | Logons over RDP from external internet IPs, including the RemoteInteractive logon at 11:56 [UTC] |
| Execution | T1204.002 - User Execution: Malicious File | Trojanised WinRAR installer run from the Desktop by the attacker through their RDP session |
| Persistence | T1546.001 - Change Default File Association | `exefile\shell\open\command` set to C:\Windows\svchost.com |
| Defense Evasion | T1036.005 - Masquerading: Match Legitimate Name or Location | svchost.com placed in C:\Windows\ to mimic svchost.exe |
| Command and Control | T1071.001 - Application Layer Protocol: Web Protocols | Synaptics.exe connecting to freedns[.]afraid[.]org over port 80 |
| Discovery | T1046 - Network Service Discovery | Masscan scanning for port 3389 |

## Recommendations

### Immediate

- **Escalate to Tier 2 / Incident Response immediately.** The same malicious IP has targeted the domain controller (mts-dc.mts.local) and Masscan was found on it, so the DC must be investigated as possibly compromised.
- Isolate MTS-ContractorPC1 using Defender "Isolate device", then reimage it. Cleaning a Neshta infection is unreliable because it infects other executables on the host.
- Block 94[.]26[.]68[.]54, 68[.]164[.]4[.]215 and 87[.]192[.]224[.]230 at the firewall and RDP gateway.
- Disable and reset the `administrator` account password, and reset any credentials used on the host since 2026-12-04 02:27 [UTC].
- Terminate any active RDP sessions from the external IPs and confirm that none are still connected.
- Block freedns[.]afraid[.]org at DNS and the firewall, and add it as an IOC.
- Add the file hashes from the Findings section as IOCs in Defender.

### Investigation

- Recover Input.txt and Output.txt from Desktop\mas speed\Masscan\ to identify the scan targets and any hosts that answered on port 3389.
- Review RDP logons (LogonType 10 / RemoteInteractive) from MTS-ContractorPC1 to other hosts after 12:11 [UTC].
- Review mts-dc.mts.local and mts-pc-2.mts.local for any successful logons from the three external IPs.
- Confirm the `exefile\shell\open\command` registry value and look for svchost.com in C:\Windows\ on other devices.
- Check Synaptics.exe network connections and persistence (Run keys, scheduled tasks).
- Determine how the installer reached the host (browser history, USB events, RDP file transfer).
- Check whether 172[.]16[.]10[.]251 is a known device and investigate it.

### Longer Term

- Do not expose RDP directly to the internet. Require a VPN or RDP gateway with MFA.
- Rename or disable the built-in local `administrator` account and deploy LAPS so each device has a unique local admin password.
- Enable an account lockout policy to slow down password spraying.

## Screenshots



<p align="center">
  <img width="1048" height="718" alt="image" src="https://github.com/user-attachments/assets/049d3c7c-d247-4b54-8c42-4cdbb80b1dc6" />
</p>
<p align="center"><b>Figure 1: DeviceLogonEvents showing successful administrator logons to MTS-ContractorPC1 from external IPs</b></p>

<p align="center">
  <img width="2326" height="905" alt="image" src="https://github.com/user-attachments/assets/79a3f9db-fad1-45d3-ac9c-fad4b201043f" />
</p>
<p align="center"><b>Figure 2: AbuseIPDB report for 94[.]26[.]68[.]54</b></p>



<p align="center">
 <img width="2351" height="954" alt="image" src="https://github.com/user-attachments/assets/80832a8c-74a0-4d17-b4a3-7151765206d0" />
</p>
<p align="center"><b>Figure 3: AbuseIPDB report for 68[.]164[.]4[.]215</b></p>



<p align="center">
 <img width="2305" height="1020" alt="image" src="https://github.com/user-attachments/assets/e5d12ce3-7c8a-4f39-a410-2ef305bb0be2" />
</p>
<p align="center"><b>Figure 4: AbuseIPDB report for 87[.]192[.]224[.]230</b></p>



<p align="center">
 <img width="1255" height="570" alt="image" src="https://github.com/user-attachments/assets/d2950ae6-faaf-43cc-b00b-5ea88444bd88" />
</p>
<p align="center"><b>Figure 5: Threat hunt for the three source IPs across all onboarded devices</b></p>


<p align="center">
 <img width="1921" height="668" alt="image" src="https://github.com/user-attachments/assets/fc17be59-fe2b-46a5-85f9-ad449cb2da5b" />
</p>
<p align="center"><b>Figure 6: explorer.exe creating Winrar.5.31.x86_YasDL.com.exe on the Desktop</b></p>



<p align="center">
 <img width="664" height="220" alt="image" src="https://github.com/user-attachments/assets/9c50cc21-4d6e-426f-b517-b915d86e8bc1" />
</p>
<p align="center"><b>Figure 7: Installer executed by the administrator account on MTS-ContractorPC1</b></p>



<p align="center">
 <img width="2024" height="551" alt="image" src="https://github.com/user-attachments/assets/cd984fcf-37ff-400a-ae20-e6bbe698b555" />
</p>
<p align="center"><b>Figure 8: VirusTotal search returning no results for the installer hash</b></p>



<p align="center">
 <img width="699" height="222" alt="image" src="https://github.com/user-attachments/assets/d3e427a5-93ac-42bc-8911-71854d8577bf" />
</p>
<p align="center"><b>Figure 9: ._cache_Winrar.5.31.x86_YasDL.com.exe dropped on the Desktop</b></p>



<p align="center">
 <img width="2577" height="397" alt="image" src="https://github.com/user-attachments/assets/fa3aa5ea-ecb7-4c23-932b-26984e1f0af5" />
</p>
<p align="center"><b>Figure 10: VirusTotal results linking the <code>._cache_</code> file to Neshta</b></p>



<p align="center">
 <img width="1722" height="494" alt="image" src="https://github.com/user-attachments/assets/6905b435-daed-43a4-8ed5-0d60ffd4f36b" />
</p>
<p align="center"><b>Figure 11: <code>._cache_</code> copy written to Temp and Synaptics.exe created in C:\ProgramData\Synaptics</b></p>



<p align="center">
 <img width="779" height="244" alt="image" src="https://github.com/user-attachments/assets/8bf53e4b-eecb-4750-a5f4-559aa11884b6" />
</p>
<p align="center"><b>Figure 12: svchost.com launching WinRAR's Uninstall.exe /setup</b></p>


<p align="center">
 <img width="1349" height="840" alt="image" src="https://github.com/user-attachments/assets/5a3977c3-c2c7-4f48-9ad0-b4b40b367e7a" />
</p>
<p align="center"><b>Figure 13: DeviceRegistryEvents showing the exefile open command hijack</b></p>


<p align="center">
 <img width="712" height="223" alt="image" src="https://github.com/user-attachments/assets/8161249c-0e29-4d42-ac91-43ff27319e8c" />
</p>
<p align="center"><b>Figure 14: WinRAR.exe extracting mas speed.rar</b></p>


<p align="center">
 <img width="1740" height="567" alt="image" src="https://github.com/user-attachments/assets/731e656b-08f2-45e6-8a93-729b50df0f44" />
</p>
<p align="center"><b>Figure 15: Defender process view of WinRAR.exe extracting mas speed.rar, initiated from a remote session (172[.]16[.]10[.]251)</b></p>



<p align="center">
 <img width="1141" height="894" alt="image" src="https://github.com/user-attachments/assets/098635a8-fc34-4500-a204-15f5f175a8a8" />
</p>
<p align="center"><b>Figure 16: Threat hunt for Neshta, Synaptics and Masscan artefacts across onboarded devices (match on mts-dc.mts.local)</b></p>
