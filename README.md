# SHERKA SERVER

A free-cloud Minecraft Bedrock server project.

## Confirmed client

- Edition: **regular Minecraft Bedrock** (not Minecraft Education).
- User-visible Android version: **1.21.132.1**.
- The Bedrock 1.21.132 release family uses protocol **898**.
- The Bedrock Dedicated Server version history lists server builds **1.21.132.1** and **1.21.132.3** for the regular Bedrock release family. Prefer verifying the exact build and handshake before deployment.

## Server compatibility

- Do not use the Education Dedicated Server build **1.21.133.2** for the regular Bedrock app.
- Microsoft documents that client/server protocol mismatches can cause "Outdated Client" or "Outdated Server" errors; patch numbers do not guarantee compatibility by themselves.
- Official BDS is available for 64-bit Windows and Ubuntu Linux. Linux requirements specify Ubuntu 22.04 LTS or later; the published server is intended for x86-64-class hardware, not ARM phones.

## Project constraints

- Prefer free hosting with no payment card.
- Host in the cloud, not on the user's phone.
- The server should remain online while the phone is offline, if the host supports persistent hosting.
- Verify that the host permits persistent processes and the required inbound Bedrock networking.
- Never commit account tokens, passwords, or private keys.

## Next checks

1. Verify the official/archive server package for the 1.21.132 release family.
2. Verify client/server handshake compatibility.
3. Verify a host that permits persistent processes and required inbound networking.
4. Only then add deployment configuration and server files.
