# discord-phoenix

fully patched discord phoenix desktop client — no external loader or runtime injection required.

[![discord presence](https://lanyard.cnrad.dev/api/1420036436505268244)](https://discord.com/users/1420036436505268244)

## patches included

all patches are applied statically to the binaries:

- **access gate bypass** (`discord.exe`): `clientaccessgate` returns `2` (no gate), bypassing the account access block.
- **notification gate fix** (`discord.exe`): `client_access::enforced` returns `false` so message alerts and notification sounds are never dropped.
- **build expiry removal** (`discord.exe`): `build_expiry::state` takes the non-expiring return path permanently, removing the 14-day build expiry lockout and 7-day nag.
- **krisp host check bypass** (`discord.exe` & `discord_media.exe`): bypasses the authenticode host-signature check so krisp noise suppression works on the patched unsigned binaries.
- **installer verification bypass** (`windows-x64-setup.exe`): patches `winverifytrust` in `discordphoenixsetup.exe` and packs the patched `app/` payload with zstd (`~237 mb`).

## download & install

grab the latest build from [releases](https://github.com/snipe1337/discord-phoenix/releases):

- **installer**: download `windows-x64-setup.exe` and run it directly.
- **standalone**: download the `standalone` archive, extract it, and run `discord.exe`.


## links

- repo: [github.com/snipe1337/discord-phoenix](https://github.com/snipe1337/discord-phoenix)
- releases: [github.com/snipe1337/discord-phoenix/releases](https://github.com/snipe1337/discord-phoenix/releases)
