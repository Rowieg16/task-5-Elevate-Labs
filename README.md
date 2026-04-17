# task-5-Elevate-Labs
#  Network Traffic Analysis using Wireshark  


## Tools Used  
- Wireshark  

---

##  Objective  
Capture live network packets and identify basic protocols and traffic types.


##  Steps Performed  

1. Installed Wireshark on the system  
2. Opened Wireshark and selected the active network interface (Wi-Fi)  
3. Started packet capture  
4. Generated traffic by:  
   - Browsing websites (Google, YouTube, ChatGPT)  
   - Running: `ping google.com`  
5. Captured packets for approximately 1 minute  
6. Stopped the capture  
7. Applied filters:  
   - `dns`  
   - `tcp`  
   - `http`  
8. Identified different protocols  
9. Exported the capture as a `.pcapng` file  



##  DNS (Domain Name System)

- Observed standard DNS queries and responses  
- Domains resolved:
  - chatgpt.com  
  - www.youtube.com  
  - www.livemint.com  

- Record types identified:
  - A Record (IPv4) → 172.64.155.209  
  - AAAA Record (IPv6) → 2606:4700:...  
  - CNAME Record  
  - SOA Record  

## TCP (Transmission Control Protocol)

- Observed TCP flags:
  - SYN  
  - ACK  
  - FIN  

- Ports observed:
  - 53 (DNS)  
  - 443 (HTTPS)  

## HTTP (Hypertext Transfer Protocol)

- Observed:
  - HTTP GET requests  
  - Server responses  

- Example:
  - Requests to `/ocsp/...`  
  - Responses using OCSP (Online Certificate Status Protocol)  

- IP Details:
  - Source: 172.20.10.5  
  - Destination: 204.79.197.203  

## Output  
Capture File - task5capture.pcapng


## Outcome: 
Hands-on packet analysis ski ls and protocol awareness.

## Learnings  

- Capturing live network traffic  
- Filtering packets using protocols  
- Understanding DNS resolution  
- Analyzing TCP handshake  
- Observing HTTP request-response cycle  
