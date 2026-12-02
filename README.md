# Ai-social-engineering-tabletop
A breakdown of how an AI-driven social engineering attack unfolded during a live tabletop exercise, including the incident response steps taken and the progression of the attack chain.

# Incident Response & Attack Analysis: AI-Enabled Social Engineering & Money Mule Simulation

## Executive Summary & Primary Recommendation

**The single most effective control to break this attack chain is out-of-band verification and mandatory multi-factor authentication (MFA) enforcement.** 

Organizations and individuals must enforce strict out-of-band verification (calling a known, verified phone number or using an independent secure channel) before transferring funds, sharing credentials, or altering financial account details. Pausing, separating the communication channels, and independently verifying requests completely neutralizes social engineering hooks, even when trust and emotional rapport have been artificially manufactured.



## The Scenario

This repository documents findings and mitigations from a live incident response tabletop exercise analyzing an AI-enabled social engineering attack targeting a college student. 

1. **Initial Contact:** The attacker initiated contact via a spear-phishing email pitching a fake career opportunity in Cybersecurity.
2. **Platform Migration:** The conversation was quickly moved off corporate or secure channels to WhatsApp under the guise of casual, direct professional mentoring.
3. **Rapport & Emotional Exploitation:** Over WhatsApp, the attacker built a false sense of trust, listened to the victim's personal life problems, and intentionally engineered an emotional dependency and artificial sense of urgency.
4. **Exploitation & Financial Impact:** Lacking multi-factor authentication (MFA) and account security hygiene, the victim's accounts were compromised. The attacker used her accounts as a conduit for illicit funds, moving large sums of money through her bank account, which ultimately triggered bank fraud alerts.



## Team Findings

* **The Human Element as the Weakest Link:** Attackers leverage AI and psychological profiling not just to write convincing emails, but to build deep emotional rapport on mobile messaging apps. Technical controls fail when human trust is completely manipulated.
* **Lack of Account Hardening:** The absence of multi-factor authentication (MFA) across personal platforms and devices allowed the attacker to easily seize control once credentials were exposed or simulated.
* **Mule Account Trapping:** The victim was unknowingly converted into a money mule, receiving large, suspicious transfers that eventually flagged internal bank compliance triggers.



## Preventative Controls

* **Mandatory Multi-Factor Authentication (MFA):** Enforcing hardware or app-based 2-step verification across all accounts blocks unauthorized device access even if credentials are compromised.
* **Channel Separation & Verification:** Implementing a policy to pause, separate, and independently confirm any instructions involving sensitive data or financial transactions.
* **Digital Hygiene Awareness:** Educating students and professionals on the dangers of moving recruitment or sensitive conversations to unverified consumer messaging apps like WhatsApp.



## What I Learned

Participating in this live simulation provided a raw, real-world perspective on how fast a social engineering attack can escalate from a friendly message to severe financial and legal danger. It reinforced that cybersecurity isn't just about firewalls and code—it's deeply about human psychology, empathy, and building friction into processes before panic or trust overrides good judgment.
