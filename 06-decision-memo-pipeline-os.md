# Decision Memo: Turn Long Videos into Shorts Without Uploading Them

**Product:** Pipeline OS (working title), a browser workspace where small apps chain together like Unix pipes
**Type:** Decision memo
**Status:** Built end to end, November 2026. Real-hardware checks still open.

> Adapted from the project's design notes and change history for public reading. It covers the problem, the options and how each choice was judged, not the code.

## Decision

Build the first product as a **pipeline of small, single-purpose apps that run entirely in the browser**: transcribe, find highlights, cut vertical clips, burn in captions, export. Each app declares what it takes and what it makes (`Video → Transcript`), and the user chains them like a command line:

```
vault:stream.mp4 | transcribe | highlights --top 5 | cut-shorts | caption | export
```

The video never leaves the creator's computer. The first market is solo creators who turn long videos and streams into Shorts, Reels and TikToks.

## Problem

A creator who streams for two hours wants five good 30-second clips. Today that means uploading a multi-gigabyte file to a clipping service, waiting, paying per minute and trusting a stranger's server with unreleased footage. The tools are also sealed boxes: if the captions look wrong or the picks are bad, there is no way to swap one step for a better one.

## Options considered

| Option | Why not (or why) |
| --- | --- |
| A cloud clipping service | Familiar, but uploads, per-minute costs and footage on someone else's server are the exact complaints. Rejected. |
| A desktop app | Fast, but an install and a platform build for every OS before anyone tries it. Held back; a desktop wrapper stays an open question. |
| One monolithic browser editor | Local, but every improvement means rebuilding the whole thing, and no one else can add a step. Rejected. |
| **Typed pipes of small browser apps** | Local by default, each step replaceable, and the same engine serves a text shell now and a visual canvas later. **Chosen.** |

## Principles that settled the details

- **Types are the product.** A shared catalogue of types (`Video`, `Transcript`, `Highlight[]`, `Clip[]`) lets any app connect to any other. A pipeline whose types don't line up is refused before anything runs, with the exact step that failed: `step 3 (upper) takes Text, but step 2 (wordcount) outputs Number`.
- **Lineage on everything.** Every output records what it was made from and which app version made it. Any clip can be traced back through the captions, the cut and the highlight to the source video, shown as a family tree.
- **Apps never talk to each other.** Each app runs sandboxed with no network. All data goes through the kernel, which also downloads model weights for the app and checks them against a fingerprint.

## Choices made along the way

- **WebCodecs instead of ffmpeg.wasm for cutting clips.** ffmpeg.wasm is the obvious choice, but it is a 30 MB download and encodes on the CPU. The browser's own video encoder uses the computer's hardware and costs nothing to download. Chosen.
- **Whisper in the browser, on the GPU when there is one.** Transcription runs Whisper locally, on WebGPU when available and on the CPU otherwise. Each device downloads only its own weights, about 106 MB on the CPU instead of every variant.
- **Measure memory before optimising it.** Whisper peaked near 1 GB on the CPU. Measuring showed the cost sat inside the ML runtime, not in avoidable copies, so instead of chasing copies we added a smaller model (about 30% less memory, twice as fast, less accurate). Devices with 4 GB or less pick it automatically.
- **Backpressure between steps.** A slow step pauses the ones before it, back to the file being read, so a long recording never piles up in memory between steps.
- **Word-level timing for captions.** Captions highlight the word being said, using Whisper's own word alignment rather than guesses. The same timing exposed Whisper's hallucinations: invented lines like "Thanks for watching!" are squeezed into almost no time, so lines faster than 15 words a second are dropped. On a 22-minute test video that removed 27 of 478 segments.

## Keep the negative results: tuning highlights

Highlights are picked from the transcript alone, so they are instant and need no download. Version 1.0 was tuned on synthetic transcripts and looked fine. On a real 22-minute interview vlog it ranked excited banter ("Did it do it? Oh my god.") above real explanations: of the top 5, 3 were good and 2 were bad.

Version 1.1 rewards full sentences, grades hooks and emphasis instead of counting them, and penalises lines that open mid-conversation. On the same video the top 5 became 4 good, 1 neutral and none bad. It still misses moments that work on screen but read as short lines, such as a live camera demo; audio energy or a small local model could catch those later.

## How success is judged

- **The gate:** a 30-minute video becomes 5 captioned clips on an ordinary laptop, well under 30 minutes. The CPU path runs about twice real time, so roughly 15 minutes. The GPU path still needs timing on a real laptop GPU.
- **Clips upload where creators post.** On Linux, clips carry Opus audio; acceptance by YouTube, TikTok and Instagram is still to be checked.
- **Picks a human would keep,** judged on real videos across formats, not only on scores. Tutorials, gaming and podcasts are next.
- **Nothing leaves the device** unless the user turns on a cloud step, and none exist yet.

## What stays out

Accounts, payments, mobile, collaboration, posting to social platforms and an app marketplace. Each is useful later, but none answers whether the core loop works: a long video in, five good clips out, on the creator's own machine.
