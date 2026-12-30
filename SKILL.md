---
name: explainer-video-skill
description: Pacing, hook, voice, motion and sound-mix rules for animated explainer videos made with code and free tools (YouTube videos, Shorts, "how it works" animations). Use it whenever planning, scripting, animating, mixing or fixing an explainer or faceless educational video, and whenever someone says a video feels too busy, too calm, too slow, boring or robotic, that people will click away, or that the background music covers the voice or the UI sounds.
---

# Explainer video skill

These settings come from remaking one real 4-minute episode until its creator approved it. Start from them instead of exploring from zero. When feedback comes, change one thing at a time, so that you know what fixed it.

## How we got here

| Version | Feedback | What it taught |
|---|---|---|
| V1 | Easy to click away, voice not natural | A slow start loses people; open with a question that is not answered yet |
| V2 | Too busy: camera moves and close-ups | Keep the driving music, drop the shake, the constant zooms and the extra close-ups |
| V3 | Too calm, voice "lazy" | The voice was unchanged; the slower music made it feel slow. Fix the energy in the music before touching the voice |
| V4 | Right middle, voice about 10% slow | Middle ground on motion, V2's music |
| V5 | "Perfect" | V4 with voice, picture and music all 10% faster |
| Full episode, first mix | Music too loud, covers voice and UI sounds | Never judge the mix by its overall loudness. Measure voice, music and effects against each other |

## Voice

- Supertonic 2 (through sherpa-onnx), speaker 8, speed 1.1, 20 steps, language en.
- Then 10% faster at the same pitch: `ffmpeg -af rubberband=tempo=1.1:formant=preserved:pitchq=quality`.
- Generate a whole paragraph in one go so that it flows. Make 3 or more takes, check each with speech recognition, and keep the best match.
- Write numbers as words. Short sentences, plain American English, contractions, questions the viewer would ask.
- Model weights are under OpenRAIL-M. Tell the user to check the terms before monetising, and suggest an "AI-generated voice" note in the description.

## Script

- First 5 seconds: a surprising fact plus its contradiction (the coffee cost $4, the shop got $0).
- By 15 seconds: 2 or 3 open questions, then one thing to follow through the whole video ("let's follow your four dollars").
- Answer the questions one at a time and keep one open until late. End on the question of the next episode.
- About 4 to 4.5 minutes. Cut hard: the example episode went from 5:23 to 4:21.
- Look up every number. Put the source on screen and in the description, and say "by one count" when sources disagree.

## Picture

- Isometric, flat three-tone shapes, soft light background. Dark navy sets for "inside the machine" and night. Orange is only for the thing the viewer follows.
- Shots of about 4 seconds on average, joined by hard cuts. Each shot starts about 6% closer and settles within 0.35 s. No fades between scenes.
- Moves are brisk and then rest. One move per shot at most. No camera shake. A close-up only when a detail matters.
- Something reacts on the important word: take times from the word timings, not from guesses.
- Big words, 1 to 4 of them, only at key moments (COPIED, WHO SAYS YES?, APPROVED, LATER). They pop in over 0.16 s and stay about a second.
- Labels: large, on a small solid card, fully inside the frame, not over a face or another label, readable on a phone.
- Light motion blur and a soft vignette. No empty shot longer than about 2 seconds: add a word or a movement.

## Music and sound effects

- Music: plucked kalimba, round bass, soft pads, light ticks. Eighth notes every 0.227 s (132 BPM). A tense pulse under questions, the full groove while following the story, a softer part for reflection.
- Stop the music for 0.4 to 0.7 s just before a big word, with a short riser into it.
- A small sound for every visible action: pop, click, slide, ding, a swish at each cut, a low boom on the biggest moments.

### Balance: voice first, then effects, then music

| Compared parts | Target | The mix that failed |
|---|---|---|
| Voice over music, while speaking | 18 to 20 dB | 2 dB |
| Voice over music, in pauses | 11 to 13 dB | not measured |
| Effects over music, while they sound | 12 dB or more | 8 dB under it |
| Voice over effects | about 7 dB | 10 dB |

Keep voice, music and effects as separate stereo stems and run this on them:

```python
import numpy as np
from scipy.signal import butter, sosfiltfilt
from scipy.ndimage import maximum_filter1d, uniform_filter1d

def balance(v, m, f, SR):  # voice, music, effects: float arrays of shape (samples, 2)
    env = lambda x, w: np.sqrt(np.maximum(uniform_filter1d((x**2).mean(1), int(w*SR)), 1e-12))
    rms = lambda x, k: np.sqrt((x[k]**2).mean())
    db = lambda x: 20*np.log10(x)
    slow = lambda k, w: uniform_filter1d(uniform_filter1d(k.astype(float), int(w*SR)), int(w*SR))
    loud = lambda x: (lambda e: e > .25*np.percentile(e[e > 1e-3], 90))(env(x, .05))
    ev = env(v, .05); speaking = maximum_filter1d(ev, int(.35*SR)) > .03; V = rms(v, ev > .03); on = loud(f)
    # leave 1-5 kHz free for consonants and clicks
    m = m - .45*sosfiltfilt(butter(2, [1000, 5000], 'band', fs=SR, output='sos'), m, axis=0)
    # music: 11 dB under the voice in pauses, 18 dB under it while speaking, and a small dip for each effect
    duck = slow(speaking, .18)
    m = m*(V*10**(-11/20)/rms(m, ~speaking)*(1-duck) + V*10**(-18/20)/rms(m, speaking)*duck)[:, None]
    m = m*(1 - .4*slow(maximum_filter1d(on.astype(float), int(.12*SR)) > 0, .05))[:, None]
    f = f*(V*10**(-7/20)/rms(f, on)); on = loud(f)
    print('voice over music %.1f, in pauses %.1f, effects over music %.1f, voice over effects %.1f dB' % (
        db(V/rms(m, speaking)), db(V/rms(m, ~speaking)), db(rms(f, on)/rms(m, on)), db(V/rms(f, on))))
    return v + m + f
```

Check these numbers for every scene, not only for the whole film.

Then bring the film to -14 LUFS with one fixed gain and a peak limiter (`volume=…dB,aresample=192000,alimiter=limit=0.82:attack=3:release=60:level=false,aresample=48000`), true peak under -1 dBFS. Avoid `loudnorm` here: it can switch to a moving gain, which lifts the music in every pause.

If the user wants less music, lower both music targets by 3 dB. If the video now feels too calm, raise only the pauses by 2 dB.

## Before delivering

1. Watch frame sheets of the finished file, about one frame per second: cut-off labels, overlaps, empty shots.
2. Run speech recognition on the final mix, line by line. If a line can't be understood there, the mix or the take is wrong.
3. Check loudness, peak, decoding errors, black or frozen frames, and that picture and sound have the same length.
4. Deliver the video, subtitles (.srt), chapters and a backup of the project. Give the source links.
5. Say plainly that the sound was measured, not heard, and ask the user to listen once on a phone and once on headphones.
