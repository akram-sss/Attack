### 1. Introduction and Core Security Principles

The document begins by defining **Information Security** as the set of actions and decisions used to design and develop techniques that protect assets within an information system.

- **The CIA Triad Image:** The source includes a triangular diagram representing the three pillars of data security: **Confidentiality**, **Integrity**, and **Availability**.
- **Objectives:** The primary goals are to understand attack methodologies and the concepts of **offensive security**, which involves testing a system's exposure to find flaws before they can be exploited by malicious actors.

### 2. Offensive Security and Penetration Testing

Offensive security uses penetration testing methods to identify network vulnerabilities.

- **The 5 Phases of Penetration Testing Image:** This image outlines a linear process: **Plan & do recon** $\rightarrow$ **Scan** $\rightarrow$ **Gain access** $\rightarrow$ **Maintain access** $\rightarrow$ **Analyze & report**.
- **Challenges and Constraints:** Implementing offensive security is difficult due to high costs, the risk of legal action, potential disruption of business activities, and the presence of false positives. Additionally, it cannot instantly predict "unknown" or zero-day attacks, as full implementation can take days.

### 3. Key Definitions: Intrusions, Threats, and Vulnerabilities

- **Intrusion:** Any set of actions attempting to exploit system flaws to compromise confidentiality, integrity, availability, or authenticity.
- **Threat:** A danger existing independently of the system, such as human error, negligence, or accidents.
- **Vulnerability (Flaw):** A defect in the system's construction, configuration, or design, such as software bugs, misconfigurations, or unused services.
- **Zero-Day Concepts Image:** A three-panel image explains:
    - **Zero-Day Vulnerability:** A software bug unknown to the vendor.
    - **Zero-Day Exploit:** A technique used by hackers to escalate privileges using that vulnerability.
    - **Zero-Day Attack:** A successful exploit that damages the system before a patch is available.

### 4. Motivations and Attack Surfaces

The source explains that attacks occur to steal information (intellectual property, banking data), disrupt services, or use a victim's system as a "bounce" point for further attacks.

- **Attack Surface Image:** A cartoon illustration shows that attacks can target any part of the system chain, including the **environment** (external factors), **hardware**, the **operating system**, **applications**, **data**, the **user**, the **network**, and even the **power supply**.

### 5. The Attack Lifecycle

The document details an eight-stage lifecycle of a cyberattack, supported by a circular flowchart image:

1. **Initial Reconnaissance:** Superficial analysis to gather general information on the victim.
2. **Initial Compromise:** Executing malicious code or using social engineering.
3. **Establish Foothold:** Ensuring continuous control by installing backdoors or malware.
4. **Privilege Escalation:** Gaining higher-level control (e.g., harvesting passwords).
5. **Internal Reconnaissance:** Analyzing the internal environment to guide the next steps.
6. **Lateral Movement:** Moving through the system to discover and propagate the attack.
7. **Maintain Presence:** Installing multiple hidden channels for permanent access.
8. **Complete Mission:** Deleting execution traces while retaining access for the future.

### 6. Classification of Attacks

Attacks are classified into four categories:

- **By Origin:** Internal (e.g., an employee copying files) vs. External (e.g., a hacker stealing passwords).
- **By Objective:** Targeting Confidentiality, Integrity, Availability, or Authenticity.
- **By Impact:** **Passive** (no system change, like reading data) vs. **Active** (causing changes, like stopping a service).
- **By Target/Location:** **Network** (broad effect), **System** (targeting the OS), or **Physical** (e.g., breaking into a building).

An exercise in the source confirms these classifications; for example, flooding a network with empty packets is categorized as an **External, Availability-focused, Active, Network** attack.

### 7. Types of Attackers

The final section categorizes different types of threat actors:

- **Organizations:** Competitors engaging in industrial espionage.
- **Script-Kiddies:** Non-experts who use pre-written scripts (like those in Kali Linux) to launch attacks.
- **The 4 Types of Insiders Image:** This infographic identifies:
    - **Oblivious Insider:** Compromised from the outside without knowing it.
    - **Negligent Insider:** Uneducated on threats or bypasses protocol for efficiency.
    - **Malicious Insider:** Intentionally steals or destroys data.
    - **Professional Insider:** Makes a career of selling company network vulnerabilities on the dark web.
- **Crackers:** Specialists in password cracking and session hijacking.
- **Hackers:** Professional developers who discover new flaws; they are categorized as **Black Hat** (malicious) or **White Hat** (ethical).