# AYANSHMC PufferPanel

Personal Minecraft server control-panel project for AYANSHMC.

## Important

GitHub stores this project's documentation and configuration. It does **not** provide a Minecraft hosting machine, CPU, RAM, persistent storage, or a public game-server address. PufferPanel is a control panel; a separate supported Linux VPS or dedicated machine is required to run it and host Minecraft servers.

Do not run the installation steps inside Android Termux/proot Ubuntu. The official PufferPanel 3.x installation guide requires a VPS or dedicated server, SSH access, administrator privileges, and a supported 64-bit Linux distribution.

## Planned setup

- Panel: PufferPanel 3.x
- Game: Minecraft Java Edition
- Bedrock compatibility: Geyser + Floodgate (to be configured on the Minecraft server)
- Project owner: AYANSHMC

## When a Linux host is available

1. Provision a supported Ubuntu 22.04/24.04 or Debian host with SSH and sudo/root access.
2. Install PufferPanel by following the official guide: https://docs.pufferpanel.com/en/3.x/installing.html
3. Create the first administrator with `sudo pufferpanel user add` and answer yes when asked whether the account is an admin.
4. Enable the service with `sudo systemctl enable --now pufferpanel`.
5. Secure panel access with HTTPS before exposing it publicly; do not share administrator passwords or API tokens.
6. Add a node only after PufferPanel is installed on a separate supported host for that node. Follow: https://docs.pufferpanel.com/en/3.x/guides/create-node.html

## Network ports

The official guide lists TCP 8080 for web access and TCP 5657 for SFTP. Minecraft Java and Bedrock game ports must be configured separately on the actual game host.

## Status

[ ] GitHub project created
[ ] Linux panel host available
[ ] PufferPanel installed
[ ] Admin account created
[ ] Game node connected
[ ] Minecraft Java server configured
[ ] Geyser/Floodgate configured and tested

## Official resources

- PufferPanel installation: https://docs.pufferpanel.com/en/3.x/installing.html
- Creating a node: https://docs.pufferpanel.com/en/3.x/guides/create-node.html
- PufferPanel source: https://github.com/PufferPanel/PufferPanel
