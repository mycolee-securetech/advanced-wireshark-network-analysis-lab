# Advanced Wireshark Network Analysis Lab

**Author:** Mycolee SecureTech  
**Focus:** Advanced Network Traffic Analysis | Cybersecurity | SOC Analyst Training

## Project Overview

The Advanced Wireshark Network Analysis Lab is a hands-on cybersecurity project focused on examining network traffic, investigating communication patterns, and identifying suspicious or abnormal network activities.

Building on my foundational Wireshark experience, this project explores advanced packet inspection and protocol analysis techniques used by network security professionals and Security Operations Center (SOC) analysts.

The lab involves capturing and analysing network packets, applying advanced display filters, investigating network protocols, and interpreting traffic behaviour to understand potential security issues.

## Project Objectives

- Develop advanced skills in network packet analysis.
- Apply Wireshark display filters to isolate relevant traffic.
- Investigate TCP connections and communication errors.
- Analyse DNS requests and responses.
- Examine HTTP and TLS network traffic.
- Follow TCP streams to understand communication sessions.
- Identify unusual network behaviour and potential security indicators.
- Interpret packet statistics and network conversations.
- Produce clear technical findings and investigation reports.

## Tools and Technologies

- Wireshark
- Windows / Kali Linux
- Network packet capture files (PCAP)
- TCP/IP networking protocols
- DNS, HTTP, TLS and other network protocols

## Lab Exercises

This section will be updated as each exercise is completed.

1. Advanced Display Filters and Traffic Isolation
2. TCP Three-Way Handshake Analysis
3. TCP Retransmissions, Resets and Connection Issues
4. DNS Traffic Investigation
5. HTTP Traffic and Suspicious Web Requests
6. TLS/HTTPS Traffic Analysis
7. Following and Analysing TCP Streams
8. Identifying Unusual Network Behaviour
9. Packet Statistics and Conversation Analysis
10. Network Security Investigation and Final Report

## Evidence and Documentation

Each exercise will include:

- Exercise objective
- Commands or Wireshark filters used
- Explanation of the analysis
- Results and observations
- Security significance
- Screenshots and packet capture evidence

## Exercise 1: Advanced Display Filters and ICMP Traffic Analysis

### 1. Objective

The objective of this exercise was to capture live network traffic using Wireshark, generate ICMP traffic, and apply a display filter to isolate specific packets for investigation.

### 2. Lab Environment

- Operating System: Kali Linux
- Analysis Tool: Wireshark
- Network Interface: eth1 (NAT)
- Kali IP Address: 10.0.3.15
- Destination IP Address: 8.8.8.8

### 3. Commands and Filters Used

**Command to check the network interface:**

```bash
ip addr show eth1
```

**Command to generate ICMP traffic:**

```bash
ping -c 10 8.8.8.8
```

**Wireshark Display Filter:**

```text
icmp
```

### 4. Explanation

The `ip addr show eth1` command was used to verify the network interface and identify its assigned IP address.

The ping command sent 10 ICMP Echo Requests to 8.8.8.8 and received responses.

The Wireshark display filter `icmp` isolated ICMP packets from the captured network traffic.

### 5. Results and Findings

The ping test produced the following results:

- Packets transmitted: 10
- Packets received: 10
- Packet loss: 0%
- Average response time: 44.948 ms

Wireshark successfully displayed ICMP Echo Requests and Echo Replies.

This confirmed that the Kali machine was communicating with the destination and that Wireshark could capture and isolate the traffic.

### 6. Security Relevance

ICMP traffic analysis helps security analysts understand network connectivity and identify unusual patterns.

It can also support investigations involving unexpected ping activity, network reconnaissance, and connectivity problems.

### 7. Evidence

- Screenshot: `exercise-01-icmp-display-filter.png`
- Packet capture: `exercise-01-icmp-traffic.pcap`

![Exercise 1 - ICMP Display Filter](screenshots/exercise-01-icmp-display-filter.png)

The PCAP file was saved locally for further packet inspection.

### 8. Key Learning

I learned how to capture live network traffic, generate ICMP packets, apply Wireshark display filters, and distinguish between Echo Requests and Echo Replies.

**Exercise Status: Completed**

## Learning Outcomes

By completing this project, I aim to strengthen my ability to:

- Interpret network communication at packet level.
- Investigate suspicious network traffic.
- Recognise unusual protocol behaviour.
- Understand network-based security indicators.
- Document investigation findings professionally.

## Relevance to SOC Analyst Work

Network traffic analysis is an important SOC skill. Security analysts use packet analysis to investigate suspicious connections, troubleshoot communication issues, examine possible malicious activity, and support incident investigations.

This project provides practical experience with techniques that can support network security monitoring and incident investigation.

## Project Status

**In Progress**

---

**Mycolee SecureTech**  
Cybersecurity Student | SOC Analyst in Training
