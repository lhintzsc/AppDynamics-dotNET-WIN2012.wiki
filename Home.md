# Setup of Ravello Lab
* create new application
* select blueprint Windows Server 2012 - share
* add RDP service TCP/3389
* add WEB service TCP/80 and TCP/443
* publish and start application
* press console
* login as Appdynamics123
* connect with remote Desktop (user=Administrator, pwd=AppDynamics123)

# Prepare VM
* install https://notepad-plus-plus.org
* install https://docs.microsoft.com/en-us/sysinternals/downloads/process-explorer in C:\appd\tools
* install https://docs.microsoft.com/en-us/sysinternals/downloads/procmon in C:\appd\tools


# Download Files
* Login to https://download.appdynamics.com/
* Download .NET Agent - 64-bit windows (msi)
* Download Machine Agent Bundle - 64-bit windows (zip)
* New-Item -ItemType Directory -Path C:\appd\dotNet_agent -Force
* New-Item -ItemType Directory -Path C:\appd\machine_agent -Force
* New-Item -ItemType Directory -Path C:\appd\tools -Force

# Install .Net Agnet
* install agent to C:\appd\dotNet_agent
* install local data to C:\appd\dotNet_agent\data

# Extract Machine Agent
* extract zip to C:\appd\machine_agent
* cd C:\appd\machine_agent
* ./InstallService.vbs
* edit C:\appd\machine_agent\conf\controller-info.xml
* edit C:\appd\machine_agent\monitors\analytics-agent\monitor.xml (set <enabled>true</enabled>)


# Register Exe as service
sc.exe create name binPath= "exe"
