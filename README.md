# Burp-Suite-Community-Edition-Setup-and-Proxy-Configuration

## Overview
The objective of this project is to install and configure Burp Suite Community Edition as an intercepting proxy between a web browser and the internet. The project aimed to enable the capture, inspection, and manual modification of HTTP and HTTPS traffic for web application security testing purposes.
## Burp Suite Configuration
**Objective:** Install and configure Burp Suite Community Edition as an intercepting proxy.

### Environment
- **OS:** Kali Linux
- **Tool:** Burp Suite Community Edition
- **Browser:** Mozilla Firefox
- **Proxy Settings:** 127.0.0.1:8080

### Download and Install Burp Suite
1. Navigate to the official Burp Suite Community Edition download page.
2. Download the appropriate installer for the operating system.
3. Execute the installer using the default settings.
4. Launch Burp Suite and select:
- Temporary Project
- Use Burp Defaults
### Verify Proxy Listener Configuration
1. Open Proxy > Options in Burp Suite.
2. Confirm that the default proxy listener is configured as follows:
	
	
| Settings       | Value        |
|----------------|----------------|
|  Binding Address     | 127.0.0.1       |
| Port          |  8080       |

### Configure Firefox Proxy Settings
1. Open Firefox and navigate to:
*Settings > Network Settings > Manual Proxy Configuration*
2. Configure the following values:

| Settings       | Value        |
|----------------|----------------|
|  Binding Address     | 127.0.0.1       |
| Port          |  8080       |
| Also Use This Proxy for HTTPS	Enabled |

### Install the Burp Suite CA Certificate
1. Access http://burpsuite/ in Firefox while Burp Suite is running.
2. Download the Burp Suite CA certificate.
Navigate to:
*Settings > Privacy & Security > Certificates > View Certificates > Import*
3. Import the downloaded certificate.
**Enable the option:** Trust this CA to identify websites.
This configuration enabled Firefox to trust Burp Suite for HTTPS traffic interception.
### Intercept and Inspect Web Traffic
Enable interception by selecting: Proxy > Intercept > Intercept is On
Open a web browser tab and navigate to: https://google.com/
1. Observe the intercepted request within the *Proxy > Intercept tab.*
2. Inspect the following request components:
- Request method
- Request path
- HTTP version
- Host header
- User-Agent header
- Cookie header
3. Request body parameters (where applicable)
4. Select *Forward* to allow the request to continue to the destination server.
5. Review the complete transaction in *Proxy > HTTP History.*
