# bt-rs

I take consoles and games apart to see what they can really do, then publish the tools and what I found. Most of it is built with [Claude Code](https://claude.com/claude-code). Each repo says what was tested and what wasn't.

## Modding games on consoles

| Repo | What it does |
|---|---|
| **[skyrim-ps5-modding](https://github.com/bt-rs/skyrim-ps5-modding)** | The PS5 version of Skyrim loads ordinary PC plugins from its own Creations folder. How that works, and converters for the files that need changing: animations, textures, archives, old meshes. |
| **[rdr2-ps4-modding](https://github.com/bt-rs/rdr2-ps4-modding)** | Turns PC mods for Red Dead Redemption 2 into files the PS4 version can load: data tables, XML and textures. The file formats are written down too. |

## Taking programs apart

| Repo | What it does |
|---|---|
| **[elfatlas](https://github.com/bt-rs/elfatlas)** | Reads a big stripped program once, then answers questions about it in milliseconds: who calls this, who uses this text, what's in this class. 276,000 functions in 14 seconds. |
| **[jcrack](https://github.com/bt-rs/jcrack)** | Finds the names behind the hashes RAGE games use in place of names. One C file. |

## PS5

| Repo | What it does |
|---|---|
| **[ps5-fw1240-notes](https://github.com/bt-rs/ps5-fw1240-notes)** | How the PS5 kernel really answers on firmware 12.40, measured, with the probes and raw results. Also traps from working on a PS5 from a Mac. |
| **[ps5-mac-tools](https://github.com/bt-rs/ps5-mac-tools)** | Keeps a console's homebrew up to date from a Mac, and records the kernel log through crashes. |

## AI on consoles

| Repo | What it does |
|---|---|
| **[console-ai](https://github.com/bt-rs/console-ai)** | A Mac and iPhone app for your own local models: a PS5, an Xbox or any OpenAI-style server. Chat with one, put two on the same job, let one work on your files with your OK, make images, and send downloads straight to the console. |
| **[xbox-llm-queue](https://github.com/bt-rs/xbox-llm-queue)** | Lets Claude hand bulk work to a small model running on an old Xbox, with measurements of what a model that size can and can't do. |

## Work on other people's projects

- **[AnyPS5](https://github.com/boykopovar/AnyPS5)**: console measurements of [interrupts](https://github.com/boykopovar/AnyPS5/pull/28731), [clocks](https://github.com/boykopovar/AnyPS5/pull/29636) and [sockets](https://github.com/boykopovar/AnyPS5/pull/29638), and a [fix](https://github.com/boykopovar/AnyPS5/pull/30078) that came out of them. All merged.
- **[PS5Debug-studio](https://github.com/alfizari/PS5Debug-studio/pull/5)**: a lock for a bug that stops every game from starting until you restart the console. Waiting for review.
- **[remoteplay_unlock](https://github.com/earthonion/remoteplay_unlock/pull/5)**: how to run its scanner without a USB drive. Waiting for review.

There are no game files, keys or exploits in any of my own repos.
