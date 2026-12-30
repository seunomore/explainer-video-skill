# Explainer Video Skill

**Teach Claude to make animated explainers people keep watching.**

![A coffee shop, a falling coin, a town with a tunnel under it, fraud blocks falling and card fees piling up, all drawn in code](assets/preview.gif)

AI can draw an animation. The hard part is everything around it: a hook that holds, a pace that isn't tiring, and music that doesn't bury the voice. This skill gives [Claude Code](https://claude.com/claude-code) working numbers for all three, taken from remaking one real 4-minute episode until it was right.

The clip above is from that episode. It is drawn entirely in code, with free tools and a free voice.

## What it does

| You say | What the skill makes Claude do |
|---|---|
| "Write a hook for my video" | Opens on a contradiction in 5 seconds and has 2 or 3 open questions by 15 |
| "It feels too busy" | Drops camera shake and extra close-ups, keeps about 4 seconds per shot |
| "It feels slow" | Fixes the energy in the music first, before touching the voice |
| "The music covers the voice" | Measures voice, effects and music against each other, then rebalances them |
| "The voice sounds robotic" | Records whole paragraphs, several takes, and keeps the clearest one |
| "Is it ready to upload?" | Checks labels, speech, loudness, frozen frames, subtitles and sources |

## The mix fix

Our first full mix had normal loudness, and still nobody could hear the voice properly. Overall loudness hides this problem. Comparing the parts shows it:

| | Before | After |
|---|---|---|
| Voice over music, while speaking | 2 dB | **19 dB** |
| Sound effects compared with music | 8 dB under | **14 dB over** |

The Python function that does this is inside [SKILL.md](SKILL.md). It needs only NumPy and SciPy, so you can use it without Claude too.

## Install

macOS, Linux or Git Bash:

```bash
git clone https://github.com/seunomore/explainer-video-skill ~/.claude/skills/explainer-video-skill
```

Windows PowerShell:

```powershell
git clone https://github.com/seunomore/explainer-video-skill "$HOME\.claude\skills\explainer-video-skill"
```

Start a new Claude Code session and ask for something like:

> Make a 60-second animated explainer about why airplane windows are round.

## What's inside

- **Script:** hook, open questions, length, and how to handle numbers and sources
- **Voice:** a free local voice, exact speed settings, and how to pick the best take
- **Picture:** shot length, cuts, camera rules, labels and big words
- **Sound:** tempo, where to stop the music, and the balance function
- **Final check:** what to test in the finished file before you upload

## Good to know

- This is a set of rules and settings, not a video generator. Claude writes the animation code for each video.
- The numbers come from one episode and one creator's feedback, not from a study. Treat them as a strong starting point.
- The recommended voice model, Supertonic 2, is under OpenRAIL-M. Read its terms before you monetize a video.

## Credits

The preview uses drawing code from [Lemo-Opuscar](https://github.com/lemomo-ai/lemo-opuscar) (MIT) and the Jost font (SIL OFL 1.1).

## License

[MIT](LICENSE). If the skill helps your video, a star helps other creators find it.
