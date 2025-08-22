**Kali Linux Firewall Configuration Documentation(Section 1 and 2
Combined)**

**1. Objective**

The purpose of this documentation is to configure a firewall on Kali
Linux to:

- Reject unwanted traffic such as FTP, Telnet, and MySQL.

- Allow necessary traffic such as HTTP and outgoing Telnet.

- Block access to a specific virtual machine IP.

- Automate firewall rules using a Bash script.

**2. Prerequisites**

- Kali Linux installed and running.

- Administrative privileges (sudo).

- Internet connection to install required packages.

**3. Installing iptables**

1.  Update the system to ensure all packages are current.

2.  Install iptables, the Linux firewall utility.

3.  Verify installation by checking the version of iptables.

**Screenshot:**
![](./images/media/image1.png){width="6.268055555555556in"
height="3.917361111111111in"}

**Explanation:** This ensures that the firewall utility is installed and
ready to configure.

**4. Checking Existing Rules**

1.  Display the current firewall rules and counters to understand the
    starting point.

2.  Take note of any pre-existing rules.

**Explanation:** Helps ensure that the system starts with known settings
before adding new rules.

**5. Flushing Existing Rules**

1.  Remove all existing rules to create a clean configuration
    environment.

Screenshot:![](./images/media/image2.png){width="6.268055555555556in"
height="3.917361111111111in"}

**Explanation:** This prevents conflicts with previous configurations
and ensures that only intended rules are applied.

**6. Applying Firewall Rules Manually**

**Example:** Reject incoming FTP packets.

1.  A rule was added to reject all incoming connections on the FTP port.

2.  Verification confirmed that the FTP traffic was successfully
    blocked.

**Screenshot:**
![](./images/media/image3.png){width="6.268055555555556in"
height="3.917361111111111in"}

**Explanation:** Shows the manual application of a single rule before
automating multiple rules.

**7. Automating Firewall Rules Using a Bash Script**

1.  A Bash script was created to automate the application of multiple
    firewall rules at once.

2.  The script included rules to:

    - Reject incoming FTP, Telnet, and MySQL traffic.

    - Allow outgoing Telnet.

    - Block access to the specific VM IP.

    - Allow incoming HTTP traffic and block outgoing HTTP.

3.  The script was made executable and run with administrative
    privileges.

4.  Verification confirmed that all rules were applied successfully.

**Screenshot:**
![](./images/media/image4.png){width="6.268055555555556in"
height="3.917361111111111in"}\
**Screenshot:**
![](./images/media/image5.png){width="6.268055555555556in"
height="3.917361111111111in"}

**8. Best Practices for Firewall Use**

1.  **Default Deny Policy:** Block all traffic by default; allow only
    what is necessary.

2.  **Minimal Rules:** Only open ports required for services.

3.  **Regular Updates:** Keep firewall software up to date.

4.  **Logging and Monitoring:** Track rejected or suspicious traffic.

5.  **Backup Configuration:** Keep a copy of firewall rules for quick
    restoration.

6.  **Layered Security:** Combine firewall use with intrusion detection
    systems, antivirus, and network segmentation.

**9. Static vs Dynamic Packet Filtering**

- **Static Filtering:** Filters packets based on fixed rules such as IP
  address, port, and protocol. Requires manual updates and provides
  basic protection.

- **Dynamic Filtering:** Filters packets based on connection state and
  context, automatically tracking connections. Generally offers improved
  security due to state awareness.

**Conclusion:** Dynamic filtering is considered more secure than static
filtering.

**10. Factors to Consider When Selecting a Firewall for a Medium-Sized
Company**

1.  **Performance:** Can it handle the expected network throughput?

2.  **Scalability:** Can it grow with the company's network?

3.  **Security Features:** Support for NAT, VPN, IDS/IPS, and logging.

4.  **Ease of Management:** Availability of GUI, remote management, and
    automation support.

5.  **Cost:** Hardware, licensing, and maintenance expenses.

6.  **Reliability and Vendor Support:** Uptime guarantees and technical
    support.

7.  **Compatibility:** Works with existing network infrastructure.

**11. Summary**

- Installed iptables on Kali Linux.

- Applied a sample firewall rule manually for FTP.

- Automated multiple firewall rules using a Bash script.

- Verified that all rules were successfully applied.

- Covered best practices, static vs dynamic filtering, and firewall
  selection considerations.z
