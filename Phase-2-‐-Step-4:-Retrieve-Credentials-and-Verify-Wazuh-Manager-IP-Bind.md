### **Step 4: Retrieve Credentials and Verify Wazuh Manager IP Bind**

_Once the script finishes, it will display the credentials for the Wazuh Dashboard. Save these immediately._

### Retrieve Dashboard Credentials (from the script output):

`User: admin`
`Password: <GENERATED_PASSWORD>`

Verify Manager Binding: By default, the Manager often binds to 0.0.0.0, but you can verify it's listening correctly on the Agent port (1514/tcp):

`ss -tlpn | grep 1514`

### Access the Dashboard (in Windows Browser):

Use the IP address you found in Step 2.1 (e.g., https://172.20.10.5). 

Your browser will show a certificate warning; you can safely click through it for a local lab environment.
