# AgarRepacker

This project is archived and no longer works with current Agar.io servers.

Agar.io was much more than a browser game during the years when this project was built. Around the official client, a large community of developers, reverse engineers and players created custom clients, browser extensions and mods. Custom skins, improved HUDs, macros, automation, bots and protocol tools expanded the game beyond what the official client provided.

For many of us, that community was also a place to learn. People shared packet formats, experimented with the JavaScript client, built their own tools and tried to understand how the game communicated with its servers. It was an informal but very practical introduction to programming, networking and reverse engineering.

As Miniclip moved Agar.io to an Emscripten-based implementation, the client and server protocol changed. The old extensions and custom clients were still available, but they could no longer communicate with the updated server. A large part of the modding ecosystem was left behind by that transition.

AgarRepacker was a personal experiment to understand the new protocol and determine whether the old ecosystem could be connected to it again.

## What It Did

```mermaid
flowchart LR
    A[Legacy Agar.io client] <--> B[AgarRepacker] <--> C[Agar.io server]
```

AgarRepacker connected both sides and translated their protocols in real time:

- fetched the current `agario.js` and `agario.core.js` bundles;
- extracted the current client and protocol versions from obfuscated JavaScript;
- processed encrypted and compressed server data;
- rebuilt game state for legacy clients; and
- translated player input into the format expected by the server.

The two protocols did not represent game state in the same way, so this was not just forwarding bytes from one socket to another. The proxy had to parse and reconstruct cells, positions, sizes, colors, skins, nicknames, viruses, leaderboard data and removed nodes.

## Protocol References and Packet Conversion

The two sides of the bridge are documented in the following references:

- **Newer protocol / protocol 18 side:** [NuclearC/agar.io-protocol](https://github.com/NuclearC/agar.io-protocol), packet structures, world updates (`0x10`), compressed packets (`0xff`) and the newer client/server messages.
- **Old protocol 5 side:** [dollthing/Agar.io-Protocol](https://github.com/dollthing/Agar.io-Protocol/blob/master/Protocol.md), protocols 4 through 8 and the packet layouts used by the old clients.

The conversion operated at the data level:

- the server sent encrypted data, while the handshake provided the movement key and version information used to derive the encryption keys;
- `0xff` compressed envelopes were decompressed with LZ4, exposing packets such as world updates (`0x10`) and border updates (`0x40`);
- the `0x10` world update was parsed into an in-memory representation of cells, including IDs, positions, sizes, colors, skins, names, flags and removals;
- `repacker.js` mapped those fields and serialized them into a legacy protocol 5 `0x10` packet for the old client;
- modern leaderboard packets (`0x35`/`0x36`) were converted to the legacy leaderboard packet (`0x31`); and
- legacy client input (`0x00` spawn, `0x10` movement, `0x11` split and `0x15` eject) was parsed and sent to the modern server in its encrypted format.

## Personal context

Agar.io was more than a game for me. A significant part of my youth and adolescence was shaped by this community, and it was where I learned how to program, reverse engineer software, understand networking and build things that other people could use.

Much of what I do today traces back to this community. The people, the projects, the packet dumps, the early experiments and the **.io research and development group** had a much bigger impact on me than I understood at the time.

Much of my success in technology comes from the skills I learned here first: reverse engineering, networking, binary formats, independent learning and building tools from scratch. Much of what I do today is a more advanced version of the things I started experimenting with in this community.

## Thanks

This project would not have been possible without the Agar.io modding and reverse-engineering community. The [newer protocol / protocol 18 reference](https://github.com/NuclearC/agar.io-protocol) and the [old protocol 5 reference](https://github.com/dollthing/Agar.io-Protocol/blob/master/Protocol.md) were important resources for understanding how the packets were structured and converted between the two sides.

Special thanks to **Nel**, **MrSonic Master**, **Henopied** and the other reverse-engineering friends whose names I no longer remember. Thanks also to the **.io research and development group**, a community of people who worked to understand the protocol and keep the old ecosystem alive before everything changed.

## License

See [LICENSE](./LICENSE).
