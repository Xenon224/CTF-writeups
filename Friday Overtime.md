# Friday Overtime - A TryHackMe Challenge

![Friday Overtime](images/image%20copy%203.png)

## Scenario

It is Friday evening at PandaProbe Intelligence. The remaining CTI analyst receives a notification that SwiftSpend Finance has opened a security ticket concerning potentially malicious files.

The ticket is assigned to Oliver Bennett from the SwiftSpend Finance Cybersecurity Division. It reports more than 9,000 infected systems and identifies the likely malware as a RAT intended to establish a foothold, exfiltrate financial data, and potentially deploy ransomware.

The attached archive is protected with the password:

```text
Panda321!
```

## Objective

Analyze the supplied malware samples and supporting threat intelligence to determine:

- Who shared the malware samples
- The SHA1 hash of `pRsm.dll`
- The malware framework used by the DLL modules
- The associated MITRE ATT&CK technique
- The defanged malicious download URL
- The defanged C2 IP address
- The MD5 hash of the Android SpyAgent sample

## 1. Reviewing the Ticket

The ticket contains the malware sample archive and the password required to extract it.

The source identified in the ticket is:

```text
Oliver Bennett
SwiftSpend Finance - Cybersecurity Division
```

The report also mentions a RAT campaign targeting more than 9,000 systems, with a suspected objective of credential theft, financial data exfiltration, and ransomware deployment.

**Answer:** Oliver Bennett

## 2. Extracting the Malware Samples

The archive was extracted using the password provided in the ticket:

```bash
7z x samples.zip -pPanda321!
```

The archive contained five DLL modules:

```text
cbmrpa.dll
maillfpassword.dll
pRsm.dll
qmsdp.dll
wcdbcrk.dll
```

These files are add-on modules associated with the **MgBot** backdoor framework used by the Evasive Panda APT group.

The modules provide several collection and credential-theft capabilities:

| Module | Capability |
|---|---|
| `cbmrpa.dll` | Clipboard logging |
| `maillfpassword.dll` | Credential stealing |
| `pRsm.dll` | Audio stream capture |
| `qmsdp.dll` | Tencent QQ database theft |
| `wcdbcrk.dll` | Tencent WeChat information theft |

## 3. Hashing pRsm.dll

The hash of `pRsm.dll` was calculated locally:

```bash
$ sha1sum pRsm.dll
9d1ecbbe8637fed0d89fca1af35ea821277ad2e8  pRsm.dll
```

**Answer:** `9d1ecbbe8637fed0d89fca1af35ea821277ad2e8`

## 4. Identifying the Malware Framework

The DLL naming, capabilities, and threat intelligence correlation indicate that the modules belong to the **MgBot** framework.

MgBot is documented as a backdoor with functionality for credential theft, session collection, system discovery, lateral movement preparation, surveillance, and anti-analysis.

**Answer:** MgBot

## 5. Identifying the ATT&CK Technique

The `pRsm.dll` module captures audio streams. This behavior corresponds to **T1123 - Audio Capture** in MITRE ATT&CK.

**Answer:** `T1123 - Audio Capture`

## 6. Finding the Malicious Download URL

Threat intelligence records associate the MgBot campaign with the following download location first observed on **2020-11-02**:

```text
hxxp[://]update[.]browser[.]qq[.]com/qmbs/QQ/QQUrlMgr_QQ88_4296[.]exe
```

The URL is written in defanged form so that it cannot be accidentally opened or used directly.

**Answer:** `hxxp[://]update[.]browser[.]qq[.]com/qmbs/QQ/QQUrlMgr_QQ88_4296[.]exe`

## 7. Finding the C2 Server

The C2 server associated with use of these modules was first detected on **2020-09-14**:

```text
122[.]10[.]90[.]12
```

**Answer:** `122[.]10[.]90[.]12`

## 8. Pivoting to the Android SpyAgent Sample

The C2 IP was searched in VirusTotal. Reviewing the **Communicating Files** relationships revealed Android spyware hosted on the same infrastructure.

The relevant sample was:

```text
951F41930489A8BFE963FCED5D8DFD79
```

This sample is associated with the **SpyAgent** Android spyware family (MITRE ATT&CK S1214), historically linked to campaigns involving MoqHao and malicious Android APK delivery.

The SHA256 value associated with the sample was reported as:

```text
bbef5975a0483220cfec379c44a487ed4146e0af9205f00dbc0eb53de8a63533
```

The requested MD5 value is:

**Answer:** `951f41930489a8bfe963fced5d8dfd79`

## Final Answers

| Question | Answer |
|---|---|
| Who shared the malware samples? | Oliver Bennett |
| SHA1 of `pRsm.dll` | `9d1ecbbe8637fed0d89fca1af35ea821277ad2e8` |
| Malware framework | MgBot |
| ATT&CK technique | `T1123 - Audio Capture` |
| Defanged malicious download URL | `hxxp[://]update[.]browser[.]qq[.]com/qmbs/QQ/QQUrlMgr_QQ88_4296[.]exe` |
| Defanged C2 IP | `122[.]10[.]90[.]12` |
| SpyAgent MD5 | `951f41930489a8bfe963fced5d8dfd79` |
