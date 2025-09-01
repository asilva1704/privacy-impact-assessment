# Privacy Impact Assessment (PIA) – COP-MODE

## 📌 Overview
This repository documents a **Privacy Impact Assessment (PIA)** conducted for the **COP-MODE project**, an academic case study developed in the *Security and Privacy* course (IACD, University of Porto).  

The assessment evaluates how **Personally Identifiable Information (PII)** is collected, transmitted, stored, and processed within the COP-MODE setup. It applies the **CNIL PIA methodology**, aligned with **GDPR (General Data Protection Regulation)** and international standards such as **ISO/IEC 29134**.

---

## ✨ Objectives
- Describe and analyze the COP-MODE system and its data flows.  
- Identify **privacy risks** when no protective measures are applied.  
- Propose a **mitigation plan** with both technical and organizational measures.  
- Reassess risks after applying the proposed measures.  
- Demonstrate compliance with GDPR principles such as **data minimization, transparency, privacy by design, and accountability**.  

---

## 📂 Repository Structure
```
privacy-impact-assessment/
├── report/
│   └── Relatorio_PIA_COP_MODE.pdf   # Full PIA report (in Portuguese)
│
├── images/                          # Extracted figures for quick reference
│   ├── 1.png   # Data flow diagram
│   ├── 2.png   # Initial risks table
│   ├── 3.png   # Initial risk matrix
│   ├── 4.png   # Mitigation plan (risks vs measures)
│   ├── 5.png   # Comparative risk table (before vs after)
│   └── 6.png   # CNIL tool risk evolution (before vs after)
│
└── README.md                        # This documentation
```

---

## 🔎 System Characterization
The COP-MODE project involves **data collection campaigns** using smartphones distributed to participants.  
Collected data includes:  

- 📍 GPS location (high sensitivity)  
- 📱 List of installed/used applications (sensitive)  
- 📧 Email addresses (linkability to user identity)  
- 📊 Device technical data & sensor data (moderate sensitivity)  

Data flows through the following stages:  

![Data Flow](images/1.png)  

---

## ⚠️ Initial Risk Assessment
Without protective measures, several risks were identified.  

![Initial Risks Table](images/2.png)  
![Risk Matrix](images/3.png)  

Key risks include:  
- Insecure communication channels (high probability & high severity).  
- Data stored in clear text without encryption.  
- Unauthorized access to the server.  
- Linkability between collected data and email identifiers.  
- Sensitive leakage of applications used.  
- Lack of clear data retention policies.  
- Implicit consent instead of explicit informed consent.  

---

## 🛡️ Mitigation Plan
A detailed corrective action plan was designed to reduce risks.  

![Mitigation Plan](images/4.png)  

Proposed measures include:  
- **Encryption**: AES-256 for data at rest, TLS 1.3 for data in transit.  
- **Access control**: MFA, firewalls, RBAC, ACLs, and continuous monitoring.  
- **Email protection**: asymmetric encryption (RSA) and pseudonymization.  
- **Application data**: hashing with salt and coded lookup tables.  
- **Retention policies**: automatic deletion after 90 days.  
- **Consent**: explicit, informed, and digitally stored proof.  

---

## 📊 Reassessment of Risks
After applying the corrective measures, risks were significantly reduced.  

![Comparative Risk Table](images/5.png)  
![Risk Evolution](images/6.png)  

✅ Major risks such as insecure communication and implicit consent were **completely eliminated**.  
✅ Others (e.g., storage in clear text, unauthorized access, application leakage) were **reduced to medium/low levels**.  
✅ No risks remained at a "high" level after mitigation.  

---

## 📄 Report
The full Privacy Impact Assessment report can be found here:  
📑 [Relatorio_PIA_COP_MODE.pdf](report/Relatorio_PIA_COP_MODE.pdf)

---

## 📜 License
This project is licensed under the **Creative Commons Attribution (CC-BY 4.0)** License.  
You are free to share and adapt the material, provided that proper credit is given.  

---

## 👩‍💻 Authors
Developed by:  
- Ana Sofia Quintero  
- Catarina Abrantes  
- **Liliana Silva**  

As part of the *Security and Privacy* course (IACD, University of Porto).  
Demonstrating expertise in **GDPR compliance, risk analysis, and privacy engineering**.
