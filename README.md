# SOC Lab 09 — Suspicious HTTP Traffic Analysis

## Table of Contents
1. [Executive Summary](#executive-summary)
2. [Incident Ticket (ServiceNow Simulation)](#incident-ticket-servicenow-simulation)
3. [Lab Objectives](#lab-objectives)
4. [Environment Overview](#environment-overview)
5. [Detection Workflow](#detection-workflow)
6. [Traffic Analysis](#traffic-analysis)
7. [Detection Engineering Insights](#detection-engineering-insights)
8. [Evidence](#evidence)
9. [Conclusions](#conclusions)
10. [Next Steps](#next-steps)

---

## Executive Summary

This lab focuses on identifying suspicious HTTP traffic by analyzing anomalous user-agent strings and unexpected web request behavior in packet captures.

While Lab 08 established a baseline of normal HTTP communication, Lab 09 introduces detection-focused analysis. Security analysts must be able to distinguish legitimate web traffic from suspicious activity that may indicate malware, command-and-control communication, or unauthorized tooling.

In this lab, suspicious HTTP traffic was simulated using a spoofed legacy user-agent string and captured using Wireshark. The captured traffic was analyzed to identify indicators of anomalous behavior relevant to SOC investigations.

---

## Incident Ticket (ServiceNow Simulation)

**Incident ID:** INC-0009
**Date/Time Detected:** 2026-04-25 13:33
**Detected By:** SOC Analyst (Lab Simulation)
**Severity:** Medium
**Category:** Network Security
**Subcategory:** Suspicious HTTP Activity

---

### Short Description
Suspicious HTTP GET request observed with a legacy and anomalous User-Agent string indicative of potential malware or unauthorized tooling.

---

### Detailed Description
During packet capture, an HTTP GET request was generated using a spoofed User-Agent string associated with Internet Explorer 6.0, a browser that has been obsolete since 2014. This type of User-Agent is commonly associated with malware, automated scripts, and command-and-control frameworks attempting to blend in with older traffic patterns.

The request was made to `example.com` from the local system. While the destination is benign in this lab environment, the anomalous User-Agent string would trigger further investigation in a real SOC environment.

---

### Indicators of Compromise (IOCs)
- Source IP: 192.168.58.129
- Destination IP: 172.66.147.243
- Destination Domain: example.com
- Protocol: HTTP
- Suspicious User-Agent: `Mozilla/4.0 (compatible; MSIE 6.0)`

---

### Analysis
Packet inspection revealed an HTTP GET request containing a User-Agent string associated with Internet Explorer 6.0. This browser version has been end-of-life since 2014 and its presence in modern network traffic is a strong indicator of suspicious or automated activity.

The server responded with an HTTP 200 OK, confirming the request was processed. No additional malicious payloads were observed in this lab environment, however the anomalous User-Agent string warrants escalation in a production environment.

---

### Impact Assessment
- No confirmed compromise in lab environment
- User-Agent pattern consistent with malware or C2 tooling behavior
- Requires further investigation in a real-world scenario

---

### Response Actions Taken
- Generated suspicious HTTP traffic using spoofed User-Agent string
- Captured traffic using Wireshark
- Applied HTTP display filter
- Identified and documented anomalous User-Agent string
- Analyzed request and response behavior

---

### Recommended Actions
- Create detection rule to alert on legacy or anomalous User-Agent strings
- Monitor for repeated requests using the same suspicious User-Agent
- Correlate with endpoint logs to identify the originating process
- Escalate if observed in a production environment

---

### Status
Escalated — Suspicious Activity Identified

---

## Lab Objectives

- Simulate suspicious HTTP traffic using a spoofed User-Agent string
- Capture and filter HTTP traffic using Wireshark
- Identify anomalous User-Agent strings in packet captures
- Differentiate between normal and suspicious HTTP behavior
- Build detection-focused analysis skills relevant to SOC operations

---

## Environment Overview

**Operating System:** Ubuntu Linux (Virtual Machine)

**Tools Used**
- Wireshark
- curl

**Network Setup**
- Localhost and external web traffic
- Single VM environment

---

## Detection Workflow

### 1. Start Packet Capture in Wireshark

Wireshark was launched from the terminal using the `&` operator to allow simultaneous terminal use. Capture was initiated on the active network interface prior to generating traffic.

**Command:**

```bash
wireshark &
```

---

### 2. Generate Suspicious HTTP Traffic

Suspicious HTTP traffic was simulated by spoofing a legacy User-Agent string associated with Internet Explorer 6.0 using the `curl` command.

**Command:**

```bash
curl -A "Mozilla/4.0 (compatible; MSIE 6.0)" http://example.com
```

---

### 3. Apply Wireshark Filter

The HTTP display filter was applied to isolate web traffic.

**Filter:**

---

### 4. Analyze Captured Packets

The GET request packet was selected and the Hypertext Transfer Protocol section was expanded to inspect the User-Agent string and request headers.

---

## Traffic Analysis

### Suspicious GET Request

The `curl` command issued an HTTP GET request to `example.com` using a spoofed User-Agent string: `Mozilla/4.0 (compatible; MSIE 6.0)`. This string identifies the client as Internet Explorer 6.0, a browser that has been obsolete since 2014.

### HTTP Response

The server responded with an HTTP 200 OK status code. The response included standard headers such as Content-Type, Server, and Transfer-Encoding.

### Why This Is Suspicious

- Internet Explorer 6.0 reached end-of-life in 2014
- Legitimate modern systems do not use this User-Agent
- This string is commonly associated with malware, botnets, and C2 frameworks
- Analysts should treat any legacy or mismatched User-Agent as a detection signal

---

## Detection Engineering Insights

- User-Agent strings are fully visible in unencrypted HTTP traffic
- Legacy User-Agents such as MSIE 6.0 are strong indicators of automated or malicious tooling
- Detection rules should alert on User-Agent strings that are obsolete, empty, or inconsistent with the environment
- HTTP remains a common protocol for C2 communication due to its ability to blend with normal web traffic
- Analysts should correlate suspicious HTTP activity with endpoint telemetry to identify the originating process

---

## Evidence

All screenshots are stored in the repository and demonstrate suspicious HTTP traffic generation and packet-level analysis.

![Suspicious HTTP Capture](suspicious-http-capture.png)
![Suspicious User Agent](suspicious-user-agent.png)
![Suspicious HTTP Response](suspicious-http-response.png)

---

## Conclusions

This lab demonstrated how to identify suspicious HTTP traffic by analyzing anomalous User-Agent strings in Wireshark packet captures. The use of a spoofed legacy User-Agent string is a common tactic in malware and C2 frameworks and represents a key detection signal for SOC analysts.

By comparing this lab against the normal HTTP baseline established in Lab 08, analysts can develop the pattern recognition skills needed to identify anomalous web traffic in real-world environments.

---

## Next Steps

- Lab 10: HTTPS Traffic Analysis
- Examine encrypted web traffic behavior
- Understand TLS handshake and certificate inspection
- Continue building application-layer visibility skills
