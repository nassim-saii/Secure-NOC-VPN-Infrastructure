Secure Network Architecture with Centralized NOC & VPN
======================================================

**Project Theme:** Study and implementation of a secured network architecture for **TT**.

📌 Project Overview
-------------------

This project addresses critical vulnerabilities in enterprise infrastructure by deploying a resilient, segmented network. It transforms defensive posture from reactive to proactive through real-time monitoring and automated threat detection.

### Key Objectives

*   **Security Reinforcement:** Implementation of a 5-VLAN segmented architecture and redundant pfSense firewalls.
    
*   **Centralized Management:** Operational NOC with a unified Zabbix dashboard supervising 12+ critical hosts.
    
*   **Secure Connectivity:** Encrypted Site-to-Site OpenVPN tunnels for stable inter-branch communication.
    
*   **Proactive Defense:** Active intrusion detection via Suricata integrated with the ELK stack for log correlation.
    

🛠 Technology Stack
-------------------

**CategoryTools Used :**

**Firewall & VPN**

pfSense, OpenVPN

**Monitoring (NOC)**

Zabbix

**IDS/IPS**

Suricata

**SIEM / Logging**

ELK Stack (Elasticsearch, Logstash, Kibana)

**Directory Services**

Windows Server (Active Directory)

**Simulation**

GNS3, VMware

🏗 Network Architecture
-----------------------

The infrastructure is divided into two primary sites:

1.  **Headquarters (Siège):** Features a HA (High Availability) pair of firewalls, a Core/Distribution/Access switching layers, and a dedicated Management VLAN for the NOC.
    
2.  **Branch Office:** Connected via a secure Site-to-Site VPN tunnel, ensuring all data exchanges are encrypted and integral.
    

VLAN Segmentation :

*   **VLAN 100:** DMZ (Services)
    
*   **VLAN 200:** Management (NOC)
    
*   **VLAN 210:** General Staff
    
*   **VLAN 220:** Human Resources
    
*   **VLAN 330:** IT Department
    

📊 Implementation & Results
---------------------------

### 1\. Network Operations Center (NOC)

The NOC provides real-time visibility into the health of all 12+ network devices.

*   **Visual Proof:** CPU, memory, and traffic metrics are tracked via Zabbix agents and SNMP.
    
*   **Alerting:** Instant classification of incidents by severity levels (Critical, Warning, Information).
    

### 2\. Threat Hunting (SIEM & IDS)

Utilizing Suricata for multi-threaded traffic analysis and ELK for visualization.

*   **Detection:** Active monitoring of unauthorized access attempts and network anomalies.
    
*   **Visualization:** Kibana dashboards display top hit alert types and protocol distributions.
    

🚀 How to Replicate
-------------------

1.  **Network Setup:** Import the GNS3 topology file located in /configs.
    
2.  **Firewall:** Restore the pfsense-config.xml to your pfSense instance.
    
3.  **Monitoring:** Import Zabbix templates to start tracking Cisco IOS devices via SNMP.
    
4.  **Security:** Deploy the Suricata engine and point the output to the Logstash instance using the provided configuration.
    

🎓 Author
---------

Saii Nassim

University: TEK-UP

Academic Year: 2025-2026