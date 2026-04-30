
# Welcome to the GuardLink wiki

GuardLink is a nation simulator and RP toolkit for ComputerCraft. Each server represents a nation with its own identity, economy, laws, and government type.

## Overview

### How it works
Clients talk to  available servers via the discovery channel (65535 by default). All communication is encrypted with RSA for the initial handshake and AES for the session afterwards. The server's identity is cryptographically certified with a certificate authority that exists outside of the game, so clients can verify if the server is legitimate using a public master key*¹. The security measures are not extensively tested and may contain vulnerabilities. While its more than enough for the average user, someone dedicated may circumvent them. 

After a successful login, the client owns a session key for future requests. For the duration of the session, the server switches to a different channel every 30 seconds. Depending on the nation settings, account registration may require an invite code. The client API handles most of the routine work (like the handshake and channel rotation) automatically.

### Ethics & Government types
Each nation selects an ethic during setup which affects balancing, role capacity, and which features are available. Some mechanics are locked or unlocked depending on the ethic. An Authoritarian nation has a high "stability" modifier, allowing them to pass more laws than a nation with less stability. Most rules are defined in this [ruleset](https://github.com/GoldeneToilette/GuardLink/blob/main/ruleset.lua). Keep in mind that these rules are easy to bypass and it's up to the players using GuardLink to maintain fairness.

### Features
| Feature | Status |
|---|---|
| Accounts & Identities | ✅ Done |
| Wallets & Currency | ✅ Done |
| Permission system | ✅ Done |
| Minimal client API | ✅ Done |
| Secure Networking | ✅ Done |
| Laws & Taxes | ✅ Done | 
| Properties, Real Estate & GPS | Planned |
| Companies, Stock Market & Jobs | Planned |
| Inter-server interactions | Planned |
| Official Client | *WIP* |
| Server GUI | *WIP* |
| Messenger | *WIP* |

*If interested in contributing, feel free to reach out via discord DM (glittershitter) or the Computercraft discord server*

**¹ Enabling the CA contacts an external Cloudflare Worker which stores your server's IP, nation name, public key, and registration date. You can opt-out of this feature during setup or implement your own CA.*