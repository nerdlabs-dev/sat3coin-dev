Sat3coin 1.4.0.1
================

The first Sat3coin wallet built for today's computers. It runs on current
Windows, macOS and Linux, downloads the block chain much faster, and has a
resizable window with a Peers tab for finding and managing connections.

Nothing about the coin changes: same rewards, same rules, same network.
It connects to older 1.4 wallets as usual.

Downloads
---------

Each file is a .zip; unzip it and run the program inside.

| System | Wallet (GUI) | Daemon |
|---|---|---|
| Windows 10/11, 64-bit | `sat3coin-qt-…-win64.zip` | `sat3coind-…-win64.zip` |
| Windows 7 or newer, 32-bit | `sat3coin-qt-…-win32.zip` | `sat3coind-…-win32.zip` |
| Linux (Ubuntu 24.04 and other current systems) | `sat3coin-qt-…-linux-x86_64.zip` | `sat3coind-…-linux-x86_64.zip` |
| Older Linux (Ubuntu 18.04 and newer) | `sat3coin-qt-…-ubuntu18.04-x86_64.zip` | `sat3coind-…-ubuntu18.04-x86_64.zip` |
| macOS, Apple Silicon | `Sat3coin-…-macos-arm64.zip` | `sat3coind-…-macos-arm64.zip` |
| macOS, Intel | `Sat3coin-…-macos-x86_64.zip` | `sat3coind-…-macos-x86_64.zip` |

The Windows and Linux programs need nothing else installed (on Linux the
wallet uses the system's Qt 5). The macOS app isn't notarised: the first
time, right-click it and choose Open. If macOS says the daemon "can't be
opened", run `xattr -d com.apple.quarantine sat3coind` once.

Back up `wallet.dat` before upgrading.

What's new
----------

Faster, steadier block download
- Blocks come in batches of 500 to 2000 (`-blockbatchsize`).
- The wallet picks the closest peer (lowest ping) at the height the network
  agrees on, and moves to another one if it stalls, runs out of blocks, or a
  much closer peer turns up.
- While catching up the wallet doesn't hand out blocks itself, and it no
  longer pauses waiting on old proof-of-work blocks.
- Block files are 25 MiB each in a `chain` folder; existing files are moved
  there on the first start.

The window
- Can be resized; opens at 1050x720.
- The sync bar shows the time left and blocks per minute; the block height
  updates live.
- The sync icon animates again (the old file was in the wrong format).
- Sharp on high-resolution and scaled displays.
- The stake report is a window you can keep open (Information > Show stake
  report).

Debug window
- Peers tab: every connected peer with its version, height, ping and traffic.
  "Try seed nodes" and "Try all known peers" connect right away instead of
  waiting; right-click a peer to disconnect it.
- Network Traffic tab with a live graph.

Wallet
- Change goes back to the address the coins came from, so a backup always
  holds the key for it (turn off with `-returnchange=0`).
- MultiSend fixes: one payment per stake, disabled addresses only skip their
  own stakes.
- On first start a `sat3coin.conf` is written with a random RPC login (RPC
  stays off in the GUI wallet until you turn on `server=1`).

RPC
- New: `getwalletinfo`, `addnode`, `getaddednodeinfo`, `disconnectnode`,
  `findpeers [seeds|all]`, `getnetworkhashps`; `getpeerinfo` shows heights,
  traffic and `minping`; `getstakereport` rewritten.
- Works with the eIquidus block explorer.

Removed
- Finding peers over IRC (the IRC network it used is long gone) and the old
  "what is my IP" web lookups: the wallet now learns its public address from
  its peers.
