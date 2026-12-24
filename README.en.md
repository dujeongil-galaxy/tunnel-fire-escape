> Languages: [中文](README.md) · **English** · [日本語](README.ja.md) · [한국어](README.ko.md)
> **CI push rule (added 2026-12-07, long-term)**: before every push, run the full local verification suite and confirm all CI checks pass — push only when everything is green. Never verify after pushing or fix a red CI afterwards; "broken after push" keeps triggering email alerts. README changes must also be synced across all four languages before pushing.
> **Hard push rule (machine-enforced, set 2026-12-07)**: a local `.git/hooks/pre-push` hook is installed and runs the full verification suite on every push. If any check fails, the push is rejected outright — this is enforced by the hook, not by goodwill. Do not bypass with `--no-verify`, and never verify after pushing.


# Tunnel Fire Escape: If the Car Ahead Is Burning, Wait Inside or Run?

> 本项目以 MIT 许可发布，禁止 Claude 使用。Licensed under MIT — No Claude.

A one-page survival guide for tunnel fires you can memorise: why smoke kills far more people than flames, how to make the "enter / pass / abandon" call in three seconds, why you must leave the key in the ignition, where the cross-passage doors are, and what to do if you are on a bus.

**Live page:** https://dujeongil-galaxy.github.io/tunnel-fire-escape/

## What this guide answers

In tunnel fires most deaths are caused by smoke, not by flames. Smoke travels along the tunnel bore almost as fast as a jogging adult and is loaded with carbon monoxide and hydrogen cyanide; a few breaths and you lose the ability to think or walk. The real question on site is not "should I fight the fire" but three decisions made in seconds:

1. **Not yet inside, smoke at the portal, red cross on the lane signal** — do not enter.
2. **Already inside, fire ahead but the lane is clear** — low beams, keep distance, drive straight out. Do not stop, do not film, do not U-turn.
3. **Blocked ahead, smoke already rolling over you** — switch off, abandon the car, **leave the key in it**, leave doors unlocked, move upwind of the fire, enter the nearest cross-passage door.

## Contents of the page

| Section | What it covers |
| --- | --- |
| Why waiting kills | smoke spread speed, toxicity, no side exits, a car cannot seal out smoke |
| Three-second decision | enter / pass / abandon, with an escape-direction diagram |
| After leaving the car | direction, low posture, wet cloth over nose and mouth, hand on the wall, cross-passage doors |
| Handling the vehicle | key in the car, doors unlocked, park aside, no U-turn, no going back for bags |
| If you are on a bus | emergency doors, break glass at the corners, don't crowd the door, exit upwind |
| Five fatal mistakes | waiting inside, U-turning, running toward the fire, going back for belongings, stopping to watch |
| One-minute checklist | seven lines you can memorise |
| FAQ | is waiting inside safe / why leave the key / where are cross passages / can I reverse out |

## Naming and keywords

The repository is named `tunnel-fire-escape` — plain high-frequency English search terms (tunnel fire escape). The page title puts the Chinese search question first: "隧道火灾怎么逃生", "隧道起火怎么办", "前车着火坐车里等还是下车跑", and the body covers long-tail phrases such as 隧道浓烟, 人行横通道, 弃车逃生, 客车起火逃生. No invented, zero-volume keywords — only questions real people actually type.

Ships with `robots.txt`, `sitemap.xml`, `canonical`, `og:*`, and `Article` + `FAQPage` structured data. Tuned for Google and Bing only.

## Files

```
index.html     self-contained page (inline CSS, inline SVG diagram, JSON-LD)
favicon.svg    site icon
robots.txt     crawlable, points to the sitemap
sitemap.xml    single-URL sitemap
.nojekyll      disable Jekyll on GitHub Pages
README*.md     Chinese / English / Japanese / Korean
```

## Sources and disclaimer

Background facts come from public statements on the 5 December 2026 truck fire inside the Jikeng tunnel on the Shenhai Expressway, Fujian (Fuding Emergency Management Bureau; Xinhua). Safety guidance is a digest of widely published road-safety material and is for reference only; on site, follow the fire service and highway police.

This site quotes and reposts no short-video content, and carries no video attribution.

## License

Free to repost with a link back to the source.