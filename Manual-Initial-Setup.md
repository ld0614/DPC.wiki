1. Install DPC on Test Computer
1. Use gpedit.msc from the Test Computer to develop the required profile
1. Export the registry settings from HKLM:\SOFTWARE\Policies\DPC\DPCClient
1. (Optional) Replace references of HKLM:\SOFTWARE\Policies\DPC\DPCClient with HKLM:\SOFTWARE\DPC\DPCClient
1. Deploy Registry settings via preferred Deployment Method (Script, .reg, PDQ etc)
1. Deploy DPC Application via preferred Deployment Method