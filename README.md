# Automated SOC Alert Enrichment & Incident Notification Pipeline (Wazuh SIEM + Shuffle SOAR + Slack)

## Project Overview
This project implements an end-to-end **Security Operations Center (SOC)** automation pipeline that detects endpoint security events, enriches Indicators of Compromise (IoCs) with threat intelligence, and delivers actionable alert notifications to analysts in real time.

By integrating **Wazuh SIEM**, **Shuffle SOAR**, **VirusTotal v3**, and **Slack**, this workflow eliminates manual alert triage overhead and accelerates Mean Time to Respond (MTTR).

---

## System Architecture

```text
+-----------------------+       Logs / Telemetry       +------------------------+
|  Windows 10 Endpoint  | ---------------------------> |   Wazuh SIEM Manager   |
|    (Wazuh Agent)      |                              |    (Ubuntu Server)     |
+-----------------------+                              +------------------------+
                                                                   |
                                                      JSON Alert Webhook (HTTP POST)
                                                       (Host-Only Network .56.x)
                                                                   v
+-----------------------+      Enriched Alert Card     +------------------------+
|    Slack Workspace    | <--------------------------- |      Shuffle SOAR      |
|  (#general Channel)   |     (Incoming Webhook)       |  (Docker / Ubuntu VM)  |
+-----------------------+                              +------------------------+
                                                                   |
                                                         IoC IP/Hash Lookup
                                                                   v
                                                       +------------------------+
                                                       |    VirusTotal v3 API   |
                                                       +------------------------+
#Lab Infrastructure
Component              Role                                Environment/ Details
Windows 10 VM      Monitored Endpoint              Oracle VirtualBox Guest with Wazuh Agent installed
Wazuh Manager VM   SIEM & Log Analysis            Ubuntu Server (192.168.56.x) forwarding high-severity rules
Shuffle SOAR       VMOrchestration & Automation    Ubuntu Server (192.168.56.105) running Shuffle Docker stack
VirusTotal v3      Threat Intelligence             REST API enrichment for extracted destination IPs and file hashes
Slack              Analyst Notification             Incoming Webhook posting formatted JSON alert cards to #general


#Workflow Breakdown
1)Detection & Ingestion (Webhook 1):

Wazuh monitors endpoint telemetry and triggers an integration rule whenever an alert reaches Severity Level >= 10.

Wazuh sends the structured JSON alert payload via POST request to Shuffle's REST webhook endpoint (http://192.168.56.105:5001/api/v1/hooks/<WEBHOOK_ID>).

2)Threat Intelligence Enrichment (Virustotal v3):

Shuffle parses the incoming JSON payload ($exec.data.win.eventdata.destinationIp) and queries VirusTotal v3 to check reputation scores and malicious detections.

3)Automated Analyst Alerting (Http 1):

Shuffle formats the alert metadata—Rule Description ($exec.rule.description), Severity Level ($exec.rule.level), Agent Name ($exec.agent.name), and Target IP—into a structured JSON payload and posts it directly to Slack #general.

#Setup & Deployment Guide
1. Configure Wazuh Manager Integration
Add the <integration> block from configs/wazuh-ossec-integration.xml into /var/ossec/etc/ossec.conf on your Wazuh Manager and restart the service:

Bash
sudo systemctl restart wazuh-manager
2. Import Workflow into Shuffle SOAR
Open the Shuffle web interface (https://<SHUFFLE_IP>:3443) and navigate to Workflows.

Click Import Workflow and upload configs/wazuh-alert-enrichment.json.

Open the Virustotal v3 node and enter your VirusTotal API key.

Open the Http 1 node and replace YOUR_SLACK_WEBHOOK_URL with your Slack Incoming Webhook URL.

Click Start on Webhook 1 and save the workflow.

#Engineering & Troubleshooting Notes
During multi-VM deployment on a single host machine, running three VirtualBox VMs concurrently (Windows 10, Wazuh, and Shuffle with OpenSearch) caused hypervisor CPU scheduling contention (watchdog: BUG: soft lockup) and OpenSearch http2 header timeouts during background container spawns.

Root-Cause Isolation & Mitigation:

Hypervisor Optimization: Adjusted Shuffle VM processor allocation to 2 vCPUs with KVM paravirtualization and stopped non-essential background containers (tenzir-node) to reduce memory and CPU overhead.

Component-Level Verification: Independently validated the SIEM-to-SOAR webhook ingestion layer via direct JSON POST requests ({"success": true}) and verified Slack payload formatting and delivery through Shuffle's action runner.


Execution ProofPipeline 
StageVerification Screenshot
1.Wazuh SIEM Detection
2.Shuffle SOAR Canvas
3.Webhook Payload & Run
4.Slack Incident Alert