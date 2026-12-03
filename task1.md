Task 1: Cybersecurity Fundamentals & Ethical Hacking

1. Core Principles of Cybersecurity and Ethical Hacking

Cybersecurity is the practice of protecting computer systems, networks, programs, and sensitive digital data—such as banking credentials and personal records—from unauthorized digital attacks, theft, or damage.

Ethical hacking is the authorized, legal process of simulating cyberattacks on an organization's infrastructure to identify security flaws and vulnerabilities before malicious attackers can exploit them. While hackers and ethical hackers often use the exact same tools and techniques, ethical hackers operate under formal legal contracts and defined scopes with the goal of strengthening security, enhancing security policies, and helping organizations remediate weaknesses.

The Six Phases of Ethical Hacking:

Reconnaissance: Gathering preliminary information about the target system, including IP addresses, MAC addresses, operating system builds, and running applications.

Scanning: Probing the target network for open ports, active services, protocols, and system vulnerabilities using tools like Nmap and Nessus.

Gaining Access: Exploiting identified vulnerabilities or misconfigurations to enter the target system (e.g., using penetration testing frameworks like Metasploit).

Maintaining Access: Installing covert backdoors or Trojans to retain persistent access for ongoing security testing.

Clearing Tracks: Removing logs, traces, and evidence of the simulated attack to evaluate whether the organization's detection mechanisms identify the intrusion.

Reporting: Compiling a comprehensive assessment report detailing discovered vulnerabilities, exploited flaws, screenshots, and actionable remediation steps for management.

2. Types of Hackers

Hackers are categorized based on their authorization, intent, and technical methodology:

White Hat Hackers: Certified ethical hackers and security analysts hired with explicit permission to assess security controls, discover vulnerabilities, and patch flaws to defend organizations.

Black Hat Hackers: Malicious cybercriminals (also called crackers) who break into systems without authorization for personal or financial gain, frequently masking their IP and MAC addresses to remain anonymous.

Grey Hat Hackers: Individuals operating between legal and illegal boundaries who may work defensively under contracts or probe systems without permission to uncover flaws and report them—sometimes demanding payment in return.

Script Kiddies: Inexperienced individuals lacking deep technical expertise who rely on pre-written scripts and automated tools created by others to launch hit-or-miss attacks.

Hacktivists: Attackers driven by political or social agendas who deface websites or leak data to promote a cause and publicly claim responsibility for their actions.

State-Sponsored Hackers: Cyber operatives funded by national governments to conduct espionage, gather intelligence on foreign nations, and target critical infrastructure.

3. The CIA Triad

The CIA Triad forms the core foundation of information security policies and risk management:

Confidentiality: Ensuring sensitive data is accessible only to authorized users. This is enforced through strong password policies, access permissions, firewalls, Virtual Private Networks (VPNs), Tor onion routing, and cryptography (scrambling readable plaintext into unreadable ciphertext using algorithms like AES).

Integrity: Guaranteeing that information remains accurate, trustworthy, and unaltered by unauthorized parties during storage or network transmission, preventing data tampering or corruption.

Availability: Ensuring that systems, networks, and data remain reliable and accessible to legitimate users whenever needed, supported by regular backups, properly configured firewalls, and network monitoring.

4. Common Cyber Threats and System Impact

Malware (Malicious Software): Intrusive software—including viruses, worms, Trojans, keyloggers, and rootkits—crafted to infiltrate, spy on, or damage systems.

System Impact: Keyloggers run silently in the background disguised as legitimate services to record keystrokes and steal login credentials; rootkits conceal unauthorized access and disable antivirus tools; Trojans create hidden backdoors for remote control.

Phishing & Social Engineering: Psychological manipulation tactics that exploit human emotion, curiosity, or greed (such as fraudulent lottery emails, spoofed login portals cloned via the Social Engineering Toolkit, or infected USB drives left in public areas) to trick users into divulging confidential information.

System Impact: Results in harvested usernames and passwords, compromised user accounts, identity theft, and unauthorized entry into internal corporate networks.

Ransomware: A destructive category of malware (exemplified by the 2017 WannaCry cryptoworm) that encrypts critical files and locks users out of their systems until a ransom—typically demanded in cryptocurrency—is paid.

System Impact: Halts business operations completely, compromises data availability, inflicts severe financial and reputational damage, and leads to permanent data loss if secure backups do not exist.

SQL Injection (SQLi): An application-layer attack in which malicious SQL statements (crafted manually or automated via tools like SQLmap) are injected into vulnerable input fields.

System Impact: Allows attackers to bypass login authentication, gain administrative privileges, and extract or alter sensitive records directly from backend databases.

5. Essential Ethical Hacking Tools & Defense Mechanisms

Operating Environment & Network Analysis: Kali Linux (pre-bundled with penetration testing utilities), Nmap (port and service scanning), Nessus (vulnerability scanning), Wireshark (packet capturing and traffic analysis), and GlassWire (network monitoring and firewall management).

Exploitation & Auditing: Metasploit (penetration testing and exploit validation), SQLmap (automated SQL injection testing), John the Ripper (password cracking), and the Social Engineering Toolkit (SET).

Security Audits & Controls: Organizations validate their defenses using Black Box audits (zero prior system knowledge, simulating an external attacker), White Box audits (full infrastructure knowledge, simulating an insider threat), and Gray Box audits (partial knowledge), alongside Intrusion Detection/Prevention Systems (IDS/IPS), encryption, and multi-layered firewalls.
