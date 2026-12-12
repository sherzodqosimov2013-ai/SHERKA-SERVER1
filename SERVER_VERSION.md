# Selected BDS package candidate

## Target client

Regular Minecraft Bedrock Android **1.21.132.1** (release family 1.21.132).

## Native Bedrock server package

- Server version: **1.21.132.3**
- Platform: Linux x86-64
- Official Mojang URL: https://www.minecraft.net/bedrockdedicatedserver/bin-linux/bedrock-server-1.21.132.3.zip
- SHA-256: `07ca4ccf404dfdda02870d47b4a60301a298298018a031989a8c7ef8482d958d`

The community-maintained EndstoneMC/bedrock-server-data registry records this official download URL and hash under release 1.21.132. The public BDS version history associates server 1.21.132.3 with regular Bedrock client 1.21.132.

## Important test still required

This package is the best identified version-family candidate, but the project has not yet downloaded or run it, and the user's exact 1.21.132.1 client has not joined it.

Microsoft's current setup guide describes a networking migration beginning October 29, 2026, with BDS 26.60+ and NetherNet settings for affected servers. Because this target is an older 1.21.132 family, verify the old-client handshake and current transport behavior before deployment.

## Sources

- Mojang official BDS download page: https://www.minecraft.net/en-us/download/server/bedrock
- EndstoneMC release metadata: https://github.com/EndstoneMC/bedrock-server-data/blob/v2/release/1.21.132/metadata.json
- BDS version history: https://minecraft.wiki/w/Bedrock_Dedicated_Server_version_history
- Microsoft networking/setup guide: https://help.minecraft.net/hc/en-us/articles/49914677714957
