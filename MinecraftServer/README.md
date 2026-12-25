# Minecraft Server

Larkin wants to build a Minecraft server, so I'm going to try.

# Matt's Server

http://minecraft.mattwolfley.com


# Prior Art

We tried VMWare Fusion, but there was not enough support for M2/M3. 

UTM works for compatibility with mac. 

We tried an [Ubuntu (noble 24.04)](https://cdimage.ubuntu.com/releases/noble/release/) linux server on UTM which supports Java, but then we couldn't do Playstation or Windows clients. 

We started down the road to install Bedrock on Windows 11, but that requires an MSDN license. Matt said he would help us with that, but I could not find an M3 version of Windows, so I would have to figure out how to do emulation on UTM.

Instead I've returned to figure out how to do this on Linux.

# Research

To avoid hosting for 15/month, we're going to build our own. 

[Fandom Wiki - Setting up a minecraft server](https://minecraft.fandom.com/wiki/Tutorials/Setting_up_a_server).

1) [Setup Linux on UTM](AppleUTMLinux.md)
https://docs.getutm.app/guides/ubuntu/


## Open Questions
Virtualize? Or not virtualize.

Probably if we don't virtualize we can't run the right Java. I think it is best to avoid that out the gate, and our machines have sufficient performance it should be fine to virtualize 2026-04-06