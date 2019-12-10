# Setup of Ravello Lab
* create new application
* select blueprint Windows Server 2012 - share
* add RDP service TCP/3389
* add WEB service TCP/80 and TCP/443
* publish and start application
* press console
* login as Appdynamics123
* connect with remote Desktop (user=Administrator, pwd=AppDynamics123)

# Download Files
* Login to https://download.appdynamics.com/
* Download .NET Agent - 64-bit windows (msi)
* Download Machine Agent Bundle - 64-bit windows (zip)
* New-Item -ItemType Directory -Path C:\appd\dotNet_agent -Force
* New-Item -ItemType Directory -Path C:\appd\machine_agent -Force

# Install .Net Agnet
* install agent to C:\appd\dotNet_agent
* install local data to C:\appd\dotNet_agent\data

# Extract Machine Agent
* extract zip to C:\appd\machine_agent
* cd C:\appd\machine_agent
* ./InstallService.vbs
