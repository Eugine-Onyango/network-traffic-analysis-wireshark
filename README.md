This project demonstrates hands-on network packet sniffing, protocol analysis, display/capture filtering, and forensic credential extraction using Wireshark in a virtualized Kali Linux environment.

Using an Agile-driven Project-Based Learning (PBL) methodology across 5 Sprints, I simulated a real-world network eavesdropping scenario ("Operation Kidnap-The-Cookie") to intercept unencrypted HTTP web traffic, reconstruct TCP streams, extract plaintext authentication credentials, and archive forensic evidence (`.pcapng`).


🛠️ Tech Stack & Environment
Protocol Analyzer: Wireshark v4.4.7
Virtualization:Oracle VirtualBox
Operating System:Kali Linux (x86_64)
Captured Protocols:HTTP, TCP, UDP, DNS, ARP, TLSv1.3
Target Test Environment:** Altoro Mutual (Unencrypted HTTP Login Endpoint)

Agile Sprint Roadmap & Execution:
Sprint 0: Lab Setup & Environment Provisioning.
Created an isolated workspace directory (`~/Desktop/operation_cookie`).
Verified local Wireshark installation and interface bindings (`eth0`, `lo`).
Conducted an initial "Hello World" packet capture to verify live interface responsiveness.

Sprint 1: Interface Anatomy & Packet Sniffing
Configured Network Interface Card (NIC) into Promiscuous Mode to capture all frame traffic across the local broadcast domain.
Analyzed post-capture packet structures across the 3 core Wireshark panes:
Packet List Pane:Global packet catalog.
Packet Details Pane: Layer-by-layer protocol breakdown (Ethernet II -> IP -> TCP -> HTTP).
Packet Bytes Pane: Hexadecimal and ASCII representation with cross-pane highlight synchronization.

Sprint 2: Capture & Display Filter Calibration
Capture Filters (BPF Syntax):Applied `port 80` at the capture engine level to drop non-HTTP traffic prior to memory allocation.
Display Filters:** Filtered live/saved captures using logical operators (`==`, `&&`, `||`) for targeted packet analysis (e.g., `http && ip.src == 192.168.1.200`).
Coloring Rules:** Utilized Wireshark's automated alert system to spot TCP retransmissions, resets, and HTTP payload responses.


Sprint 3: Operation Kidnap-The-Cookie (Forensic Extraction)
Simulated an unencrypted web login attempt to demonstrate the vulnerability of plain-text HTTP communications.
Located target `POST /doLogin` HTTP requests containing application form payloads.
Leveraged Follow TCP Stream to reconstruct the raw, full-duplex conversational session between the client and web server.
Successfully extracted plain-text user credentials:
   `uid=eugine`
`passw=MySecretCookie999`


Sprint 4: Traffic Baselining & Forensic Archiving
Generated **Protocol Hierarchy Statistics** to establish a normal traffic baseline (web traffic accounting for ~14.3% of total frame count).
Analyzed **I/O Graphs** to spot traffic anomalies, burst peaks (60+ packets/sec), and TCP error spikes.
Exported the session capture into a standardized `.pcapng` forensic evidence file (`evidence_heist.pcapng`) for audit preservation.


