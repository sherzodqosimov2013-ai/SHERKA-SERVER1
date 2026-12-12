# SHERKA SERVER

A free-cloud Minecraft Bedrock server project.

## Confirmed client

- Edition: **regular Minecraft Bedrock** (not Minecraft Education).
- User-visible Android version: **1.21.132.1**.
- Its release family is **1.21.132**.

## Candidate native server package

- Regular Bedrock Dedicated Server package: **1.21.132.3** (Linux).
- The version history associates BDS 1.21.132.3 with regular Bedrock client 1.21.132.
- Official Mojang download URL and SHA-256 are recorded in [SERVER_VERSION.md](SERVER_VERSION.md).
- This is a version-family match, not yet a successful client connection test.

## Compatibility gate

- Do not use Minecraft Education Dedicated Server **1.21.133.2** for the regular Bedrock app.
- Microsoft documents a networking migration rolling out from October 29, 2026. For affected current BDS versions, Microsoft says to use BDS **26.60 or newer**, open TCP and UDP 19132, and set `transport=nethernet`.
- The target client/server family 1.21.132 predates that migration. We must test whether this older client and BDS pair can still connect in the current network environment; do not claim it is ready until tested.
- Official BDS runs on 64-bit Windows or Ubuntu Linux. Microsoft lists Ubuntu 22.04 LTS or later and a 4 GB RAM minimum; official Linux builds are not available for ARM phones.

## Hosting candidate

**Severoo** is a candidate, not yet approved:
- Its public page advertises native Bedrock Dedicated Server hosting, up to 6 GB RAM and 15 GB NVMe on a free plan, without a payment card.
- It says free servers can remain online 24/7 while renewed using free account credits; renewal is required every few hours depending on the plan.
- Before choosing it, confirm that its panel offers the regular Mojang BDS software/version needed, supports the required TCP and UDP networking, and allows the target 1.21.132.1 client to connect.

## Project constraints

- Prefer free hosting with no payment card.
- Host in the cloud, not on the user's phone.
- The server should remain online while the phone is offline, if the host supports persistent hosting and required renewals are completed.
- Never commit account tokens, passwords, private keys, or personal data.

## Next checks

1. Confirm Severoo can install or accept the BDS 1.21.132.3 package.
2. Confirm the host's port protocol support and renewal schedule.
3. Test a real join from Bedrock 1.21.132.1.
4. Only then add final deployment configuration and call the server ready.
