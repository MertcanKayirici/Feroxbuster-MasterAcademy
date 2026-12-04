
# Practical Labs

## Overview

Welcome to the Practical Labs section of the Feroxbuster Master Academy.

This section provides hands-on exercises designed to help you develop practical Feroxbuster skills through structured scenarios, controlled environments, and progressively challenging tasks.

The labs cover the complete workflow, from basic web content discovery to advanced enumeration, filtering, authentication, real-world assessments, CTF exercises, and automation.

All exercises are designed to be performed in authorized environments.

---

## Learning Objectives

By completing this section, you will learn how to:

- Configure a local web enumeration environment.
- Perform directory and file discovery.
- Work with custom wordlists and file extensions.
- Control recursive enumeration.
- Filter irrelevant scan results.
- Handle wildcard responses.
- Configure authentication headers and cookies.
- Use proxies and configure TLS options.
- Assess web applications and discover API endpoints.
- Perform content discovery in CMS environments.
- Practice enumeration in CTF-style scenarios.
- Automate scans using Bash and Python.
- Process and organize scan results.

---

## Lab Structure

The practical exercises are organized into seven progressive parts.

| Part | Section | Focus |
|---|---|---|
| 01 | Basics | Environment setup and fundamental scanning |
| 02 | Enumeration | Wordlists, recursion, extensions, and target discovery |
| 03 | Filtering | Status codes, response characteristics, regex, and wildcard handling |
| 04 | Authentication and Configuration | Headers, cookies, proxies, and HTTPS |
| 05 | Real World | Web applications, CMS, APIs, and larger assessments |
| 06 | CTF and HTB | Practical web enumeration challenges |
| 07 | Automation | Bash, Python, batch scanning, and output processing |

---

## Part 01 — Basics

**Directory:** `Part_01_Basics/`

Learn the fundamentals of Feroxbuster and establish a working lab environment.

### Labs

- [Lab 01 — Lab Environment](Part_01_Basics/01_Lab_Environment.md)
- [Lab 02 — First Feroxbuster Scan](Part_01_Basics/02_First_Feroxbuster_Scan.md)
- [Lab 03 — Basic Directory Discovery](Part_01_Basics/03_Basic_Directory_Discovery.md)
- [Lab 04 — File and Extension Discovery](Part_01_Basics/04_File_and_Extension_Discovery.md)
- [Lab 05 — Reading Scan Results](Part_01_Basics/05_Reading_Scan_Results.md)

**Expected Outcome:** Understand the basic scanning workflow and interpret Feroxbuster results.

[Open Part 01](Part_01_Basics/README.md)

---

## Part 02 — Enumeration

**Directory:** `Part_02_Enumeration/`

Explore different enumeration strategies and learn how to discover hidden web content efficiently.

### Labs

- [Lab 06 — Wordlist Enumeration](Part_02_Enumeration/06_Wordlist_Enumeration.md)
- [Lab 07 — Recursive Enumeration](Part_02_Enumeration/07_Recursive_Enumeration.md)
- [Lab 08 — Depth Control](Part_02_Enumeration/08_Depth_Control.md)
- [Lab 09 — Multiple Extensions](Part_02_Enumeration/09_Multiple_Extensions.md)
- [Lab 10 — Advanced Target Enumeration](Part_02_Enumeration/10_Advanced_Target_Enumeration.md)

**Expected Outcome:** Understand how wordlists, recursion, depth limits, and extensions influence content discovery.

[Open Part 02](Part_02_Enumeration/README.md)

---

## Part 03 — Filtering

**Directory:** `Part_03_Filtering/`

Learn how to reduce irrelevant results and improve the quality of enumeration output.

### Labs

- [Lab 11 — Status Code Filtering](Part_03_Filtering/11_Status_Code_Filtering.md)
- [Lab 12 — Response Size Filtering](Part_03_Filtering/12_Response_Size_Filtering.md)
- [Lab 13 — Word and Line Filtering](Part_03_Filtering/13_Word_and_Line_Filtering.md)
- [Lab 14 — Regex Filtering](Part_03_Filtering/14_Regex_Filtering.md)
- [Lab 15 — Wildcard Response Handling](Part_03_Filtering/15_Wildcard_Response_Handling.md)
- [Lab 16 — Combined Filtering](Part_03_Filtering/16_Combined_Filtering.md)

**Expected Outcome:** Identify meaningful responses and manage noisy enumeration results using filtering techniques.

[Open Part 03](Part_03_Filtering/README.md)

---

## Part 04 — Authentication and Configuration

**Directory:** `Part_04_Authentication_and_Configuration/`

Practice scanning environments that require authentication or additional connection configuration.

### Labs

- [Lab 17 — Custom Headers](Part_04_Authentication_and_Configuration/17_Custom_Headers.md)
- [Lab 18 — Cookie-Based Authentication](Part_04_Authentication_and_Configuration/18_Cookie_Based_Authentication.md)
- [Lab 19 — Authenticated Discovery](Part_04_Authentication_and_Configuration/19_Authenticated_Discovery.md)
- [Lab 20 — Proxy Configuration](Part_04_Authentication_and_Configuration/20_Proxy_Configuration.md)
- [Lab 21 — TLS and HTTPS](Part_04_Authentication_and_Configuration/21_TLS_and_HTTPS.md)

