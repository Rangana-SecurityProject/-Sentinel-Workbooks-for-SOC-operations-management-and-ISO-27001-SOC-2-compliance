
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

**Metrics should include:**

- Open incidents
- New incidents
- Incidents by MITRE ATT&AC tackticks
- Mean Time to Detect (MTTD)
- Mean Time to Respond (MTTR)
- Data Connector Health

<img width="1902" height="879" alt="image" src="https://github.com/user-attachments/assets/58d25b9d-cb4a-4c52-b3d7-bed88a17c6a8" />

Add Time Range Parameter

<img width="1882" height="881" alt="image" src="https://github.com/user-attachments/assets/e845ae9e-479a-489a-9cc6-8c21fdd25bc2" />

<img width="1913" height="886" alt="image" src="https://github.com/user-attachments/assets/73133ff0-4f11-4247-9325-b7df83357013" />


<img width="1915" height="881" alt="image" src="https://github.com/user-attachments/assets/b1900867-8037-4a38-a444-96ac5bbc506c" />


<h3>Sample KQL Queries</h3>

<h4>Open Incidents</h4>

SecurityIncident

| summarize arg_max(TimeGenerated, *) by IncidentNumber

| where Status in ("New", "Active")

| summarize OpenIncidents = count()



<h4>New Incidents</h4>

SecurityIncident

| summarize arg_max(TimeGenerated, *) by IncidentNumber

| where CreatedTime {TimeRange}

| summarize NewIncidents = count()


<h4>Average MTTR</h4>

SecurityIncident

| summarize arg_max(TimeGenerated, *) by IncidentNumber

| where Status == "Closed" and ClosedTime {TimeRange}

| summarize AvgMTTRMinutes = round(avg(datetime_diff('minute', ClosedTime, CreatedTime)), 1)


<h4>Incidents Severity Distribution</h4>

SecurityIncident

| where TimeGenerated {TimeRange}

| summarize arg_max(TimeGenerated, *) by IncidentNumber

| summarize Count = count() by bin(CreatedTime, 1h), Severity




---

### 2. Management Summery Workbook

Provides a high-level overview of Organization's security performance, operational effectiveness and compliance posture to make decisions and actionable business insights.

**Metrics Should Include:**

- Total Incidents
- Weekly Trends
- Compliance Status
- Mean Time to Respond (MTTR)
- Top attack sources
- Incident trends
- Analyst workload distribution


<img width="1898" height="885" alt="image" src="https://github.com/user-attachments/assets/ca047bc4-f615-4cb4-94ab-2d28f874a52c" />


<h3>Sample KQL Queries</h3>

<h4>Total Incidents</h4>
SecurityIncident

| where TimeGenerated {TimeRange}

| summarize arg_max(TimeGenerated, *) by IncidentNumber

| summarize TotalIncidents = count()



<h4>Incident trends</h4>

SecurityIncident

| where TimeGenerated {TimeRange}

| summarize Count = dcount(IncidentNumber) by bin(TimeGenerated, 7d), Severity

| project TimeGenerated, Severity, Count


---


### 3. Compliance Audit Dashboard

**Metrics Should Include:**

- Total Sign-ins 
- UEBA Anomalies 
- Incident Response Summary 
- Records Retained
- Active threat indicators
- Role assignment changes
- Privileged user sign-ins







  Total Sign-ins 
  UEBA Anomalies 
  Incident Response Summary 
  Records Retained
  Active threat indicators
  Role assignment changes
  Privileged user sign-ins




