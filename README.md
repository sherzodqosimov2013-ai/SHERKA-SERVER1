# SHERKA SERVER

A free-cloud Minecraft Bedrock server project.

## Confirmed client
- Edition: **regular Minecraft Bedrock** (not Minecraft Education).
- User-visible Android version: **1.21.132.1**.
- Release family: **1.21.132**.

## Candidate native server
- Bedrock Dedicated Server Linux **1.21.132.3**.
- Official Mojang package URL and SHA-256: [SERVER_VERSION.md](SERVER_VERSION.md).
- This is a version-family candidate only, not a confirmed successful connection.

## Hosting candidate
Severoo currently advertises free native Bedrock hosting, up to 6 GB RAM and 15 GB NVMe, with no payment card. It remains online only while renewed with free credits; renewal may be required every few hours. See [HOSTING_RESEARCH.md](HOSTING_RESEARCH.md).

## Important compatibility blocker
Microsoft's current guide describes a networking migration beginning October 29, 2026. Affected current servers should use BDS 26.60+ with TCP and UDP 19132 and `transport=nethernet`. The candidate BDS 1.21.132.3 is older, so its compatibility with the current networking environment and client 1.21.132.1 is **not yet proven**. Do not call this server ready until a real join test succeeds.

## Prepared files
- [server.properties.example](server.properties.example) — private survival settings with low view distance.
- [allowlist.example.json](allowlist.example.json) — empty allowlist template.
- [DEPLOYMENT_CHECKLIST.md](DEPLOYMENT_CHECKLIST.md) — host checks and deployment gates.

## Project constraints
- Prefer free hosting without a payment card.
- Host in the cloud, not on the user's phone.
- Keep the server private by default.
- Never commit account tokens, passwords, private keys, or personal data.
