# Zhiwen Yang

I build developer tools for Apple platforms and contribute to open-source software. I like tracking down bugs that only show up when devices, operating systems or app versions differ.

## LocalSend · Fixing freezes on large clipboard transfers

[LocalSend](https://github.com/localsend/localsend) is a cross-platform file-sharing app with **100,000+ GitHub stars** and [**35 million+ downloads**](https://localsend.org/). The team merged [my fix for large-message freezes](https://github.com/localsend/localsend/pull/3737) in November 2026.

A [Windows-to-Android transfer](https://github.com/localsend/localsend/issues/2830) could freeze the receiving app before the transfer even began. I traced the problem to the preview. The receiver was laying out the entire clipboard as a single paragraph.

I capped inline previews at **16 KiB** across HTTP, WebRTC and browser sharing. Short messages still appear instantly. Longer ones arrive as complete text files, even when an older client sends an oversized preview.

I added **18 regression tests** covering UTF-8 boundaries, emoji, older clients and file integrity. All **120 Flutter tests** passed locally. I also sent a 111,000-byte message through a macOS loopback test and verified that the received file matched the original byte for byte.

## What I maintain

[**Apple TV Cache Reclaim**](https://github.com/kneeyard126/appletv-cache-reclaim) helps Apple TV users recover storage occupied by system caches without a factory reset. I maintain its Python CLI, tvOS app and coding agent skill. In [v1.1.0](https://github.com/kneeyard126/appletv-cache-reclaim/commit/ee1329bb023af1a561e0ce6f0f26da8ae63da29d), I added JSON reports, storage summaries across multiple apps and incremental builds.

## Other contributions

| Project | What I contributed |
| --- | --- |
| [Colab-yoga #2](https://github.com/incredible404-rgb/Colab-yoga/pull/2) | Built a native Apple Silicon menu bar app and a portable distribution with its own Python runtime. |
| [Colab GPU LLM Service #1](https://github.com/incredible404-rgb/colab-gpu-llm-service/pull/1) | Ported process management and the local MCP bridge to macOS. Verified automatic pairing with Colab-yoga and ran all 256 unit tests successfully. |
| [Music Assistant #8022](https://github.com/music-assistant/server/pull/8022) | Refactored the Apple Music integration so other modules use public methods for tokens and recommendation data. |
| [Macrocosm iota #196](https://github.com/macrocosm-os/iota/issues/196#issuecomment-5669268947) | Reproduced a training worker failure on an M4 Mac mini and shared logs showing missing model partitions and a negative download count. |

[Browse my merged pull requests →](https://github.com/pulls?q=is%3Apr+author%3Akneeyard126+is%3Amerged)
