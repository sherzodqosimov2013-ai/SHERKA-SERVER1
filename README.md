# SHERKA SERVER

A free-cloud Minecraft server project.

## Non-negotiable client target

The requested client version is **Minecraft Bedrock 1.21.133**. Do not deploy a Java server + Geyser as a substitute unless compatibility with that exact client version is independently verified.

## Compatibility gate (2026-12-12)

- The public Bedrock Dedicated Server version-history source lists retail Bedrock BDS releases through **1.21.132.3**.
- It separately lists **Minecraft Education Dedicated Server 1.21.133.2**, whose client version is **1.21.133**.
- These are different products. An Education server build must not be assumed compatible with the regular Minecraft Bedrock app.
- Official BDS requirements currently state Ubuntu 22.04 LTS or later, x86-64-class host requirements, and 4 GB RAM. The official server is not published for ARM devices.
- No server binary or hosting target will be selected until the exact client app/edition and server handshake compatibility are confirmed.

## Project constraints

- Prefer free hosting with no payment card.
- Prefer server hosted in the cloud, not on the user's phone.
- Phone may be offline; the server should remain available if the host supports it.
- Bedrock clients require reachable UDP networking (normally port 19132).
- Never commit account tokens, passwords, or private keys.

## Next checks

1. Confirm whether the player's app is regular Minecraft Bedrock or Minecraft Education.
2. Verify an exact matching server binary and test protocol compatibility.
3. Verify a host that permits persistent processes and inbound UDP.
4. Only then add deployment configuration and server files.
