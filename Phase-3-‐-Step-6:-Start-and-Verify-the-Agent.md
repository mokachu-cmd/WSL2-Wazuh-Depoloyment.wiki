# **Step 6: Start and Verify the Agent**

Start the Agent (in Windows Search/Service Manager):

Search for "Wazuh" and click "Wazuh Agent Manager." Click Start and ensure the status is "Running."

Verify Communication (in WSL2 terminal):

_A few moments after starting the agent, you should see the new agent register with the Manager._

`sudo /var/ossec/bin/agent_control -l`

_This command lists all connected agents. Your Windows host should appear in the list with a green 'Active' status._