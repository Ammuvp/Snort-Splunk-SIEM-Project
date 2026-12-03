# Snort-Splunk-SIEM-Project
Network Intrusion Detection and Security Monitoring using Snort IDS and Splunk SIEM with automated Discord alerts.
# Snort + Splunk SIEM – Network Intrusion Detection and Security Monitoring

## Project Overview
This project demonstrates a network intrusion detection and security monitoring system using Snort IDS and Splunk SIEM. Snort was configured to detect suspicious network activities using custom detection rules, while Splunk was used to collect, analyze, and visualize security alerts. Discord notifications were also integrated to provide real-time alert notifications.

## Objective
- Monitor network traffic for suspicious activities.
- Detect potential network attacks using custom Snort rules.
- Analyze security alerts through Splunk.
- Build dashboards for security monitoring.
- Send alert notifications through Discord.

## Tools and Technologies
- **Snort IDS:** Network intrusion detection.
- **Splunk Enterprise:** Security log analysis and visualization.
- **Linux / Ubuntu:** Environment for Snort configuration.
- **Custom Snort Rules:** Detection of suspicious network activities.
- **Discord Webhook:** Alert notifications.
- **Nmap:** Network scanning and testing.

## Methodology

1. Installed and configured Snort IDS.
2. Created custom detection rules for different network activities.
3. Generated test traffic to trigger the detection rules.
4. Forwarded Snort alerts to Splunk for analysis.
5. Created dashboards to visualize detected security events.
6. Integrated Discord notifications for selected alerts.
7. Tested and verified detection results.

## Detection Rules and Use Cases

The project included custom detection rules for:

- ICMP Echo Requests
- TCP SYN Activity
- SSH Brute-Force Attempts
- ICMP Flood Activity
- HTTP GET Requests to the Shopora application
- Cross-Site Scripting (XSS) URI Patterns
- SQL Injection URI Patterns


## Remediation and Security Recommendations

- Monitor unusual network traffic and repeated connection attempts.
- Implement account lockout and rate-limiting mechanisms.
- Validate and sanitize user inputs to prevent XSS and SQL injection.
- Regularly review IDS alerts and investigate suspicious events.
- Maintain updated security rules and monitoring configurations.

## Conclusion

This project provided practical experience in configuring a Network Intrusion Detection System, developing custom detection rules, analyzing security events using Splunk, and integrating automated alert notifications through Discord.

It demonstrates hands-on knowledge of network security monitoring, intrusion detection, SIEM log analysis, and basic incident detection workflows.

## Disclaimer

This project was conducted in a controlled lab environment for educational and cybersecurity learning purposes only.
