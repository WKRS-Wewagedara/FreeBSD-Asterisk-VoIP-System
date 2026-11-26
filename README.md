# Secure VoIP & Video Communication System

## Project Overview

This project was developed as part of the Voice and Video over IP module at NSBM Green University.

The main objective was to deploy and configure a Voice and Video over IP communication system using FreeBSD and Asterisk PBX in a virtualized network environment.

The project focuses on real-time communication, network security, server configuration and VoIP troubleshooting.

## Technologies & Tools

- FreeBSD
- Asterisk PBX
- Oracle VirtualBox
- PJSIP
- Linphone
- Zoiper
- MicroSIP
- PF Firewall
- OpenSSL
- Fail2Ban
- Wireshark
- tcpdump
- PuTTY

## Key Implementations

- FreeBSD virtual machine installation
- Bridged network configuration
- Asterisk PBX installation and configuration
- SIP endpoint registration
- Dialplan configuration
- Voice and video calling
- PF Firewall configuration
- SIP signalling security using TLS
- Multi-user conference calling using ConfBridge
- NAT traversal configuration
- Fail2Ban configuration
- SIP and RTP packet analysis using Wireshark
- Practical exposure to physical PBX integration

## Network Architecture

The system consists of a FreeBSD virtual machine running Asterisk PBX, connected to a local area network through bridged networking.

Softphone clients communicate through the Asterisk server using SIP signalling and RTP media protocols.

## Testing and Results

| Test | Status |
|---|---|
| FreeBSD server installation | Passed |
| Asterisk service verification | Passed |
| SIP endpoint configuration | Completed |
| SIP extension registration | Passed |
| Hello World audio playback | Passed |
| Voice calling | Passed |
| Video calling | Passed |
| PF firewall activation | Passed |
| TLS transport configuration | Verified |
| Conference calling | Passed |
| Fail2Ban configuration | Completed |
| Fail2Ban log-filter testing | Verified |
| SIP packet capturing | Completed |
| Physical PBX practical activity | Completed |

## Troubleshooting Experience

### Problem 1: SIP Transport Configuration

Asterisk failed to load the required UDP transport configuration, causing SIP communication issues.

**Solution:**

Reviewed the pjsip.conf configuration file, identified duplicate transport definitions and removed the duplicate configuration.

### Problem 2: SIP Registration Failure

A softphone client failed to register with the Asterisk server.

**Solution:**

Reviewed the SIP account configuration and corrected the incorrect server address.

### Problem 3: Firewall-Related Communication Issues

Firewall rules affected VoIP connectivity during testing.

**Solution:**

Reviewed PF firewall rules and verified the required SIP and RTP traffic settings. Conducted controlled call tests to investigate connectivity.

### Problem 4: Unavailable SIP Endpoints

SIP endpoints appeared unavailable during configuration.

**Solution:**

Reviewed the endpoint configuration, restarted the Asterisk service and checked endpoint status using the Asterisk CLI.

## Security Considerations

- TLS transport was configured to protect SIP signalling.
- PF firewall rules were configured for required network traffic.
- Strong authentication credentials were considered.
- TLS signalling protection does not automatically encrypt voice media.
- Passwords, private keys and sensitive network information must not be published.
- The system was developed within a controlled educational laboratory environment.

## Skills Developed

- Network configuration and troubleshooting
- FreeBSD system administration
- Asterisk PBX configuration
- SIP and RTP fundamentals
- Firewall management
- VoIP service testing
- Technical documentation

## Future Improvements

- Migration to a consistent PJSIP configuration
- SRTP for encrypted media
- Improved authentication and certificate management
- VoIP monitoring and performance analysis
- Network segmentation for voice traffic
- Additional PBX security controls

## Project Scope

This repository documents an academic networking project covering ten practical laboratory sessions and additional physical PBX activities.

The system was designed for educational purposes and is not intended as a production-ready deployment.

## Project Documentation

The complete project report includes practical implementations, network configurations, testing results, troubleshooting experiences and laboratory screenshots.

View Full Project Report (PDF):(VOIP(2).pdf)

## References

- FreeBSD Handbook:(https://docs.freebsd.org/en/books/handbook/)
- Asterisk Documentation:(https://docs.asterisk.org/)
