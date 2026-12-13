# Hosting research — 2026-12-13

## Confirmed target
- Regular Minecraft Bedrock Android client: **1.21.132.1** (release family 1.21.132).
- Do not use Minecraft Education Dedicated Server.
- Do not substitute Java + Geyser for native Bedrock Dedicated Server.

## Candidate native BDS package
- Server build: **1.21.132.3** for the regular Bedrock 1.21.132 client family.
- Official Mojang Linux package: https://www.minecraft.net/bedrockdedicatedserver/bin-linux/bedrock-server-1.21.132.3.zip
- SHA-256 recorded by EndstoneMC metadata: `07ca4ccf404dfdda02870d47b4a60301a298298018a031989a8c7ef8482d958d`
- Details: [SERVER_VERSION.md](SERVER_VERSION.md).
- This is a version-family candidate, not a tested handshake.

## Hosting candidate: Severoo
Public page: https://severoo.com/free-minecraft-bedrock-server-hosting/

The current public page advertises:
- Native Bedrock Dedicated Server as a distinct option from Java + Geyser.
- Free plan with no payment card.
- Up to 6 GB RAM and 15 GB NVMe.
- No queue to start.
- Server remains online while renewed using free account credits; some plans require renewal every few hours.
- Missed renewals suspend the server; if not re-enabled within 7 days, it is removed permanently.

Not verified because no hosting account/panel has been accessed:
- Whether BDS **1.21.132.3** is available in the version picker.
- Whether custom server package upload is permitted.
- Whether the assigned network ports support the legacy 1.21.132 transport.
- Exact renewal interval and credit requirement for the plan offered to this account.
- Whether account eligibility/age and regional availability allow signup.

## Critical current networking issue
Microsoft's current setup guide:
https://help.minecraft.net/hc/en-us/articles/49914677714957

It says the networking migration from RakNet to NetherNet began on **October 29, 2026**. For affected online self-hosted servers, Microsoft recommends:
- BDS **26.60 or newer**;
- TCP and UDP port **19132** open;
- `transport=nethernet` in `server.properties`.

The target BDS 1.21.132.3 predates 26.60. Do not add the new transport setting to the old server unless that exact build supports it. The older client/server pair may fail with Unsupported Transport or an outdated-version error in the current environment. This is a hard deployment gate.

Microsoft also documents:
- `online-mode=true` should remain enabled for internet-accessible servers.
- `allow-list=true` restricts access to approved Xbox Gamertags in `allowlist.json`.
- Bedrock settings such as `view-distance` and `tick-distance` control server load.
See https://learn.microsoft.com/en-us/minecraft/creator/documents/bedrockserver/server-properties?view=minecraft-bedrock-stable

## Prepared configuration
- [server.properties.example](server.properties.example): private survival defaults, view distance 8, tick distance 4, allowlist on.
- [allowlist.example.json](allowlist.example.json): empty list. The owner's exact Gamertag must be added before joining.
- [DEPLOYMENT_CHECKLIST.md](DEPLOYMENT_CHECKLIST.md): panel and compatibility gates.

## Deployment decision
**Not deployed.** The candidate host looks promising, but exact old-version availability, transport compatibility, panel port support, renewal cadence, and account eligibility remain unverified. Do not claim 24/7 uptime without the renewal condition.

No account has been created, no credentials have been collected, and no server binary has been run. Never commit passwords, tokens, XUIDs, or private account data.
