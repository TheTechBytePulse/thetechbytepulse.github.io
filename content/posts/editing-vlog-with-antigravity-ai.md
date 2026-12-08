+++
title = "I Had 56 Unedited Clips. Antigravity Turned Them Into a Vlog in 40 Minutes"
date = '2026-12-08T10:55:13+05:30'
draft = false
author = "Prateep Gedupudi"
tags = ["Antigravity", "AI Video Editing", "Vlog", "YouTube", "Google AI Mode", "Mac M1", "GedupudiArts"]
categories = ["AI & Software", "Tools & Productivity"]
description = "54 video clips and 2 restaurant bill photos sat untouched for weeks. One AI prompt, 40 minutes of processing, and Antigravity handed me a finished 1080p vlog. Here's exactly how it happened."

[cover]
  image = "/images/editing-vlog-antigravity-cover.jpg"
  alt = "A young boy with spectacles sitting in a car backseat, with the chapter title 'The Problem' and a caption reading 'Explaining what happened to the spectacles earlier today' — a still from the GedupudiArts vlog."
  caption = "Chapter 1 of the vlog, assembled entirely by Antigravity AI."
+++

My son runs a YouTube channel called **GedupudiArts**. In September we had a fun day out — a broken spectacle frame, a surprisingly generous lens shop, a food stop, and a Decathlon visit. He recorded everything: 54 video clips and 2 photos of restaurant bills. I never got around to editing them.

The footage just sat there for weeks.

Then, while watching YouTube one evening, I came across a mention of **Antigravity** — an AI-powered video editor that can apparently work through an entire project from a written prompt. It's free to try. I figured I had nothing to lose.

---

### Step 1: Figuring Out the Right Prompt

I didn't just open Antigravity and start guessing. I went to **Google AI Mode** first and asked a simple question:

> *"Can Antigravity edit my videos?"*

What followed was a back-and-forth conversation where I explained the project: the number of files, the story I wanted to tell, the music, the captions, the color grade. Google AI Mode helped me work through every detail and eventually gave me a fully structured prompt I could paste directly into Antigravity.

You can read the full conversation here: [Google AI Mode Chat](https://share.google/aimode/mgY3ajTZJsypsOC7H)

---

### Step 2: Setting Up the Project

With the prompt ready, I did the following on my **MacBook Air M1**:

1. Installed **Antigravity**
2. Created a folder called `Vlog`
3. Copied all **56 files** into it (54 video clips + 2 restaurant bill photos)
4. Downloaded a **7-minute audio clip** from the YouTube Audio Library into the same folder
5. Opened Antigravity, pasted the prompt, and answered a series of yes / no / maybe questions as it worked through the project

The whole process took about **40 minutes**.

---

### The Prompt

Here is the exact prompt I used:

> Inspect all 56 files in my project folder. Follow these steps carefully to build a polished long-form vlog (around 5 to 10 minutes):
>
> **1. Sort & Filter:** Sort all files chronologically by their original creation/modification timestamp (oldest to newest). Exclude all .jpg/.png food bill photos from the video (use their timestamps only to mark where the food shop segment ends).
>
> **2. Remove Duplicates:** Detect repeated takes or near-identical clips (by checking duration, visual similarity, and speech) and keep only the single best/cleanest take of each moment.
>
> **3. Audio & Mic Detection:** Check every video clip for speech/audio levels and transcribe any spoken dialogue (e.g., using Whisper). Keep the original audio at full volume ONLY on clips where my son is speaking with the mic. Mute ambient noise on silent/non-speaking clips.
>
> **4. Move the Outro to the End:** Search the spoken transcripts for the clip where he asks viewers to 'subscribe' and says 'bye.' Remove that clip from its chronological spot in the middle and place it as the very last clip of the video.
>
> **5. Story Structure & Captions:** Arrange the remaining clips into our day's story: (a) Broken spectacle holders & worry about warranty, (b) Lens shop repairing it for free without asking warranty details, (c) Food shop stop, (d) Trying sports gear at Decathlon & heading home, and (e) The 'Subscribe & Bye' outro. Add clean, readable on-screen text captions to narrate the silent parts of the story.
>
> **6. Music & Audio Ducking:** Add bg_music.mp3 looped smoothly throughout the video. Keep the music at a pleasant level during silent clips, and automatically duck (lower) it to ~15% whenever my son is speaking with the mic.
>
> **7. Color Grade & Export:** Apply a warm, vibrant vlog color grade across all clips (slightly boost warmth, contrast, and saturation, and lift shadows on darker indoor shots). First, print a summary table of the chosen clips, timestamps, and detected transcripts for me to confirm, then render the final 1080p MP4.

---

### What Antigravity Did With It

Antigravity worked through each step methodically. Before rendering, it printed a summary table of the selected clips, their timestamps, and the transcribed dialogue — giving me a chance to confirm everything looked right. Then it rendered the final video.

The result was a **clean 1080p HD vlog** with:

- Chapters and story structure intact
- Captions on the silent segments
- Background music that ducks under his voice automatically
- Warm color grading that made the indoor shots look much better
- The subscribe/bye outro correctly placed at the very end

I uploaded it to his channel as-is, without touching a single frame in a traditional editor.

---

### Watch the Vlog

{{< youtube Xlc8ZKS_0fY >}}

The video is live on **GedupudiArts**. Go give it a watch — and maybe subscribe while you're there.

---

### What I Took Away From This

A few things stood out:

**Using Google AI Mode to build the prompt first was the right move.** Antigravity is powerful, but the quality of the output is directly tied to the clarity of your instructions. Spending time in a conversational AI to refine the prompt before running the actual job saved a lot of guesswork.

**The timestamp-based story sorting is underrated.** I didn't have to rename or organize a single file. Antigravity read the original creation timestamps, figured out the chronological order, and built the story arc from that alone.

**Putting the outro-detection step in the prompt was key.** His "subscribe and bye" clip was recorded in the middle of the day but needed to be the last thing in the video. Giving Antigravity a transcript-based instruction to find and relocate it worked perfectly.

**40 minutes for a finished vlog is wild.** That's less time than it usually takes me just to scrub through the raw footage. The video isn't what a professional editor would produce, but for a kid's YouTube channel, it's more than good enough — and it captured the day's story accurately.

If you have a backlog of unedited footage, Antigravity is worth trying. Just take the time to build a proper prompt first.
