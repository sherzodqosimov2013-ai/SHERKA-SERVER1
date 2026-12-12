# Hosting research — 2026-12-13

## Current target

- Regular Minecraft Bedrock Android client: **1.21.132.1** (release family 1.21.132).
- Do not use Minecraft Education Dedicated Server.
- Do not substitute Java + Geyser for native Bedrock Dedicated Server without a separate, successful compatibility test.

## Candidate native BDS package

- Server build: **1.21.132.3** for the regular Bedrock 1.21.132 client family.
- Official Mojang Linux package: https://www.minecraft.net/bedrockdedicatedserver/bin-linux/bedrock-server-1.21.132.3.zip
- SHA-256 recorded by EndstoneMC metadata: `07ca4ccf404dfdda02870d47b4a60301a298298018a031989a8c7ef8482d958d`
- See [SERVER_VERSION.md](SERVER_VERSION.md) for provenance and the required compatibility test.

## Candidate host: Severoo

Public listing: https://severoo.com/free-minecraft-bedrock-server-hosting/

The listing advertises:
- Native Bedrock Dedicated Server as an option (separate from Java + Geyser).
- Free plan with no payment card.
- Up to 6 GB RAM and 15 GB NVMe.
- No queue to start.
- Claimed 24/7 availability while renewed using free credits; renewal is needed every few hours depending on the plan.

Not yet verified:
- Whether the panel permits the exact regular BDS 1.21.132.3 package or custom server files.
- Whether the assigned port supports the required TCP and UDP networking.
- Whether the old 1.21.132.1 client can connect successfully after Microsoft's 2026 networking migration.
- Whether free-credit renewal is practical and available to this account/region.

## Microsoft server requirements and networking

Official setup guide: https://help.minecraft.net/hc/en-us/articles/49914677714957

The guide says:
- Official BDS is for regular Bedrock clients, not Java.
- Current networking migration began October 29, 2026.
- Affected current BDS versions should be updated to 26.60 or newer.
- The guide specifies TCP and UDP port 19132 and `transport=nethernet` for the migrated transport.
- Client/server versions must be compatible.

This creates an unresolved compatibility question for the older 1.21.132 family. Do not claim the target works until a real connection test succeeds.

Official download and system requirements: https://www.minecraft.net/en-us/download/server/bedrock

The official download page lists Ubuntu 22.04 LTS or later for Linux and a 4 GB RAM minimum. Official server builds are not provided for ARM phones.

## Deployment decision

**Do not deploy yet.** First verify Severoo's software picker/custom-file support, port protocol support, renewal cadence, and account availability. Then test a real join from Bedrock 1.21.132.1 to BDS 1.21.132.3, especially because of the 2026 transport migration.

No credentials, account tokens, or private keys belong in this repository.
