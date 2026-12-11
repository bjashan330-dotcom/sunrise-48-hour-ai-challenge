# Sunrise Multispeciality Hospital — The 48-Hour AI Challenge

**Course:** Prompt Engineering, AI & ML (Assessment 1)  
**Program:** MBA Healthcare Management, Chitkara Business School  
**Case Context:** Management Trainee Evaluation for CEO Dr. Kavita Bedi (Sunrise Multispeciality Hospital, Ludhiana)

---

## Overview

This repository contains the complete deliverables for **The 48-Hour AI Challenge**, an applied healthcare management audit evaluating where generative AI tools add operational value and where they introduce clinical, financial, or policy risks.

## Repository Contents

* **`Sunrise_Hospital_48Hr_AI_Challenge_All_Missions.docx`** — Executive brief to CEO Dr. Kavita Bedi followed by detailed mission-by-mission reports (Missions 1–4).
* **`Sunrise_Hospital_48Hr_AI_Challenge_Master_Workbook.xlsx`** — Master AI Diary (7-column prompt log) alongside dedicated audit, classification, and dynamic financial modeling worksheets.

---

## Mission-Wise Summary

### Mission 1: The Trust Test (Medical Literature Verification)
* **Objective:** Tested ChatGPT, Gemini, and Claude on retrieving published Indian dialysis outcome studies.
* **Key Finding:** ChatGPT fabricated two plausible-sounding studies that do not exist in PubMed or journal archives; Gemini blended real Indian CKD Registry authors with an incorrect journal; Claude was the most transparent by proactively advising citation verification.

### Mission 2: The Patient Letter (Zero-Shot vs. R-T-C-F-C Prompting)
* **Objective:** Created pre-operative fasting (NPO) instructions in English and Hindi for patients in Ludhiana.
* **Key Finding:** Applying the **R-T-C-F-C** (*Role, Task, Context, Format, Constraints*) framework improved quality from **2.0/5 to 4.5/5**, addressing local dietary habits (morning tea/milk), plain water cutoffs, and diabetes/hypertension medication safety.

### Mission 3: The Complaint Pile (Zero-Shot vs. Few-Shot Triage)
* **Objective:** Categorized 10 patient complaints across *Billing*, *Waiting time*, *Staff behaviour*, *Cleanliness*, and *Clinical care*.
* **Key Finding:** Zero-shot classification achieved **90% accuracy (9/10)**, misclassifying a 7-hour cashless TPA discharge delay as *Waiting time*. Adding 3 solved examples (few-shot prompting) raised accuracy to **100% (10/10)** by routing TPA clearance issues to *Billing*.

### Mission 4: The Dialysis Decision (Chain-of-Thought & Policy Twist)
* **Objective:** Evaluated a 10-machine dialysis unit (Rs 1.5 crore capex, Rs 2,500/session, 45% variable cost, Rs 6 lakh monthly fixed cost) and analyzed competition from a nearby free PMNDP district hospital unit and PM-JAY coverage.
* **Key Finding:**
  * **Base Case (70% Occupancy / 546 sessions):** Generates **Rs 1,50,750/month** net profit with a **99.5-month (~8.29-year)** payback period.
  * **Break-Even Threshold:** **437 sessions/month (55.94% occupancy)**.
  * **Policy Twist (55% Occupancy / 429 sessions):** Drops below break-even to a **-Rs 10,125/month loss**.
  * **Verdict:** **Go with Conditions** — launch in phases (6 machines initially), differentiate on evening/Sunday shifts and strict infection isolation, and balance corporate/TPA volume with self-pay slots.

---

## Academic Integrity & Verification Note
All AI outputs, mathematical formulas, and government healthcare scheme rules (`pmndp.mohfw.gov.in` and `pmjay.gov.in`) were independently audited and verified in Excel prior to submission.
