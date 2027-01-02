# Windows-11-Troubleshooting-Lab

## Project Overview

This project demonstrates hands-on Windows 11 system administration and IT troubleshooting skills. It focuses on identifying hardware components, reviewing device driver, examining network configurations, and testing network connectivity using built-in Windows utilities.

## Project Objectives

- Identify system hardware and specifications.
- Inspect installed hardware devices and drivers.
- Review network configuration settings.
- Test local network and internet connectivity.
- Verify DNS resolution.
- Document troubleshooting procedures and results.

## Tools Used

- Windows 11
- System Information (msinfo32)
- Device manager (devmgmt.msc)
- Command Prompt
- IP Configuration (ipconfig /all)
- Ping
- NSLookup
- Hostname

## Hardware and Driver Invertory

| Component | Device |
| --- | --- |
| Graphics | Intel UHD Graphics |
| Wi-Fi | Intel Wireless-AC 9560 |
| Ethernet | Realtek PCIe GbE Family Controller |

Driver properties were reviewed, including driver provider, date, version, and digital signer.

## Network Configuration

| Setting | Result |
| --- | --- |
| IPv4 Address | 10.0.0.189 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 10.0.0.1 |
| Primary DNS | 75.75.75.75 |
| Secondary DNS | 75.75.76.76 |

## Network Troubleshooting Results

### 1. Gateway Connectivity

Command: ping 10.0.0.1

- Packets sent: 4
- Packets received: 4
- Packets loss: 0%
- Average response time: 5 ms

Result: Successful communication with the local gateway.

### 2. Internet Connectivity

Command: ping 8.8.8.8

- Packets sent: 4
- Packets received: 4
- Packets loss: 0%
- Average response time: 21 ms

Result: Successful connectivity to an external IP address.

### 3. DNS Resolution

Command: nslookup google.com

Result: DNS resolution test performed to verify hostname lookup.

### 4. Hostname Identification

Command: hostname

Result: Retrieved the computer's hostname using Command Prompt.

## Skills Demonstrated

- Windows 11 troubleshooting
- Hardware identification
- Device Manager navigation
- Driver inspection
- TCP/IP fundamentals
- IP configuration
- Network connectivity testing
- DNS troubleshooting
- Command-line administration
- Technical documentation

## Project Scrennshots

Screenshots documenting the troubleshooting process are available in the screenshots folder.

## Conclusion

This project provided practical experience using Windows troubleshooting tools to inspect hardware, review network configurations, and evaluate netwrok connectivity. These exercises helped strengthen my foundational IT support and hardware troubleshooting skills.
