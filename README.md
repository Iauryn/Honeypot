Lauryn's Honeypot | Project status: **BETA** 

# T-Pot Honeypot: Automated Threat Capture, Containment & SIEM Integration

## Project Overview
This project documents the deployment, network containment, and detection engineering of a multi-honeypot deception platform using **T-Pot (`tpotce`)**. Hosted on a dedicated virtual machine within an isolated Demilitarized Zone (DMZ) VLAN, the environment captures real-world automated reconnaissance, credential brute-forcing, and malware payloads from the public internet while streaming high-fidelity attack telemetry into a centralized **Wazuh SIEM**.

---

## Architecture & Containment Strategy
Because deception infrastructure intentionally invites untrusted internet traffic, strict multi-layer isolation was engineered to prevent lateral movement into internal management or personal networks:

* **Dedicated Virtualization & DMZ Segmentation:** Deployed on a standalone Linux VM tagged to an isolated DMZ VLAN at the hypervisor and managed switch layers (`802.1Q`).
* **Asymmetric Routing & VPN Policy Bypass:** Configured router-level policy routing to exclude the DMZ subnet from outbound VPN tunnels, ensuring symmetric WAN ingress/egress routing while preventing external probes from traversing private VPN interfaces.
* **Strict Inter-VLAN Egress Filtering:** Enforced default-deny firewall rules blocking the DMZ from initiating connections to internal management, application, or IoT subnets. Only explicitly allowlisted, unidirectional telemetry traffic to the Wazuh SIEM manager is permitted.
* **Management Plane Separation:** Segregated exposed honeypot service ports from administrative SSH and web visualization interfaces, restricting management access exclusively to authenticated local and mesh-VPN administrators.

```mermaid
flowchart LR
    WAN((Public Internet<br/>Scanners & Bots)) -->|Port-Forwarded<br/>Honeypot Ports| FW[OpenWrt Edge Firewall]
    ADMIN[Authenticated Admin<br/>Local / Tailscale VPN] -.->|Restricted Mgmt Access| FW

    subgraph DMZ ["Isolated DMZ VLAN"]
        FW --> TPOT[T-Pot Honeypot VM]
        subgraph SENSORS ["Decoy & IDS Containers"]
            COWRIE[Cowrie<br/>SSH / Telnet Trap]
            SURICATA[Suricata<br/>Network IDS]
            WEB[Web & Protocol<br/>Honeypots]
        end
        AGENT[Wazuh Endpoint Agent]
        TPOT --- SENSORS
        SENSORS -->|JSON Attack Logs| AGENT
    end

    subgraph SIEM ["Isolated Security Plane"]
        WAZUH[Wazuh SIEM Manager<br/>Custom Detection Rules]
    end

    AGENT -->|Unidirectional Allowlisted<br/>Telemetry| WAZUH
    DMZ x--x|Default-Deny Egress| INTERNAL[Management & App VLANs]
```

---

## Threat Detection & SIEM Integration
To correlate external threat intelligence with internal security monitoring, the T-Pot host was onboarded into **Wazuh SIEM** with custom detection engineering:

### 1. Telemetry Ingestion
Configured the Wazuh agent to monitor T-Pot's structured JSON log streams directly from the sensor storage volumes:
* **Cowrie (`cowrie.json`):** Captures SSH/Telnet authentication attempts, interactive post-exploitation shell commands, and downloaded/uploaded payload hashes (`SHA-256`).
* **Suricata (`eve.json`):** Captures network-layer intrusion signatures, anomalous protocol handshakes, and exploit delivery attempts.

### 2. Custom Detection Rules & Alert Noise Reduction
Engineered custom XML rules in `local_rules.xml` mapped to **MITRE ATT&CK** techniques to separate actionable post-exploitation behavior from high-volume background scanner noise:
* **Noise Suppression (`Level 0`):** Dropped routine automated failed login attempts (`cowrie.login.failed`) prior to indexing to preserve SIEM storage and reduce analyst alert fatigue.
* **Initial Access (`T1078` / `T1110`):** Triggered medium-severity alerts upon successful credential authentication into decoy services (`cowrie.login.success`).
* **Execution (`T1059`):** Triggered high-severity alerts when attackers executed post-exploitation shell commands inside the trap (`cowrie.command.input`).
* **Ingress Tool Transfer (`T1105`):** Triggered critical alerts (`Level 12`) with captured `SHA-256` file hashes whenever malware payloads were downloaded or staged (`cowrie.session.file_download`).

---

## Key Engineering Challenges & Solutions
* **Preventing Asymmetric VPN Routing:** Resolved packet drops on incoming WAN probes caused by gateway VPN policies by excluding the DMZ VLAN from client VPN routing tables while maintaining encrypted mesh access for administrative interfaces.
* **Balancing Visibility vs. Indexer Storage:** Tuned Wazuh JSON decoders and rule severity thresholds using `wazuh-logtest` to filter out thousands of daily dictionary-attack failures while retaining 100% visibility into post-compromise commands and malware artifacts.
* **Zero-Trust Containment Validation:** Audited firewall zone policies and verified via packet testing that compromised containers inside the DMZ cannot enumerate or reach internal hypervisor or application subnets.

---

## Future Enhancements
* **Automated Hash Reputation Enrichment:** Connect Wazuh's VirusTotal integration to automatically query captured `SHA-256` malware hashes from Cowrie sessions.
* **Dynamic Blocklist Generation:** Export top repeat offending source IPs from Wazuh/T-Pot telemetry into an automated edge firewall blocklist.
