# SHERKA SERVER deployment checklist

## Target
- Client: regular Minecraft Bedrock for Android, version 1.21.132.1.
- Candidate native server: Bedrock Dedicated Server Linux 1.21.132.3.
- This is a candidate version-family match only. A real connection test is required.

## Hosting candidate: Severoo
Public Bedrock hosting page: https://severoo.com/free-minecraft-bedrock-server-hosting/

The public page currently advertises:
- Free Bedrock server hosting with no credit card.
- Up to 6 GB RAM and 15 GB NVMe.
- Server remains online while renewed; renewal uses free credits and may be due every few hours.
- No queue to start.

Before creating/deploying, check these exact points in the panel:
1. The software is **native Bedrock Dedicated Server**, not Java + Geyser.
2. It offers BDS **1.21.132.3**, or explicitly allows uploading the official package.
3. It exposes the correct network transport and ports for the old 1.21.132 client/server family.
4. It shows the free-plan renewal interval and available free credits.
5. Its terms allow the account holder's age and region. If the service requires an adult account, ask a parent/guardian to handle that part.

Do not pay, enter payment details, or share passwords/tokens in this repository.

## Files in this repository
- `SERVER_VERSION.md`: candidate package URL and SHA-256.
- `server.properties.example`: low-load private survival settings for the legacy server candidate.
- `allowlist.example.json`: empty private allowlist template.
- `HOSTING_RESEARCH.md`: research and unresolved issues.

## Important networking blocker
Microsoft's current Bedrock setup guide says that the October 29, 2026 networking migration affects online self-hosted servers, and recommends BDS 26.60+ with TCP+UDP port 19132 and `transport=nethernet` for affected servers.

The candidate BDS 1.21.132.3 is older and should not be assumed to support that new transport. Do **not** add `transport=nethernet` to this legacy template unless the exact server build documents/supports it. A real join test from client 1.21.132.1 is mandatory. If the client displays Unsupported Transport or Outdated Client/Server, stop: do not expose the server publicly or claim it works.

## Privacy and safety defaults
- `online-mode=true` keeps Microsoft/Xbox authentication enabled.
- `allow-list=true` keeps the server private until approved Gamertags are added.
- Keep cheats off by default.
- Never commit XUIDs, access tokens, passwords, or personal account data.
- Back up the world before changing server builds.

## Not yet done
- No Severoo account has been created.
- No hosting panel has been accessed.
- No server package has been downloaded or run.
- No Bedrock client connection has been tested.
- No server address or port has been issued.
