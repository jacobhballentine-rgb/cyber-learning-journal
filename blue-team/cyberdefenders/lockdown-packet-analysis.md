# CyberDefenders Lockdown: Packet Capture Analysis

**Platform:** CyberDefenders\
**Category:** Blue Team / SOC / Threat Hunting\
**Difficulty:** Easy\
**Date completed:** 2026-10-13\
**Tool:** Wireshark

## 1. Objective

Analyze the packet-capture portion of the CyberDefenders Lockdown
scenario to identify network activity associated with a suspected
intrusion and practice packet-analysis techniques relevant to security
operations.

This write-up covers only the packet-capture portion of the lab.

## 2. Scenario

TechNova Systems' SOC detected suspicious outbound traffic from a
public-facing IIS server in its cloud platform. The activity suggested a
possible web-shell upload and covert communication with an unknown host.

The scenario provided a packet capture, a memory image of the server,
and a malware sample. This investigation focuses on the packet capture
and the network activity it records.

## 3. Investigation Methodology

### Identifying the attacker's IP address

I initially filtered for ICMP packets because I associated network
scanning with repeated ping requests. That approach did not reveal the
activity I expected. I learned that scanners can use techniques that do
not rely on ICMP.

I then used a Wireshark display filter to isolate TCP SYN packets
without the ACK flag set. This helped identify the source address
associated with the scan.

### Identifying the scanning tool

I examined the SYN-scan traffic identified during the previous step. The
observed traffic provided evidence that the scanning tool was Nmap.

### Examining SMB Tree Connect operations

I filtered the capture for SMB traffic and inspected the Tree Connect
operations. Two packets differed from the surrounding traffic. Examining
their details revealed the file paths requested by the lab.

### Identifying the uploaded file

I filtered for SMB2 packets and looked for a Create Request. Inspecting
the relevant packet revealed the filename associated with the uploaded
payload.

### Identifying the reverse-shell port

I filtered for traffic originating from the victim's IP address and
destined for the attacker's IP address. I then examined the resulting
connections for an unusual destination port associated with the
suspected reverse-shell activity.

## 4. Key Findings

-   **Reconnaissance:** TCP SYN packets provided evidence of network
    scanning activity and helped identify the attacker's IP address.
-   **Scanning tool:** The observed scan traffic was consistent with
    Nmap.
-   **SMB share activity:** SMB Tree Connect operations exposed file
    paths associated with the shares accessed during the activity.
-   **File upload:** An SMB2 Create Request showed the creation of
    `shell.aspx`. Its ASP.NET file extension is consistent with a
    possible web shell, although the filename alone does not prove that
    the file executed.
-   **Suspected reverse shell:** Traffic between the victim and attacker
    provided evidence of a connection on the port identified during the
    investigation.

## 5. Technical Explanation

The scan traffic indicated that SMB was exposed on the victim machine,
giving the attacker a service to investigate. The subsequent SMB
activity showed access to a share and the creation of an ASP.NET file
named `shell.aspx`.

If deployed in a compatible, web-accessible location and executed by the
server, a web shell could provide a way to execute commands remotely.
The packet capture also contained traffic consistent with a possible
reverse-shell connection.

These findings describe evidence in the lab capture. The presence of a
file creation event or unusual connection should be correlated with host
evidence before concluding exactly what executed or what access was
obtained.

## 6. Security Impact

A successfully deployed and accessible web shell could allow remote
command execution. Depending on the privileges of the web-server process
and the system configuration, an attacker might access sensitive files,
run commands, or attempt further compromise.

The affected lab host was identified as `10.0.2.15`. In a real incident,
the investigation would also need to establish what data and services
were accessible and whether other systems or credentials were affected.

## 7. Mitigation and Detection

### Preventive controls

-   Disable services that are not required.
-   Restrict SMB access to authorized systems.
-   Apply security updates.
-   Enforce least-privilege permissions on network shares.
-   Prevent unauthorized users from writing files to web-accessible
    directories.

### Detection opportunities

-   Monitor for unexpected SMB file creation and uploads.
-   Alert on unexpected ASP.NET files appearing in web-accessible
    directories.
-   Investigate unusual outbound connections that may indicate
    reverse-shell activity.
-   Correlate network alerts with web-server, endpoint, and
    authentication logs.

### Response considerations

If this activity were confirmed in a real environment, responders should
contain the affected host while preserving relevant evidence. They
should investigate the suspected web shell, identify possible
persistence, review related network activity, and assess whether
credentials or other systems were compromised. The system should be
restored to a trusted state before being returned to service.

## 8. Lessons Learned

I learned that network scanners such as Nmap can use multiple probing
techniques, including TCP SYN scans, rather than relying only on ICMP.
Filtering only for ICMP traffic can cause reconnaissance activity to be
missed.

I also became more comfortable using Wireshark display filters to narrow
down traffic and inspect packet details.

At first, I was confused when filtering for ICMP did not show the
activity I expected. Reviewing how scanners work helped me change my
approach and examine other packet types.

## 9. References

-   CyberDefenders: Lockdown lab
-   Wireshark documentation: https://www.wireshark.org/docs/
