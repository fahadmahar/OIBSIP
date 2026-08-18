# Task 1 — Basic Network Scanning with Nmap

## Objective

The objective of this task is to perform a basic network scan using
Nmap to identify open ports, running services, service versions,
and operating-system information on a locally controlled test machine.

## Target Information

- Target IP: 10.0.2.15
- Environment: Kali Linux Virtual Machine
- Target Type: Local test machine
- Authorization: Personal/controlled lab environment

## Tools Used

- Kali Linux
- Nmap
- Python HTTP Server

## Methodology

The following Nmap scans were performed:

1. Basic port scan
2. Service and version detection
3. Operating system detection
4. Combined service/version and OS detection
5. Specific analysis of TCP port 8000

## Scan Results

### Basic Scan

The basic Nmap scan identified the target as active and found
TCP port 8000 open.

### Service and Version Detection

The service detection scan identified the service running on
TCP port 8000 as an HTTP service associated with Python's
SimpleHTTPServer.

Detected service:

- Port: 8000/tcp
- State: Open
- Service: HTTP / http-alt
- Software: SimpleHTTPServer
- Version: 0.6
- Python: 3.13.7

### Operating System Detection

Nmap identified the target as a general-purpose Linux system.

The detected operating-system range was:

- Linux 2.6.32
- Linux 5.0–6.2

Nmap could not determine one exact Linux version, so the reported
range is retained rather than assuming an exact operating system.

## Open Port Analysis

| Port | State | Service | Software | Security Observation |
|------|-------|---------|----------|----------------------|
| 8000/tcp | Open | HTTP | Python SimpleHTTPServer 0.6 | Development HTTP servers should not be unnecessarily exposed to untrusted networks. |

## Security Analysis

The open TCP port 8000 was created intentionally in this controlled
lab environment by running a Python HTTP server.

The service is useful for testing and demonstrating network scanning.
However, development-oriented HTTP servers should not be treated as
production web servers or unnecessarily exposed to untrusted networks.

The scan demonstrates how Nmap can identify an exposed service and
provide information about the software associated with that service.

## Screenshots

The following screenshots provide evidence of the scans performed:

- `screenshots/basic-scan.png`
- `screenshots/service-detection.png`
- `screenshots/os-detection.png`
- `screenshots/port-8000-analysis.png`
- `screenshots/service-and-os-scan.png`

## Scan Results File

The detailed service scan output is stored in:

`nmap_scan_results.txt`

Additional scan outputs are also stored in the project directory.

## What is Nmap?

Nmap (Network Mapper) is a network scanning and security auditing
tool. It can be used to discover hosts, identify open ports,
detect services and versions, and perform operating-system detection.

## Why Network Scanning Matters

Network scanning helps security professionals understand what
services are exposed on a system. This information can be used
during authorized security assessments to identify unnecessary
exposure and potential areas that require hardening.

## Ethical Considerations

Nmap scans must only be performed against systems that are owned
by the tester or for which explicit authorization has been provided.

This task was performed against a locally controlled Kali Linux
virtual machine. No external or production systems were targeted.

## Conclusion

The Nmap assessment successfully identified an active local host,
an open TCP port on 8000, the HTTP service running on that port,
and general Linux operating-system information.

This task demonstrated the basic process of network reconnaissance
and service identification in a controlled cybersecurity laboratory.