**Expected Outcome:** Configure Feroxbuster for authenticated assessments, proxy-based testing, and HTTPS targets.

[Open Part 04](Part_04_Authentication_and_Configuration/README.md)

---

## Part 05 — Real-World Assessments

**Directory:** `Part_05_Real_World/`

Apply previously learned techniques to more realistic web application assessment scenarios.

### Labs

- [Lab 22 — Web Application Assessment](Part_05_Real_World/22_Web_Application_Assessment.md)
- [Lab 23 — CMS Content Discovery](Part_05_Real_World/23_CMS_Content_Discovery.md)
- [Lab 24 — API Endpoint Discovery](Part_05_Real_World/24_API_Endpoint_Discovery.md)
- [Lab 25 — Authenticated Web Assessment](Part_05_Real_World/25_Authenticated_Web_Assessment.md)
- [Lab 26 — Large Web Application Assessment](Part_05_Real_World/26_Large_Web_Application_Assessment.md)
- [Lab 27 — Full Content Discovery Assessment](Part_05_Real_World/27_Full_Content_Discovery_Assessment.md)

**Expected Outcome:** Combine enumeration, filtering, authentication, and configuration techniques in structured assessment workflows.

[Open Part 05](Part_05_Real_World/README.md)

---

## Part 06 — CTF and HTB

**Directory:** `Part_06_CTF_and_HTB/`

Practice web enumeration techniques through CTF-oriented exercises and controlled training environments.

### Labs

- [Lab 28 — Web Enumeration Basics](Part_06_CTF_and_HTB/28_Web_Enumeration_Basics.md)
- [Lab 29 — Hidden Content Discovery](Part_06_CTF_and_HTB/29_Hidden_Content_Discovery.md)
- [Lab 30 — TryHackMe Labs](Part_06_CTF_and_HTB/30_TryHackMe_Labs.md)
- [Lab 31 — HTB Web Enumeration](Part_06_CTF_and_HTB/31_HTB_Web_Enumeration.md)
- [Lab 32 — CTF Content Discovery](Part_06_CTF_and_HTB/32_CTF_Content_Discovery.md)

**Expected Outcome:** Apply Feroxbuster techniques to authorized CTF platforms and web enumeration challenges.

[Open Part 06](Part_06_CTF_and_HTB/README.md)

---

## Part 07 — Automation

**Directory:** `Part_07_Automation/`

Develop reusable automation workflows and learn how to process enumeration results programmatically.

### Labs

- [Lab 33 — Bash Automation](Part_07_Automation/33_Bash_Automation.md)
- [Lab 34 — Python Automation](Part_07_Automation/34_Python_Automation.md)
- [Lab 35 — Batch Target Scanning](Part_07_Automation/35_Batch_Target_Scanning.md)
- [Lab 36 — Output Processing](Part_07_Automation/36_Output_Processing.md)

**Expected Outcome:** Build automated scanning workflows, manage multiple authorized targets, and generate organized reports.

[Open Part 07](Part_07_Automation/README.md)

---

## Recommended Learning Path

Follow the parts in order to build your knowledge progressively:

```text
Part 01 — Basics
       |
       v
Part 02 — Enumeration
       |
       v
Part 03 — Filtering
       |
       v
Part 04 — Authentication and Configuration
       |
       v
Part 05 — Real-World Assessments
       |
       v
Part 06 — CTF and HTB
       |
       v
Part 07 — Automation
```

Each part builds on techniques introduced earlier. Complete the exercises and challenges before moving to the next stage.

---

## Completion Checklist

- [ ] Completed Part 01 — Basics.
- [ ] Completed Part 02 — Enumeration.
- [ ] Completed Part 03 — Filtering.
- [ ] Completed Part 04 — Authentication and Configuration.
- [ ] Completed Part 05 — Real-World Assessments.
- [ ] Completed Part 06 — CTF and HTB.
- [ ] Completed Part 07 — Automation.
- [ ] Practiced the commands in a controlled environment.
- [ ] Completed the practical challenges.
- [ ] Reviewed and understood the scan results.
- [ ] Built reusable enumeration workflows.

---

## Responsible Use

These labs are intended for educational purposes and authorized security testing.

Always obtain explicit permission before scanning systems you do not own or administer.

Use the provided local lab environment, authorized CTF platforms, or other environments where testing is explicitly permitted.

Do not interpret discovered paths or files as vulnerabilities without further validation and appropriate context.

---

## Final Note

The practical labs are designed to turn theoretical knowledge into repeatable skills.

Take your time, understand each command, experiment with different configurations, and document your findings.

The objective is not merely to execute Feroxbuster, but to understand how and why each enumeration technique works.

---

<p align="center">
  <strong>FEROXBUSTER MASTER ACADEMY</strong><br>
  Learn • Discover • Enumerate • Improve
</p>
