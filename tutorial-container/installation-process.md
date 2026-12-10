# Concerning the containers

This file will (in the future) outline how to set-up your environment so that the docker works.

For now it will be a note-taking environment for me (Yannis) to write when I have a hurdle during the initial setup of the Docker Compose. 

Initial choice when installing Docker Desktop :
 - WSL2, user (not global so no elevation of privilege required)

1. VM Platform is not installed (when trying to install Docker Desktop)
"Docker Desktop requires the "Virtual Machine Platform" Windows feature, which is not enabled on this machine.
A per-user installation cannot enable it, because that requires administrator privileges. To continue, either:
- run "wsl --install" in an administrative PowerShell, restart your computer, and re-run this installer; or
- re-run this installer and choose "All-users installation", which enables the feature for you."

Success : version 4.100 