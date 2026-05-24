# Self-Healing Incident Responder Sandbox

This repository is an isolated sandbox used to test an autonomous, self-healing AI incident response pipeline built in n8n.

## Pipeline Architecture
- **Stage 1:** `AI_Incident_Analyzer` (Gemini) - Reviews raw system crash logs and diagnoses root causes.
- **Human Gate 1:** Manual validation of the initial incident root cause analysis.
- **Stage 2:** `AI_Code_Fixer` (Gemini) - Generates targeted code repairs.
- **Stage 3:** `AI_Code_Reviewer` (Gemini) - Reviews the generated fix for security and syntax bugs.
- **Human Gate 2:** Manual verification of the final code patch before deployment.
- **Deployment:** Live push directly to this repository via n8n.

## Automated Updates
The code file(s) in this repository are managed and automatically updated by the n8n AI workflow when patches are human-approved.
