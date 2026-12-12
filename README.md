# SHERKA SERVER

A free-cloud Minecraft server project.

## Confirmed client edition

The player uses the **regular Minecraft Bedrock app**, not Minecraft Education.

## Requested version and compatibility gate (2026-12-12)

- The requested version was **1.21.133**.
- The public Bedrock Dedicated Server version history lists retail Bedrock BDS releases through **1.21.132.3** and lists **1.21.133.2** separately as a Minecraft Education Dedicated Server build.
- Therefore, do not use the Education server build for the regular Bedrock app.
- The regular Bedrock release timeline has moved to the **26.x** version series; the latest release shown on the date above is **26.70**.
- Before selecting a server binary, confirm the exact version displayed by the user's regular Bedrock app. Do not promise that an older server will accept a newer client.
- Official BDS requirements state Ubuntu 22.04 LTS or later, x86-64-class host requirements, and 4 GB RAM. Official BDS builds are not published for ARM devices.

## Project constraints

- Prefer free hosting with no payment card.
- Host in the cloud, not on the user's phone.
- The server should remain online while the phone is offline, if the host supports persistent hosting.
- Bedrock networking requires reachable server ports; verify current transport and port requirements for the selected server version.
- Never commit account tokens, passwords, or private keys.

## Next checks

1. Read the exact version shown in the regular Bedrock app.
2. Verify a matching server binary and protocol compatibility.
3. Verify a host that permits persistent processes and required inbound networking.
4. Only then add deployment configuration and server files.
