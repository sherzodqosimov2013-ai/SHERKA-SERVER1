# Hosting research — 2026-12-13

## Current target

- Regular Minecraft Bedrock Android client: **1.21.132.1**.
- Do not use Minecraft Education Dedicated Server.
- Do not substitute Java + Geyser for native Bedrock Dedicated Server without a separate, successful compatibility test.

## Candidate: Severoo

Public listing: https://severoo.com/free-minecraft-bedrock-server-hosting/

The listing advertises:
- Native Bedrock Dedicated Server as an option (separate from Java + Geyser).
- Free plan with no payment card.
- Up to 6 GB RAM and 15 GB NVMe.
- No queue to start.
- Claimed 24/7 availability while renewed using free credits; renewal is needed every few hours depending on the plan.

Not yet verified:
- Whether the panel exposes the exact regular BDS 1.21.132.1 build.
- Whether the assigned port supports the current BDS TCP and UDP requirements.
- Whether this old client can connect successfully after Microsoft's 2026 networking migration.
- Whether free-credit renewal is practical and available to this account/region.

## Microsoft server requirements and networking

Official setup guide: https://help.minecraft.net/hc/en-us/articles/49914677714957

The guide says:
- Official BDS is for regular Bedrock clients, not Java.
- Current networking migration began October 29, 2026.
- Affected current BDS versions should be updated to 26.60 or newer.
- The guide specifies TCP and UDP port 19132 and `transport=nethernet` for the migrated transport.
- Client/server versions must be compatible.

Official download and system requirements: https://www.minecraft.net/en-us/download/server/bedrock

The official download page lists Ubuntu 22.04 LTS or later for Linux and a 4 GB RAM minimum. Official server builds are not provided for ARM phones.

## Version history reference

Public version history: https://minecraft.wiki/w/Bedrock_Dedicated_Server_version_history

It lists regular Bedrock BDS 1.21.132.1 and 1.21.132.3 in the 1.21.132 client family, while Education server 1.21.133.2 is listed separately. This is a community-maintained reference; use it to locate candidate builds, not as proof of successful handshake.

## Deployment decision

**Do not deploy yet.** First obtain a verifiable matching regular BDS package and perform a real join test with client 1.21.132.1, especially because of the 2026 transport migration. Then verify Severoo's actual software picker, port protocol support, renewal cadence, and account availability.

No credentials, account tokens, or private keys belong in this repository.
