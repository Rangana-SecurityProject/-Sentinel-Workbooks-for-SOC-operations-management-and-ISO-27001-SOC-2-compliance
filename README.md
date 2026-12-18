
# Microsoft Sentinel Workbooks for SOC Operations, Management Review and ISO 27001 / SOC 2 Compliance

## Project Overview
Three production quality dashboards (Workbooks) Design and Compliance Reporting  inside Microsoft Sentinel, a SoC Operations dashboard for Analysts, a Management Summary Workbook for Leadership, and a Compliance Audit Workbook aligned to ISO 27001 and SOC2 for Auditors.

## Project Objectives

- Build executive and analyst-focused security dashboards.
- Monitor SOC performance and security incidents.
- Visualize security events and threat activity.
- Support evidence collection for ISO 27001 audits.
- Support SOC 2 security monitoring and reporting requirements.
- Demonstrate Microsoft Sentinel workbook development skills.
- Improve security visibility and operational decision-making.

---

## Technologies Used

- Microsoft Sentinel
- Azure Monitor
- Log Analytics Workspace
- Kusto Query Language (KQL)
- Microsoft Defender Integration
- Azure Resource Manager (ARM)
- Microsoft Entra ID
- Microsoft Defender for Cloud

---

## Workbook Features

### 1. SOC Operations Dashboard

Provides a centralized operational view of the security environment. Daily operations dashboard which visualize Analysts the current threat picture in seconds.

**Metrics able to Include:**

- Open incidents
- Closed incidents
- Incident severity distribution
- Mean Time to Detect (MTTD)
- Mean Time to Respond (MTTR)
- Top attack sources
- Incident trends
- Analyst workload distribution

<img width="1902" height="879" alt="image" src="https://github.com/user-attachments/assets/58d25b9d-cb4a-4c52-b3d7-bed88a17c6a8" />

Add Time Range Parameter

<img width="1882" height="881" alt="image" src="https://github.com/user-attachments/assets/e845ae9e-479a-489a-9cc6-8c21fdd25bc2" />

<img width="1913" height="886" alt="image" src="https://github.com/user-attachments/assets/73133ff0-4f11-4247-9325-b7df83357013" />


<img width="1915" height="881" alt="image" src="https://github.com/user-attachments/assets/b1900867-8037-4a38-a444-96ac5bbc506c" />



---

### 2. Management Summery Workbook

Provides a high-level overview of Organization's security performance, operational effectiveness and compliance posture to make decisions and actionable business insights.

**Metrics Included:**

- Security Overview
- SOC Performance
- Threat Activity
- Compliance Status
- Mean Time to Respond (MTTR)
- Top attack sources
- Incident trends
- Analyst workload distribution


<img width="1898" height="885" alt="image" src="https://github.com/user-attachments/assets/ca047bc4-f615-4cb4-94ab-2d28f874a52c" />

###Sample KQL Queries###

<h3>Total Incidents</h3>
SecurityIncident

| where TimeGenerated {TimeRange}

| summarize arg_max(TimeGenerated, *) by IncidentNumber

| summarize TotalIncidents = count()



<h3>Incident trends<h3></h3>

SecurityIncident

| where TimeGenerated {TimeRange}

| summarize Count = dcount(IncidentNumber) by bin(TimeGenerated, 7d), Severity

| project TimeGenerated, Severity, Count


---


### 3. ISO 27001 Compliance Dashboard


Structured, time-stamped and traceable evidence to ensure security controls are working  and ready for the auditors review.
