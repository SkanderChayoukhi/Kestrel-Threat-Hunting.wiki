# I. Introduction to STIX

The STIX (Structured Threat Information Expression) format is a structured standard designed to represent, share, and analyze cyber threat information based on JSON.

The STIX data model is organized around 16 main object types, such as:

* Indicator: Specific threat descriptors like malicious IP addresses or domain names.
* Threat Actor: Identity and characteristics of malicious actors.
* Malware: Information about malicious software.
* Vulnerability: Details on exploitable vulnerabilities.
* Attack Pattern: Specific methods or patterns of attacks.
* Observed Data: Raw data observed in a threat context (e.g., suspicious network traffic).

In our case, we primarily use the Observed Data type since our data comes from logs of various network functions implemented in the 5G network and not from third-party collected and shared data for attack definitions.

# II. Connecting from a Local File
## II.1. Creating the STIX Object
To test our scripts locally (and their capabilities), we need training data. Therefore, we create a STIX bundle, a collection of multiple STIX objects of possibly different types.

The following STIX bundles were used for testing the functionality of Kestrel and simulating probable attack logs on a 5G network:

* **dataMessage.json:** A bundle with a single STIX object of the network-traffic type, representing an SMS log (assuming the network can access the IP addresses of connected individuals since Kestrel currently does not support SUPI fields).
* **dataMessages.json:** A bundle with multiple SMS (with the same specifications as in dataMessage) coming from the same source to test phishing detection based on the number of messages sent by the same user.
* **logs_splunk.json:** A bundle of real STIX logs from the Splunk SIEM.
* **labs101.json:** A bundle retrieved from Kestrel’s GitHub, containing many different STIX object types for testing.
* **logs_sms_999.json:** A bundle with a STIX object of an SMS, more plausible without an IP address but with a URL and a clear, unsubtle domain name.

**Validation: To check if a STIX bundle complies with STIX specifications, you can use a tool from the [stix-shifter GitHub repository](https://github.com/opencybersecurityalliance/stix-shifter):**

1. Clone the stix-shifter repository.
2. Place the STIX bundle in the bundle_validator folder.
3. Run the following command in your virtual environment:  **./validate.sh [nom_du_bundle] [Version Stix]**
> **The console will display all errors and warnings.**

## II.2. Connecting the STIX Bundle to Kestrel
STIX bundle data input in Kestrel is similar to SQL queries. Use the GET command with the STIX data type, the FROM command specifying the path to the JSON file (using file:/// for local files), and the WHERE command for any filters.

Kestrel supports file:///, http://, and https:// for STIX bundle connections. The full list of commands is available in the [official Kestrel documentation](https://kestrel.readthedocs.io/en/latest/language/commands.html)


# III. Connecting from an External Database
Stix-shifter supports many databases and can automatically convert logs into STIX objects. Supported databases include:

Alertflex, ArcSight, AWS Athena, AWS Cloud Watch Logs, AWS GuardDuty
Azure Log Analytics, Azure Sentinels, BigFix, CarbonBlack
Cisco Secure Email, Crowdstrike, CyberReason, QRadar, Elastic ECS ...

A complete list is available in the [stix-shifter GitHub repository](https://github.com/opencybersecurityalliance/stix-shifter/tree/develop/stix_shifter_modules).


For a database, a configuration file in YAML format needs to be created at the path specified by the **KESTREL_STIXSHIFTER_CONFIG** environment variable. In this file, we create profiles and link them with the API keys of our different databases. Currently, it seems that Kestrel only supports Elasticsearch, CarbonBlack, and QRadar databases. However, we tried to connect to our bundle locally, and it didn't work. We received an error saying that no configuration was found. 
We concluded that either the stix-bundle was not available and, therefore, Kestrel was unable to read the configuration and reported that it did not exist, or the environment variable was not functioning.

![Picture](https://github.com/user-attachments/assets/fadd4a93-2d2e-42bb-a027-dd9cd83d965f)

