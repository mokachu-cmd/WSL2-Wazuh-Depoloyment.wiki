## **Step 1: Verify WSL2 Distribution and Install Prerequisites**

Ensure you are running a WSL2 instance (e.g., Ubuntu). 
WSL2 is required for full system call compatibility.

Check WSL Version (in PowerShell):

`wsl -l -v`

(The version column for your distribution should show '2'.)

Update Linux Packages (in WSL2 terminal):

`sudo apt update && sudo apt upgrade -y`

`sudo apt install curl vim wget gnupg apt-transport-https -y`

Install systemd: 
If your distribution doesn't support systemd natively in WSL2 (which is needed to easily manage Wazuh services), ensure you have a compatible setup. For recent Windows/WSL2 versions, native systemd should be available.
