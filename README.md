 Cyber Security Internship - Task 3
Overview
This repository contains the documentation for Task 3 of the Cyber Security Internship, focusing on Networking Basics for Cyber Security. The primary objective of this task was to develop practical skills in network traffic analysis and packet sniffing.
+2

 Tools & Environment
The project involved hands-on experience with several network diagnostic and monitoring tools:


Primary Tool: Wireshark 


Alternatives Tested: tcpdump and Microsoft Network Monitor 

 Key Concepts Covered
The following fundamental networking concepts were explored during this task:


Identifiers: * IP Address: Functions as a unique identifier for devices on a network.


MAC Address: A hardware-specific identifier tied to the network interface card.


Domain Name System (DNS): Responsible for translating human-readable domain names into IP addresses.

Transport Layer Protocols:


TCP: A reliable, connection-oriented protocol that utilizes a handshake mechanism.


UDP: A faster, connectionless protocol that does not use a handshake.

 Practical Exercises
The internship task included several hands-on activities to demonstrate network monitoring capabilities:


Traffic Capture: Installation of Wireshark to capture live network traffic.


Protocol Filtering: Filtering packets based on specific protocols such as HTTP, DNS, and TCP.


TCP Handshake Observation: Analyzing the three-way handshake process (SYN → SYN-ACK → ACK).


Security Analysis: Identifying the difference between plain-text (HTTP) and encrypted (HTTPS) traffic.


DNS Analysis: Capturing and analyzing DNS queries to resolve domain names.


Data Persistence: Saving captures as .pcap files for future review and analysis.

 Key Observations

TCP Reliability: The three-way handshake is crucial for ensuring reliable communication before data transfer begins.


Encryption Matters: Plain-text HTTP traffic exposes sensitive data, whereas HTTPS secures it using TLS/SSL.


System Visibility: DNS queries can reveal exactly which domains a system is attempting to access.


Threat Detection: Packet sniffing is a powerful method for monitoring network traffic for potential anomalies or cyberattacks.

 Final Outcome
Upon completion of this task, I successfully captured and analyzed network traffic, gaining the ability to distinguish between various protocols and their security implications.