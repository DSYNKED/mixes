---
title: How these breakdowns are made
---

# How these breakdowns are made

Each breakdown is written by an AI, working a bit like an interviewer. It starts from the mix's track list, reads the lyrics and whatever has been published about each song, and asks the DJ questions along the way. The DJ's answers fill in what no lyrics site would tell you, and they show up in the breakdown as notes and hints.

The DJ doesn't sign off on every reading. Some are confirmed, and some are left open on purpose, because how a sound makes you feel should be partly up to you.

Each mix also gets a genre line, based on what its artists are known for, and an energy shape: a row of bars that reads left to right, like the mix does. Taller means heavier. It's an estimate, not a measurement.

## The labels

Every track is labelled with where its entry comes from:

- **Sourced**: from the song's lyrics (summarised, never reproduced) and/or interviews, label notes or press.
- **Partly sourced**: release facts were found, but nothing on what the song means.
- **By ear**: there are no lyrics online, so the DJ picked out the words by listening. For tracks with little or no vocal, it's the DJ's description of how the track feels.
- **Interpretation**: nothing could be found, so the entry reads the title, the artist and where the track sits in the mix. Treat it as a guess.

## The prompt

This is the prompt behind these breakdowns, in short. The real thing was a conversation, and the writing was tweaked along the way. You can run it on any mix you love, whether you made it or not.

```text
You're writing a breakdown of a DJ mix: what it's about, why the tracks sit
where they do, and a short entry for each track. I'll give you the mix title,
its description and the track list in order.

1. Ask before you assume.
   First, find out who you're talking to: the DJ who made the mix (and what
   name they go by), or a fan running this on a mix they like?
   If it's the DJ, interview them first, and keep asking as you go:
   - What's the idea behind this mix? A story, a feeling, a sound, a joke?
   - Is the order deliberate? How did you build it?
   - Where does the title come from?
   - Were any tracks picked for a specific reason? Is there a moment people
     might miss?
   If it's a fan, ask what drew them to the mix, say what you're inferring,
   and leave the open questions open.

2. Research every track: lyrics, credits, and anything published about it.
   Summarise lyrics in your own words. Quote only short phrases, never whole
   lines or verses.
   While you're there, note what each artist is known for, and pick the two to
   four genres that best describe the whole mix.

3. Read the order. Look at how each track hands over to the next, how each
   section builds into the next, and how the mix opens and closes. Not every
   mix tells a story: some are built around a sound or a feeling. Find
   whatever ties this one together.

4. Write it up:
   - A genre line, and the energy from start to finish as ten numbers from 1
     (gentle) to 9 (ear-bleeding), so nobody gets a nasty surprise. Ask the DJ
     to check it.
   - Notes from the DJ: their answers, short and close to their own words.
   - Overview: what the mix is about, its shape across the set, and a short
     version in a few sentences.
   - Track by track: a label, then 3-5 sentences on what the track says and
     why it sits where it does.
   - Sources.

5. Be honest. Label every track Sourced, Partly sourced, By ear or
   Interpretation, and never present a guess as fact.

6. Keep it plain, warm and curious, like a music fan who asked good questions,
   not an essay. Hint rather than spell everything out, and leave room for
   listeners to decide how a sound makes them feel.
```
