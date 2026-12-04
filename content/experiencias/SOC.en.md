---
title: "What it's like to work in a SOC"
date: 2026-12-01
description: "Here I tell what the day-to-day of someone working in a SOC is like"
tags: ["SOC", "WAF", "logs", "SIEM"]
---

## Tools

| Tool | Use |
|---|---|
| `SIEM` | Platform that collects, normalizes and correlates logs from several sources (firewall, endpoint, servers) to detect threats and raise alerts. Examples: Splunk, Wazuh, Sentinel. |
| `WAF` | Web application firewall: filters and blocks malicious HTTP/HTTPS traffic (SQLi, XSS etc.) before it reaches the application. |
| `CVE` | Standardized, public identifier for known vulnerabilities, in the CVE-YEAR-NUMBER format, maintained by MITRE. |
| `AbuseIPDB` | Collaborative IP reputation database, where users report malicious activity. Handy for checking whether an IP is suspicious during triage. |

## Introduction

Well, I currently have about 6 months of experience in Blue Team, more specifically in the SOC (Security Operations Center), and I'd like to tell you how it's going and what to expect from a Brazilian job opening, for anyone who's curious.

## The job itself

First of all, it's important to understand what a junior SOC analyst (my case) does. You'll be responsible for using and understanding one main tool called a SIEM: its job is to gather all the logs (events) from the endpoints that have a SIEM agent installed and use that as monitoring context. It's worth pointing out that, normally, you as a newbie won't go into a SIEM, like Wazuh for example, and dig through the raw logs there. You'll have a case platform at your disposal. And then you ask me: why? Well, because the SIEM picks up literally EVERY log (event) that happens on the machines and dumps it all into the platform. It would be humanly impossible to analyze everything, given the extremely high informational noise, since that would amount to hundreds of thousands of logs.

That said, in this case platform you'll see the most relevant logs available. They're usually: multiple authentication failures, users connecting to the VPN, authentication on important services such as the Firewall, changes to Active Directory accounts, external devices (printers, keyboards, USB drives) being connected to the endpoint and, of course, attack attempts, be they SQL Injection, XSS and the like.

Most cases will be false positives (legitimate cases, with no malicious impact), but when closing the case you'll have to explain why that is. That's where the analytical part comes in. In cases where there *is* malicious impact, like a web attack that went through with a 200 status code (successful), you'll need to open a ticket and escalate it to the N2 team.

In my case, I'm sort of a Jr. mixed with N2: I go into the WAF, block a malicious IP if needed and, depending on the day, I go into the SIEM and patch the kernel of some Linux machine that's affected by a CVE (a vulnerability already registered in a public database). But I do these things because I want to learn as much as possible; as a newbie, this isn't in your scope of duties.

## Daily routine

The routine is pretty calm. I compare SOC work to being a "digital doorman", since a bunch of cases land on your desk and you have to decide whether the traffic is legitimate and whether you'll let it through or not. And just to be clear: this is in no way meant to belittle the role. It's just an analogy I came up with to explain exactly what I do to people who aren't in the field. I've never been one to dress up and sugarcoat what I do for other people, so this is the term I usually use 🤖.

You'll normally work a 12x36 shift (one day on, one day off). It's usually remote or hybrid (my case), since it doesn't make much sense to go into the office full time just to stare at a computer screen analyzing and triaging cases, when you can do all of that from home.

It's a good routine, once you get used to it. You work most of the day (or night) and come out pretty tired, I won't lie, but to make up for it your next day is free, so you can use it for whatever you want to do. In my case, I work from 07:00 to 19:00. On paper, you work fewer hours per month than someone on a 5x2 shift.

## How to get into the field:

A SOC job is normally the first role you'll get in security (unless you're a beast who already holds a recognized certification, has discovered CVEs or has several validated Bug Bounty findings). If that's not the case, you'll need experience and, normally, for that you'll need an IT background. People in a SOC usually already have experience in Support, Networking or Infrastructure. On top of that, GitHub projects, a certification, an active LinkedIn (🫩) and, of course, having contacts in the field are absurdly helpful for getting in.

### Good luck!

Well, if you read this far, it means you have a genuine interest in the field, and all I can do is wish you good luck. Cybersecurity is going to grow a lot in the coming years and, if we compare it to a race, Brazil is still crawling compared to other countries. But if you take an optimistic view of that fact, it means there's more time to prepare for the opportunities ahead and also, of course, that the bar here is low (unfortunately). That means that if you do the basics well, you really can have realistic chances of getting into the field, even without connections pulling strings for you, which was my case.

Beyond that, happy studying, and always prioritize consistency: never skip a day, do your best every day, and you'll almost inevitably succeed.
