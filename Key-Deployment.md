### **Key Deployment Focus: Reliable Networking**

The primary challenge in this setup—the dynamic IP address assigned to the WSL2 instance—is solved by:

* Mapping a Static Hostname: Using the Windows hosts file to assign a reliable, consistent hostname (e.g., wazuh-manager.local) to the WSL2 IP address.

* Agent Configuration: Configuring the Windows Agent to always report to this stable hostname, ensuring uninterrupted data flow and alert visualization in the Wazuh Dashboard.

This results in a fully functional, self-contained SIEM environment perfect for lab work, threat detection practice, and local security analysis.

Let's Get Started!