---
title: "Audio and Music on Civitai"
slug: "audio-and-music-on-civitai"
date: "2026-10-26T21:00:00Z"
author: "civitai"
categories:
  - "civitai"
  - "guides"
  - "audio"
tags:
  - "audio"
  - "music"
  - "ace-step"
  - "guide"
excerpt: "How to make music, voices and sound effects in the Civitai generator with ACE Audio, MiniMax Music 3, Seed Audio and Sonilo: what each engine takes, how long a track can be, what it costs in Buzz, and how to train your own audio LoRA in Training Studio."
image: "/images/guides/audio-and-music-on-civitai/cover.webp"
seo:
  title: "Audio and Music on Civitai - Civitai Education"
  description: "Generate music, voices and sound effects on Civitai with ACE Audio, MiniMax Music 3, Seed Audio and Sonilo, and train an ACE-Step audio LoRA in Training Studio. Lengths, controls and Buzz costs."
---

| **Last Updated** | **Changes** |
| --- | --- |
| 12/24/2026 | Added Seed Audio, with voices and sound effects, and covers for more engines. Updated the list of engines and the field names. |
| 12/16/2026 | Added the Music page: sharing a song, genres, lyrics, timed comments and playlists. |
| 10/26/2026 | First version. |

## What is on offer {#what-is-on-offer}

The Civitai generator can make **music**, **voices** and **sound effects** from a text description. It does this with four engines: **ACE Audio**, **MiniMax Music 3**, **Seed Audio** and **Sonilo**. You describe the sound, and for the song engines you can also write the lyrics.

