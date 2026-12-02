# Ai-social-engineering-tabletop
How an AI-driven social engineering attack unfolded during a live tabletop exercise, including the incident response steps taken and the progression of the attack.



## Executive Summary & Primary Recommendation

**The single most effective control to break this attack chain is out-of-band verification and mandatory multi-factor authentication (MFA) enforcement.** 

For organizations or individuals to transfer money, provide credentials, or change information on their financial accounts, out-of-band verification should be put in place (phone call to a pre-known, verified phone number). A pause between conversations and separate communication channels makes any social engineering technique useless, regardless of the fact that trust or rapport has been created artificially.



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

Being part of this live simulation gave me an authentic insight into the speed at which social engineering can progress from a harmless interaction to something very dangerous from both a financial and legal point of view. It helped me understand that cybersecurity is not just about technology but also human psychology and empathy.
