# SHERKA SERVER

A free-cloud Minecraft Bedrock server project.

## Confirmed client

- Edition: **regular Minecraft Bedrock** (not Minecraft Education).
- User-visible Android version: **1.21.132.1**.
- Target is the regular Bedrock 1.21.132 release family. Do not substitute Minecraft Education Dedicated Server.

## Compatibility gate

- Public Bedrock Dedicated Server version history lists regular Bedrock server builds **1.21.132.1** and **1.21.132.3** for the 1.21.132 client family.
- The separately listed **1.21.133.2** build belongs to Minecraft Education Dedicated Server and must not be selected for this regular Bedrock client.
- Version-family matching is not a substitute for a real client/server join test. Do not declare compatibility until the exact client connects successfully.
- Microsoft documents a networking migration rolling out from October 29, 2026. For affected current BDS versions, Microsoft says to use BDS **26.60 or newer**, open TCP and UDP 19132, and set `transport=nethernet`. This may conflict with the user's older 1.21.132.1 client/server target, so the old-client handshake and transport compatibility is a blocking test before deployment.
- Official BDS runs on 64-bit Windows or Ubuntu Linux. Microsoft lists Ubuntu 22.04 LTS or later and a 4 GB RAM minimum; official Linux builds are not available for ARM phones.

## Hosting candidate

**Severoo** is a candidate, not yet approved:
- Its public page advertises Bedrock Dedicated Server hosting, up to 6 GB RAM and 15 GB NVMe on a free plan, without a payment card.
- It says free servers can remain online 24/7 while renewed using free account credits; renewal is required every few hours depending on the plan.
- Before choosing it, confirm that its panel offers the regular Mojang BDS software/version needed, supports the required TCP and UDP networking, and allows the target 1.21.132.1 client to connect. Do not assume its Geyser/Java option is equivalent to native BDS.

## Project constraints

- Prefer free hosting with no payment card.
- Host in the cloud, not on the user's phone.
- The server should remain online while the phone is offline, if the host supports persistent hosting and required renewals are completed.
- Never commit account tokens, passwords, private keys, or personal data.

## Next checks

1. Find a verifiable official/archive BDS package for the regular 1.21.132 release family.
2. Resolve the October 2026 transport change against the older client target.
3. Verify the host's BDS software selection, persistent process, renewal rules, and inbound TCP/UDP support.
4. Perform a real join test before calling the server ready.
