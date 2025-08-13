# ICMP Reachability Reporter Wiki

## Overview

The ICMP Reachability Reporter is a Python script designed to perform ICMP (ping) reachability tests on multiple network devices concurrently. It leverages multi-threading for efficiency, collects detailed ping statistics, generates a styled HTML report, and sends the report via email. The script uses the scapy library for packet manipulation, making it a powerful tool for network administrators to monitor device reachability.

### Key Features

* Concurrent Pinging: Tests multiple IP addresses simultaneously using Python's concurrent.futures module.
* YAML Configuration: Configures IP addresses, descriptions, and ICMP parameters via an ip_address.yaml file.
* Detailed Statistics: Reports Round Trip Time (RTT) statistics (minimum, maximum, average) and packet loss.
* Styled HTML Report: Generates a visually appealing HTML report with status indicators (Reachable, Partial Loss, Unreachable).
* Email Notifications: Sends the HTML report to a specified email address using an SMTP server.

## Prerequisites

To use this script, ensure you have the following installed:

* Python 3.x
* Required Python libraries:
* Scapy: For sending and receiving ICMP packets.
* PyYAML: For parsing the YAML configuration file.

Install the required libraries using pip:
```python
pip install scapy pyyaml
```
## Installation

* Clone the Repository:

```bash
   git clone https://github.com/NetFreak85/icmp-reachability-reporter.git
   cd icmp-reachability-reporter
```

## Configure the Script:

* Edit the ip_reachability.py script to set up email settings. Update the following variables in the script:

```python
   #Sender Email Address
   sender_email = ""

   #Receiver Email Address
   receiver_email = ""

   #SMTP Server Address
   smtp_server = ""

   #SMTP Port
   smtp_port = 25
```
`Note: The script is configured for an unauthenticated SMTP server. If your SMTP server requires authentication, modify the smtplib.SMTP() call and add server.login(username, password) with your credentials.`

Configure IP Addresses:Create or edit the ip_address.yaml file to list the IP addresses, their descriptions, and ICMP parameters (e.g., packet count, timeout). Example format:

```python
   icmp:
       count: 5
       timeout: 2
       ttl: 100
       delay_inter_packages: 1
       verbose: False

   ip_address:
       - ip: "8.8.8.8"
         description: "Google DNS Public Service"
       - ip: "151.101.0.81" 
         description: "UK BBC News"
       - ip: "34.147.120.111"
         desription: "Spanish Sport News"
```
## Usage

Execute the script with python from your terminal:
```bash
   python ip_reachability.py
```

## What the Script Does

1. Reads the IP addresses and parameters from ip_address.yaml.
2. Pings each IP address concurrently using a thread pool.
3. Collects ping results, including RTT statistics and packet loss.
4. Generates a styled HTML report summarizing the results.
5. Sends the HTML report to the configured email address.
6. Exits.

# Code Structure

The script is organized into several key functions:

* ping_ip(ip_info, icmp_params):

> Handles ICMP pinging for a single IP address.
> Sends the specified number of packets and measures RTT for successful replies.
> Returns a dictionary with statistics (min RTT, max RTT, avg RTT, packet loss).

* ICMP_reachability():

> Orchestrates concurrent pinging using ThreadPoolExecutor.
> Reads the YAML configuration and submits ping_ip tasks for each IP.
>Collects and returns a list of result dictionaries.

* generate_network_report_html(data):

> Generates a styled HTML report from the ping results.
> Includes status badges (Reachable, Partial Loss, Unreachable) based on packet loss.

* Main Program:

> Calls ICMP_reachability() to gather results.
> Passes results to generate_network_report_html() to create the report.
> Sends the report via email using smtplib.

## Configuration Details

In the ip_address.yaml file are defines all the devices (in the ip_address list) with its IPs and a description field, at the same time you can tune some ICMP options in the icmp field, for example count (number of ICMP Echo Request to be sent), timeout, ttl, etc.

```python
   icmp:
       count: 5
       timeout: 2
       ttl: 100
       delay_inter_packages: 1
       verbose: False

   ip_address:
       - ip: "8.8.8.8"
         description: "Google DNS Public Service"
       - ip: "151.101.0.81" 
         description: "UK BBC News"
       - ip: "34.147.120.111"
         desription: "Spanish Sport News"
```


# Email Configuration

Ensure the SMTP server settings in the script ip_reachability.py match to your environment. For authenticated SMTP servers, complete the main program with the steps described in the [README.md](https://github.com/NetFreak85/icmp-reachability-reporter/blob/main/README.md) file

# Troubleshooting

1. SMTP Issues: Verify the SMTP server address, port, and authentication requirements. 
2. Check firewall settings if the email fails to send.
3. Ping Failures: Ensure the target IPs are reachable and that ICMP is not blocked by firewalls.
4. Library Errors: Confirm that scapy and PyYAML are installed correctly.
5. YAML Errors: Validate the ip_address.yaml file for correct syntax.

# Contributing

All Contributions are welcome! To help me adding new features or improving my code:

1. Fork the repository.
2. Create a new branch (git checkout -b feature/your-feature).
3. Make your changes and commit (git commit -m "Add your feature").
4. Push to the branch (git push origin feature/your-feature).
5. Open a pull request.

# License
This project is licensed under the MIT License. See the [LICENSE](https://github.com/NetFreak85/icmp-reachability-reporter/blob/main/LICENSE) file for details.

# Contact
For questions or support, open an issue on the [GitHub repository](https://github.com/NetFreak85/icmp-reachability-reporter) or contact the maintainer via email.