To have words spoken aloud, use [Create Voice](#create-voice) with Seed Audio. If you want spoken sound inside a video, some video engines can generate audio with the clip. See [Video Engines on Civitai in 2026](/video-engines-on-civitai-in-2026/).

Songs you post show up on the [Music page](https://civitai.com/music), where anyone can listen, comment and save them to playlists. See [Share your song on the Music page](#music-page).

You can also train your own audio LoRA on the ACE-Step models in Training Studio. That is covered [near the end](#train-your-own).

## Start a track {#start-a-track}

1. Open the generator from the **Create** button.
2. In the workflow selector, choose **Create Music**. The app describes it as "Generate music from text description and lyrics". It is listed under **Audio**, next to **Create Voice** and **Create Sound Effect**, which use [Seed Audio](#seed-audio).
3. Pick an engine in the base model selector: **ACE Audio**, **MiniMax Music 3**, **Seed Audio** or **Sonilo**. ACE Audio is the default.
4. Describe the track, set a length, and generate. The cost button next to Generate shows the price before you spend.

The form changes with the engine. The next section compares them.

## The engines at a glance {#the-engines-at-a-glance}

Prices are what the generator's price check returned on October 26, 2026 (Seed Audio: December 24, 2026), in Buzz, for the generation itself in Custom mode, with no cover image, at the length shown. Simple mode and a generated cover add steps, so your price can be higher, and **the cost button, which shows the total, is the source of truth**. For how Buzz colors work, see [Buzz Colors: Blue, Yellow and Green](/buzz-colors-blue-yellow-and-green/).

| Engine | Makes | Length you can set | Lyrics | About Buzz |
| --- | --- | --- | --- | --- |
| ACE Audio | Songs | 1 to 190 seconds (60 by default) | Optional, in Custom mode | 16 for 60 seconds (XL Turbo) |
| MiniMax Music 3 | Songs | 30 to 300 seconds, in steps of 10 (60 by default) | Required in Custom mode | 45 for 60 seconds |
| Seed Audio | Songs, instrumentals, voices and sound effects | Music 10 to 360 seconds; voice 1 to 120 seconds; sound effect 1 to 30 seconds | Optional, in Custom mode | Up to 195 for 60 seconds of music; up to 49 for a 15 second voice clip; up to 17 for a 5 second sound effect |
| Sonilo | Music, or a sound effect | Music 5 to 360 seconds; sound effect 0.5 to 180 seconds | None; a prompt only | 176 for 60 seconds of music; 19 for an 8 second sound effect |

For songs, every engine except Sonilo has two modes, **Simple** and **Custom**. Simple takes one prompt and a chat model drafts the lyrics for you. Custom lets you write the music description and the lyrics yourself. Simple mode runs that drafting step first, which may change the price, so check the cost button.

### Which one to try first {#which-one-to-try-first}

This is a pick by cost and length, not by sound quality, which you should judge by ear:

- **ACE Audio** for low-cost tries (on the XL Turbo version, it was the cheapest we checked). Songs run up to 190 seconds.
- **MiniMax Music 3** or **Seed Audio** when you want a longer song, up to 300 and 360 seconds. (Sonilo music also runs to 360 seconds.) Seed Audio and Sonilo cost the most of the four at 60 seconds, so try ideas on ACE first.
- **Seed Audio** for a spoken voice. It is the only engine with Create Voice.
- **Seed Audio** or **Sonilo** for sound effects. Seed Audio goes up to 30 seconds and Sonilo up to 180.
- **Sonilo** for music from a prompt alone, with no lyrics to write. Seed Audio can do this too, with **Instrumental** ticked.

## ACE Audio {#ace-audio}

ACE Audio is the default music engine. On the default XL Turbo version it was the cheapest option we checked. The version picker offers **XL Turbo** (the default), **Turbo**, **XL SFT**, **XL Base** and **Base**. The Turbo versions are the fast ones. The Base and SFT versions run more steps.

- **Simple mode:** type one prompt, "Describe the song you want to generate". A chat model writes the lyrics, a music description, a tempo and a key, and ACE makes the song.
- **Custom mode:** you fill in these fields:
  - **Prompt:** "Describe the music style, genre, mood, and instruments", up to 1,000 characters. Required.
  - **Lyrics:** optional. Use section markers like `[Verse]`, `[Chorus]` and `[Bridge]`.
  - **BPM:** 40 to 200, 120 by default.
  - **Key:** **Auto** (the default) picks one that fits, or choose a key yourself.
  - **Instrumental Weight** and **Vocal Weight:** each from 0 to 1, 0.5 by default.
- **Duration (seconds):** 1 to 190.
- **Cover image** (every engine offers this for music): tick **Generate cover image** ("Auto-generate an album cover using AI") and the generator also makes cover art from your description. Or upload a square (1:1) **Cover image** of your own (the upload box hides while the checkbox is ticked). The cover is an extra step, so it adds to the price.
- **Advanced:** Seed, plus CFG Scale and Steps in Custom mode. (MiniMax Music 3 has a Seed in Advanced too.) In Custom mode the generator holds CFG and steps at the right values for the version you picked (CFG 1 and 8 steps on Turbo versions, CFG 4 and 50 steps on Base and SFT versions), so changing them does nothing there.

## MiniMax Music 3 {#minimax-music-3}

MiniMax Music 3 makes longer songs, from 30 seconds up to 5 minutes. It has one version, v3.0.

- **Simple mode:** one prompt, and a chat model drafts the music description and lyrics.
- **Custom mode:** a **Prompt** that describes the music (up to 2,000 characters) and **Lyrics**. Unlike ACE, MiniMax Music 3 needs both in Custom mode.
- **Maximum duration (seconds):** a slider from 30 to 300 in steps of 10. The model picks the length, up to this limit.

## Seed Audio {#seed-audio}

Seed Audio makes songs, voices and sound effects. It has one version, 1.5. Each kind of audio is its own workflow in the workflow selector, under **Audio**.

In all three, **Duration** is a target: the model aims for that length. You pay for what it makes, never more than the length you set.

### Songs and instrumentals: Create Music {#seed-audio-music}

- **Simple mode:** describe the song in one prompt, and the lyrics are written for you.
- **Custom mode:** a **Prompt** of up to 500 characters for the genre, mood, instruments and voice, and optional **Lyrics** of up to 2,350 characters.
- **Instrumental:** tick this for music with no vocals. The mode and lyrics fields go away, and you describe the music in one prompt.
- **Duration (seconds):** 10 to 360 in steps of 10, 60 by default.

### Spoken words: Create Voice {#create-voice}

- **Voice:** who is speaking and how, in up to 500 characters. Cover the voice, accent, emotion, pace and any background sound, for example "A warm elderly British man, speaking slowly and gently".
- **Words to speak:** the words the voice says, as you write them, up to 2,350 characters.
- **Duration (seconds):** 1 to 120, 15 by default. Give a longer text more time.

Both text fields are required.

### Sound effects: Create Sound Effect {#seed-audio-sound-effect}

Describe the sound in one prompt and set a length from 1 to 30 seconds, 5 by default. The model is asked to leave out speech and music.

## Sonilo {#sonilo}

Sonilo makes music and **sound effects** from a prompt alone, with no lyrics. Its version is V1.1. Choose what to make with the **Generate** switch:

- **Music:** 5 to 360 seconds, in steps of 5, 60 by default.
- **Sound effect:** 0.5 to 180 seconds, in steps of 0.5, 8 by default.

Write a prompt of up to 2,000 characters. There is no Simple or Custom mode, no lyrics field and no tempo control. You set the prompt and the length, and for music you can add a [cover image](#ace-audio).

## Writing a good prompt {#writing-a-good-prompt}

- **Name the genre and the feel first.** "Warm neo-soul with Rhodes chords and brushed drums" tells the engine more than "a nice song".
- **List instruments and mood.** In Custom mode, the Prompt field is for this and the lyrics have their own field.
- **Mark the structure in lyrics.** Put `[Verse]`, `[Chorus]` and `[Bridge]` on their own lines.
- **For a sound effect, describe the source and the space.** "A wooden door creaks open in a stone hallway" gives more to work from than "door sound".
- **Match the length to the lyrics.** A 30 second track may not fit three verses and two choruses. If the lyrics are long, give the engine more seconds.

## A worked example: a short song in Custom mode {#worked-example}

Goal: a 60 second acoustic song about leaving a small town.

1. Open the generator from **Create** and choose **Create Music**. Keep **ACE Audio** and the default **XL Turbo** version.
2. Switch the **Mode** to **Custom**.
3. In **Prompt**, type: *Warm acoustic folk, fingerpicked guitar, soft brushed drums, gentle male vocal, nostalgic and hopeful.*
4. In **Lyrics**, write a short structure, for example:

   ```text
   [Verse]
   The station light is flickering
   My bag is by the door
   [Chorus]
   Take me home on the last bus
   Past the hills I used to know
   ```

5. Set **BPM** to 90 and **Duration** to 60. Leave **Instrumental Weight** and **Vocal Weight** at 0.5.
6. Check the cost button. The table above suggests about 16 Buzz for 60 seconds. Turning on **Generate cover image** adds a step, and the button will show it.
7. Generate. If the balance of voice and instruments is off, adjust **Instrumental Weight** or **Vocal Weight** and run again.

To compare engines, run the same description and lyrics on MiniMax Music 3 (the lyrics are required there) and Seed Audio and listen to the three side by side.

### A second example: a sound effect {#sound-effect-example}

1. Choose **Create Music** and pick **Sonilo**.
2. Set **Generate** to **Sound effect**.
3. Write the prompt: *A wooden door creaks open in a stone hallway, then footsteps echo away.*
4. Set the length to 8 seconds (the default). The cost button should show about 19 Buzz.
5. Generate. If the sound is too short or too long for your scene, change the length and run again.

## Share your song on the Music page {#music-page}

The [Music page](https://civitai.com/music) is where songs on Civitai live. Open it from **Music** in the site's top navigation, after Models, Images and Videos.

### Post a song {#post-a-song}

1. Post the track from your generator queue, the same way you post an image.
2. In the post editor, pick a **Genre** for each song. Civitai listens to the track, suggests genres and fills in the first; you can switch to another suggestion. You can't publish until every song has one, and the editor says so: "Pick a genre for every song to publish".
3. Optionally, add a cover with **Add cover** (from your generated images or your device), add tags with **+ Tag**, and turn **Allow remixes** on or off.
4. Publish. Your song shows on the Music page once it has passed review, and on the **Music** tab of your profile.

If you wrote lyrics in the generator, they're saved with the song and timed to it after you post. A song with no lyrics of its own gets lyrics from what is sung, once the song is checked.

### What's on the Music page {#whats-on-the-music-page}

- **Featured:** songs picked by Civitai, with a play button.
- **Recently played:** the songs you played most recently in this browser.
- **Rising this week:** the songs with the most plays over the last seven days.
- **Genre chips and All music:** every song, with the usual sort, period and Filters. Pick a genre chip to see only that genre. Switch between cards and a list with the button beside the sort.
- **Search:** type in the search box at the top of the site and choose **Songs** to search by title, creator or genre.

Signed in, the gear in the menu bar has **Customize this page**, where you can hide Featured, Recently played or Rising this week.

### Listening {#listening}

- Press play on any song to start the player at the bottom of the screen. The songs after it in the list play next, under **Up next**.
- Open a song to see its page. If it has lyrics, the current line lights up as the song plays, and you can click a line to jump there.
- On a phone, tap the player to open the full-screen view with the lyrics, the waveform and **Up next**.

### Comments at a time in the song {#timed-comments}

While the song is playing in the player, its comment box shows **at m:ss**, the time you've reached. Post with it on and your comment is pinned to that moment. Turn it off for a regular comment. Timed comments show as avatars on the player's waveform and pop up as the song reaches them. On a computer, the comments button on the player hides them. On a phone they show in the full-screen view.

### Liked Songs and playlists {#playlists}

- The heart on the player saves a song to **Liked Songs**, which you'll find in your user menu.
- **Save to playlist** in a song's ⋯ menu adds it to a playlist. A playlist holds songs only. Use **New playlist** in the same dialog to start one.

## Train your own audio LoRA {#train-your-own}

**Training Studio** can train a LoRA on ACE-Step, so you can teach a model a genre, a sound or a style from your own tracks. Audio training is open to everyone. The full tour of the Studio, including payment and results, is in [Civitai's Guide to Training Studio](/civitais-guide-to-training-studio/). This section covers what is specific to audio.

1. Open [civitai.com/training-studio](https://civitai.com/training-studio). You need to be signed in, and training costs Buzz. In the media picker choose **Audio**.
2. Choose a type. For audio the types are **Style** and **Concept**. (Character is for images and video, and Effect is for video.)
3. Choose the **ACE-Step** card (the recommended audio card), then a version: **1.5 (3.5B)** (the default), **XL Base (4B)** or **XL SFT (4B)**. The app describes ACE-Step as the way to "teach it a genre or an artist's sound from a few tracks".
4. Add audio files. The Studio accepts **MP3, WAV, FLAC, OGG and M4A**. Each tile has a player so you can hear a clip while you label it.
5. Label every clip. You can't continue until every clip has a label. Audio models use **captions**: a text description of the sound. When Auto-label is available it can write these for you; otherwise write each caption by hand (or include matching `.txt` files). The Studio guide explains [Auto-label](/civitais-guide-to-training-studio/#auto-label).
6. The Studio recommends at least **15 clips** for a Style or Concept LoRA. This is a recommendation, not a hard stop. "A few tracks" is the Studio's own wording, and the Data step warns below 15 clips.
7. Review the settings and start. For audio, the samples are audio clips, so write sample prompts as music descriptions in the style you trained, not as images. The Studio guide covers [sample prompts](/civitais-guide-to-training-studio/#sample-prompts), the [trigger word](/civitais-guide-to-training-studio/#trigger-word) and the [price quote](/civitais-guide-to-training-studio/#price-and-start). The Studio shows a price quote for your exact settings before you start. A run that fails is refunded automatically.

Audio runs default to 5 epochs. When the run finishes, you can listen to the sample from each epoch, then **download** or **publish** the one you like. The Create Music form has no LoRA picker, and the run page may show a **Generate** button on each epoch. That button is for the general generator, so do not expect it to load the LoRA in Create Music. Today, download or publish the result. Generating from unpublished results can also require a membership. See the Studio guide for how epochs, samples and publishing work.

## Troubleshooting {#troubleshooting}

- **Generate shows a message that a field is required.** Every engine needs a prompt. In Custom mode, MiniMax Music 3 also needs Lyrics. Create Voice needs both the Voice description and the Words to speak.
- **My CFG and Steps changes did nothing.** On ACE in Custom mode the generator keeps them at the values for the version you picked. Switch versions to change the behavior.
- **The track isn't the length I set.** The MiniMax Music 3 length is a maximum, and the Seed Audio length is a target, so neither is exact. Each engine also has its own range, so a number that works on ACE is clamped to MiniMax Music 3's range of 30 to 300 seconds.
- **The cost is higher than the table.** Simple mode runs an extra drafting step, and a generated cover is an extra step.
- **A training clip won't continue.** Every clip needs a label. Write one, or use Auto-label when it's available, then continue.
- **My training run failed.** A failed run is refunded automatically. See the Studio guide's troubleshooting.
- **I wanted a spoken voice.** Use [Create Voice](#create-voice). Some video engines can also generate sound with a clip; see the [video engines guide](/video-engines-on-civitai-in-2026/).

## I need more help! {#i-need-more-help}

If your audio problem isn't solved here, write to our Support Team at [support@civitai.com](mailto:support@civitai.com). Say which engine and which mode you used.
