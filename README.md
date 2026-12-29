# b1.7.3-rust-reconstruct

1:1 reconstruction of the Minecraft Beta 1.7.3 client and server in Rust. Archived, work continues in [b1.7.3-rust-rewrite](https://github.com/qad3n/b1.7.3-rust-rewrite).

## Build and run

```
git clone --recurse-submodules https://github.com/qad3n/b1.7.3-rust-reconstruct.git
cd b1.7.3-rust-reconstruct
./run.sh
```

`run.sh` starts the client and `run_server.sh` the server. Game assets are not included, see [assets/README.md](assets/README.md).

## Source layout

```
crates/
  game/       shared by the client and server
  client/     beta173
  server/     beta173_server
  launcher/   beta173_launcher
  common/     NBT, noise, chunk coordinates
  jvm/ lwjgl/ awt/   stand-ins for the Java pieces the game used
vendor/       pudscode (sound), a submodule
```

Minecraft belongs to Mojang and Microsoft. This is a hobby project, not affiliated with them.
