# The story of Skald

*[Lire en français](HISTOIRE.md)*

Among the Vikings, the skald was the poet who told the fights once the battle was over. This application does the same with your Brawlhalla replays.

Here is how we got here: what worked, what went wrong, and everyone we owe something to.

## 1. Where it started: a replay is not a video

A replay file holds no picture. It only keeps the keys each player pressed, and when.

It is a music score, not a recording. To hear it you need an orchestra, and the only orchestra was the game itself.

At the end of October 2026 we asked a simple question: what if we built our own? The first estimate said "6 to 18 months of work". The research started in public, in [My biggest work](https://github.com/ArachnoMLK/My-biggest-work), with regular news on Discord.

## 2. Rebuilding the game rule by rule

Every rule had to be found: gravity, jumps, dodges, dashes, hits, knockback, falling weapons, KOs and maps.

The first steps were small. A fighter who falls and stops at the right place, on 122 maps. Then one who walks. Then one who jumps.

The trouble is that the smallest mistake shifts everything after it. A jump a hair too short, and ten seconds later both players stand somewhere else. In the first trials, one match out of 254 gave the right first KO.

## 3. The detour

To move forward, we first ran the real game, installed on the PC, behind our own interface. It worked, and that player shipped in [WaveDash](https://github.com/ArachnoMLK/WaveDash), our original application.

But it was heavy, it needed a large copy of the game, and patch 11.02 broke it: with each update, almost every name inside the game changes. We matched the 119 names we needed again, largely thanks to the public tables of Bifrost.

## 4. The turning point

That detour gave us the missing tool: a way to write down the exact state of the real game at every step, then compare it with our simulator.

Instead of guessing, we looked for the first difference, fixed the rule, and started again. The simulator went from one right match out of 254 to **1,673 matches out of 1,675** ending exactly as their file says.

We then rewrote it in Rust. A match is now computed in a few milliseconds, and Brawlhalla never starts.

## 5. An application of its own

The player lived in WaveDash, which loaded many things that are no use here. We took it out and made an application about Brawlhalla only. Its first name, "Brawlhalla Stats", was a placeholder.

| Version | What came |
|---|---|
| 1.0.0 | The player, statistics, legends, players and habits |
| 1.1.0 | Dodges "in" and "out" after a hit |
| 1.2.x | Three themes, views that add up, radar, cameras, list of exchanges |
| 1.3.x | True dodge windows, the match in curves, video export |
| 1.4.0 | The name Skald |

Versions 1.2.x and 1.3.0 were for testing and were not offered for download.

## 6. Our mistakes, and how we fixed them

- **The recovery that did not rise.** The push of some attacks is written as a range of values, and we ignored ranges. More than a thousand attacks were affected.
- **The late video.** We thought the simulator was wrong, but our reference video was half a second late. A dash followed by a jump proved it.
- **The weapon picked up by the wrong player.** It landed too early: we had forgotten the time it takes to come down from the sky.
- **Fighters that vanished.** Our first renderer exhausted the memory of the graphics card. It was rewritten in WebGL.
- **Yumiko's flames and Loki's wave.** About 2,400 drawings were missing, then some effects did not follow their path, because of angles read in the wrong unit.
- **False combos.** An attack in two parts counted as two hits. The game gives one number to all the parts of an attack, and we now use it.
- **Forgotten dodges.** One match showed 2 instead of 33. All of them now count.
- **Missing matches.** Old replays only hold a name, so an old name looked like somebody else. The application now asks "is this also you?". For one of us, this went from 5,515 to 10,230 matches.
- **The rough dodge window.** It is now worked out from the game. On 72 combos tested frame by frame, 70 are identical and 2 differ by a single frame.
- **The see-through proximity mine.** We only drew its light, without its metal shell.

## 7. What is not perfect

- The player needs a replay from patch 11.00 or later, and the files of the same version of the game.
- Some replays from the very start of 11.02 do not play: the rules changed while the version number did not.
- Some modes are not supported, such as horde.
- Not every effect has been compared with the game one by one yet.

When the result of a match differs from the one written in the replay, the application says so.

## 8. What inspired us

- **[BrawlTome](https://brawltome.app)** showed that replays can be watched outside the game. No code was taken from it.
- **Yarralytics** inspired the radar: black background, silhouettes and paths.
- **[Bifrost](https://github.com/Saorax/bifrost)** (Saorax, MIT licence): its tables of names helped us through patch 11.02.
- **[Dopamine](https://github.com/Dopamine-Apostols/Dopamine)** (MIT licence), studied during our research.
- **FezLaMala**: tests, feedback and ideas for the Calm theme.
- **[unfortunatelyalex](https://github.com/unfortunatelyalex)**: contributions to the public research.
- The members of the Valhøst Discord community, who have followed the project from the start.

## 9. The tools we used

- **Application**: [Rust](https://www.rust-lang.org), [Tauri](https://tauri.app), [Preact](https://preactjs.com), [TypeScript](https://www.typescriptlang.org), [Vite](https://vite.dev), [electron-builder](https://www.electron.build) for the installer
- **Sounds of the game**: [vgmstream](https://github.com/vgmstream/vgmstream)
- **Video export**: [Mediabunny](https://github.com/Vanilagy/mediabunny)
- **Fonts**: Londrina Solid and Schibsted Grotesk
- **Presentation video**: [Remotion](https://www.remotion.dev), [FFmpeg](https://ffmpeg.org), music made for the occasion
- **Code**: written with AI assistants, mostly Claude (Anthropic) and a little Codex (OpenAI), directed, tested and corrected by ArachnoMLK

## 10. Our rules

- No picture, sound or file of Brawlhalla in the application: it reads the ones on your PC and never changes the game.
- Nothing touches the running game, online play or the anti-cheat.
- Your replays stay with you. Since 1.5.0 you can choose to share a summary of your online matches; nothing leaves without your yes.

Unofficial project, not affiliated with Blue Mammoth Games or Ubisoft. Brawlhalla and its characters belong to their owners.
