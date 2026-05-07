The source "2. reconnaissance.pdf" from the University of Algiers 1 - Benyoucef Benkhedda outlines the initial phase of a computer attack. Below is a step-by-step analysis of the document's content and its visual aids.

### Step 1: Defining Reconnaissance

Reconnaissance is presented as the **preparatory first step** of a computer attack. It is defined as a methodological process of discovering the security plan of a victim's profile. Crucially, this stage consists of **passive collection of information**, meaning there is **no interaction with the victim**.

The primary goals at this stage include:

- Analyzing server positions.
- DNS detection.
- Searching for contact information.

### Step 2: Identifying Target Areas (Visual Diagram)

The source uses a color-coded diagram to categorize the types of reconnaissance based on the target:

- **General (Documents):** Focuses on internet searches and "dumpster diving" to find physical or digital documents.
- **People:** Targets individuals through social engineering and internet searches.
- **Website (Domain):** Involves WHOIS searches and DNS footprinting to understand the victim's web presence.
- **Network:** Uses web directories and network scanning to map out the infrastructure.

A key challenge noted here is that the **volume of information** can become so large that it becomes difficult to manage.

### Step 3: The Two-Stage Methodology

The document breaks down the reconnaissance process into two distinct stages:

1. **Initial Information Gathering:** Utilizing tools like WHOIS lookups, DNS enumeration, social media mining, search engines, and public databases to collect raw data.
2. **Analysis and Interpretation:** This involves organizing the collected data to identify patterns, detect vulnerabilities, profile the target, and ultimately develop an attack strategy.

### Step 4: Reconnaissance in Practice & Google Dorking

The source emphasizes that **Google remains the best tool** for reconnaissance, provided the attacker masters specific search queries, a technique known as **Google Dorking**.

The images illustrate this practice with:

- **Google Hacking Database (Exploit Database):** A screenshot showing "dorks" (specialized search strings) used to find sensitive information such as files containing passwords, private keys, and vulnerable servers.
- **Tool Logos:** The document displays logos for various specialized tools used for information gathering:
    - **Whois:** For domain registration details.
    - **NsLookup.io:** For DNS record queries.
    - **Netcraft:** Often used to identify web server types and hosting history.
    - **Internet Archive:** For viewing historical versions of a victim's website.
    - **Maltego:** A tool for mapping out relationships between people, companies, and digital footprints.
    - **ReadNotify:** Typically used for tracking when emails are opened.

### Step 5: Flexibility of the Process

The document concludes by stating that in practice, **any tool** that allows for information collection can be utilized. It also notes that there is **no specific checklist** for what information is sought, as the requirements change based on the specific target and objectives.