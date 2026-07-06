# Phase 4B — HTTPS/TLS Bonus

**Name:** Sheyma Naghshbandi  
**Student ID:** 40017023157  

## Project overview

This section documents the HTTPS/TLS bonus for Phase 4B of the Wireshark/Socket project.  
The goal is to send an HTTPS request with `curl`, capture the traffic in Wireshark, and inspect the TLS handshake.

According to the project PDF, the HTTPS/TLS bonus requires:
- running `curl` over HTTPS,
- capturing the encrypted traffic in Wireshark,
- identifying the TLS handshake packets (`Client Hello`, `Server Hello`, and certificate exchange),
- explaining that HTTP headers are not visible as plain text because TLS encrypts the payload,
- and including the capture file and screenshots in the submission package.

## Environment

- Operating System: Windows 10
- Capture tool: Wireshark
- Request tool: `curl.exe`
- Target URL: `https://example.com`

## Folder structure

Place all screenshots and capture files inside the `captures` folder:

```text
project2-phase4/
├── README.md
└── captures/
    ├── PowerShell.png
    ├── Packet-list.png
    ├── Packet-21.png
    ├── Packet-24.png
    ├── Packet-27.png
    ├── Packet-35.png
    ├── phase4-B.pcap
    └── phase4-B.pcapng
```

## Step-by-step workflow

### 1) Start Wireshark
Open Wireshark and begin capturing on the active network interface.

### 2) Run the HTTPS request
In PowerShell, run:

```powershell
curl.exe https://example.com
```

This sends a normal HTTPS request and triggers a TLS handshake.

### 3) Stop capture and save the file
After the page loads, stop the capture and save it as both:
- `captures/phase4-B.pcap`
- `captures/phase4-B.pcapng`

### 4) Filter for TLS traffic
Use a Wireshark display filter such as:

```text
tls
```

or:

```text
tcp.port == 443
```

### 5) Inspect the handshake packets
Find and document these packets:

- **Packet 21** — Client Hello
- **Packet 24** — Server Hello
- **Packet 27** — Certificate / Certificate Status
- **Packet 35** — Application Data

## Packet analysis

### Packet 21 — Client Hello
The Client Hello packet shows the start of the TLS handshake.  
Important fields to record:
- TLS version
- source IP
- destination IP
- source port
- destination port
- SNI (Server Name Indication)

For this capture, the SNI value is:

- `example.com`

### Packet 24 — Server Hello
The Server Hello packet shows the server's TLS response.  
Important fields to record:
- TLS version
- selected cipher suite
- source IP
- destination IP
- source port
- destination port

### Packet 27 — Certificate
The certificate packet contains the server certificate data.  
Important fields to record:
- certificate
- subject
- issuer
- validity information

### Packet 35 — Application Data
This packet shows encrypted application data after the handshake.  
This is the evidence that HTTP content is no longer visible as plain text.

## Why HTTP headers are not visible

After the TLS handshake completes, the HTTP request and response are carried inside encrypted TLS Application Data records.  
Because of this encryption, Wireshark does not display the HTTP headers as readable plain text in a normal capture.

## Screenshots

### 1. PowerShell screenshot
This screenshot should show the command:

```powershell
curl.exe https://example.com
```

![PowerShell screenshot](captures/PowerShell.jpeg)

### 2. Packet list screenshot
This screenshot should show the TLS packet list with the important packets visible.

![Packet list screenshot](captures/Packet-list.jpeg)

### 3. Packet 21 screenshot
This screenshot should show **Client Hello** and the TLS fields for Packet 21.

![Packet 21 screenshot](captures/Packet-21.jpeg)

### 4. Packet 24 screenshot
This screenshot should show **Server Hello** and the TLS fields for Packet 24.

![Packet 24 screenshot](captures/Packet-24.jpeg)

### 5. Packet 27 screenshot
This screenshot should show **Certificate** and/or **Certificate Status** for Packet 27.

![Packet 27 screenshot](captures/Packet-27.jpeg)

### 6. Packet 35 screenshot
This screenshot should show **Application Data** for Packet 35.

![Packet 35 screenshot](captures/Packet-35.jpeg)

## Observations

- The TLS handshake is visible in Wireshark.
- The `Client Hello` includes the SNI field with `example.com`.
- The `Server Hello` shows the negotiated TLS parameters.
- The certificate packet contains the server certificate.
- The application data is encrypted, so the HTTP headers are not readable as plaintext.

## Submission checklist

- [ ] `README.md`
- [ ] `captures/PowerShell.jpeg`
- [ ] `captures/Packet-list.jpeg`
- [ ] `captures/Packet-21.jpeg`
- [ ] `captures/Packet-24.jpeg`
- [ ] `captures/Packet-27.jpeg`
- [ ] `captures/Packet-35.jpeg`
- [ ] `captures/phase4-B.pcap`
- [ ] `captures/phase4-B.pcapng`

## Notes

This document matches the HTTPS/TLS bonus requirements from the project PDF and is written for the Phase 4B submission only.
