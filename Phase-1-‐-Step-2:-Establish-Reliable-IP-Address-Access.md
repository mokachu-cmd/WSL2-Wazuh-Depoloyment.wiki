## **Step 2: Establish Reliable IP Address Access (Addressing Dynamic IP)**

Since the IP address of your WSL2 instance changes upon reboot, we will use a reliable hostname mapping on the Windows side.

# _Step 1:_
Get the WSL2 IP (in WSL2 terminal):
This is the address your Windows Agent will use to talk to the Manager.

`hostname -I | awk '{print }'`

Note this IP (e.g., 172.20.10.5).

# _Step 2:_
Edit the Windows Hosts File (in Windows as Administrator):
Open Notepad or VS Code as an administrator and edit the hosts file:

`C:\Windows\System32\drivers\etc\hosts`

# _Step 3:_
Map a Hostname: 
Add the IP you noted above and map it to a friendly name, which we will use for the Agent installation.

Replace <WSL2_IP> with the actual IP from Step 2.1

`<WSL2_IP>    wazuh-manager.local`

If the WSL2 IP changes, you will need to update this entry, but using a hostname makes the Agent configuration more consistent.
