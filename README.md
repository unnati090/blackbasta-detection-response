# From Inbox Flood to Encryption: Detecting and Responding to the Black Basta Social-Engineering Attack Chain

**MSc Cybersecurity term project · Incident Management and Disaster Recovery (IMDR)**
Hochschule der Bayerischen Wirtschaft (HDBW), Munich · Winter semester 2026/27
Lecturer: Prof. Ioannis Krontiris

**Team:** Unnati Patil · Swapnil Gawade

> 🚧 **Status:** proposal submitted (30 Nov 2026). This repo will collect the lab setup, detection rules, SOAR workflow, playbook and results as the project progresses.

---

## 📌 Background

Black Basta is a ransomware-as-a-service group that, according to the joint FBI/CISA advisory AA24-131A, hit more than 500 organisations between 2022 and 2024. Its main way in needs no malware:

1. **Inbox flood:** the attacker buries an employee's mailbox in spam.
2. **Fake IT support on Microsoft Teams:** an external account contacts the employee, offering to "fix" the spam.
3. **Remote access:** the employee is talked into opening a legitimate tool such as Quick Assist, which hands the attacker control.

Each step looks harmless on its own, so email filtering, Teams and antivirus each miss it. Organisations usually notice only at the encryption stage, after data has already been stolen.

## ❓ Research question

> Can correlating email, Microsoft Teams and endpoint events detect a Black Basta-style attack at the **initial-access stage**, and how quickly can automated response contain it?

## 🎯 Objectives

- Build a small lab and safely emulate the attack chain, mapped to MITRE ATT&CK
- Design a correlation rule that links the three early signals into one high-priority alert
- Automate containment and write an incident response playbook, including German NIS2/BSI reporting deadlines (24 h / 72 h / 1 month)
- Measure detection and containment time before and after the improvements

## 🧪 Method (before/after experiment)

| Step | What happens |
|---|---|
| **1. Baseline** | Run the emulated attack with default rules; record what is detected and when |
| **2. Detection** | Add a correlation rule: inbox flood + external Teams chat + remote-access tool for the same user within 30 minutes → high alert |
| **3. Response** | Shuffle SOAR workflow isolates the PC, ends the remote session and opens a ticket; plus a written IR playbook and a help-desk verification rule |
| **4. Evaluation** | Repeat the attack and compare against the baseline |

**Lab:** fictional company with a Windows domain, 2–3 workstations running Sysmon and a Microsoft 365 trial tenant, monitored by the Wazuh SIEM.

**Success measures:** detection at the remote-access stage instead of at encryption, mean time to detect (MTTD) and to contain, ATT&CK technique coverage, and number of false alarms.

## 🛠️ Tools (all free)

`VirtualBox` `Windows Server / Windows 11 (evaluation)` `Microsoft 365 trial` `Wazuh` `Sysmon` `Atomic Red Team` `Shuffle SOAR` `Python`

> ⚠️ **Safety:** no real malware is used. Everything runs in an isolated lab.

## 🗓️ Timeline

| Weeks | Work | Output |
|---|---|---|
| 1–2 | Research and attack mapping | Threat profile, emulation plan |
| 3–4 | Lab setup | Working lab with logging |
| 5–6 | Baseline test | Baseline results |
| 7–8 | Detection rule and automation | Correlation rule, SOAR workflow |
| 9–10 | Playbook, hardening, false-alarm tests | IR playbook, checklist |
| 11–12 | Analysis and report | Final report and live demo |

**Scope:** focus on the initial-access stages. Full disaster recovery and real malware are out of scope. The Microsoft 365 trial lasts about 30 days, so all cloud tests run in weeks 5–8 and logs are exported for later analysis.

## 📚 Key references

- CISA, FBI, HHS & MS-ISAC (2024). [#StopRansomware: Black Basta (AA24-131A)](https://www.cisa.gov/news-events/cybersecurity-advisories/aa24-131a)
- Microsoft Threat Intelligence (2024). [Threat actors misusing Quick Assist in social engineering attacks leading to ransomware](https://www.microsoft.com/en-us/security/blog/2024/05/15/threat-actors-misusing-quick-assist-in-social-engineering-attacks-leading-to-ransomware/)
- Navarro, Deruyver & Parrend (2018). A systematic survey on multi-step attack detection. *Computers & Security*, 76. https://doi.org/10.1016/j.cose.2018.03.001
- Islam, Babar & Nepal (2019). A multi-vocal review of security orchestration. *ACM Computing Surveys*, 52(2). https://doi.org/10.1145/3305268
- Oz et al. (2022). A survey on ransomware: Evolution, taxonomy, and defense solutions. *ACM Computing Surveys*, 54(11s). https://doi.org/10.1145/3514229
- McIntosh et al. (2024). Ransomware reloaded. *ACM Computing Surveys*, 57(1). https://doi.org/10.1145/3691340
- Triantafyllopoulos et al. (2025). Vishing: Detecting social engineering in spoken communication. *Computer Speech & Language*, 94. https://doi.org/10.1016/j.csl.2025.101802
