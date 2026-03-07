## What is *Cut the Rope: DX*?

*Cut the Rope: DX* (Decompiled Extra) is a fan-made enhancement of the PC version of Cut the Rope, originally developed by ZeptoLab. This project aims to improve the original game's codebase, add new features, and enhance the overall gaming experience.

This project is part of the *[Cut the Rope Home](https://ctrhome.github.io/)* fan initiative and is led by @yell0wsuit.

> [!note]
> This project is not, and will never be affiliated with or endorsed by ZeptoLab. All rights to the original game and its assets belong to ZeptoLab.

## Where can I get it?

Download the latest release from the [Releases page](https://github.com/yell0wsuit/cuttherope-dx/releases).

The **only official distribution sources** for *Cut the Rope: DX* are:

- :point_right: <https://github.com/yell0wsuit/cuttherope-dx>
- :point_right: <https://ctrhome.github.io/>

We **do not** provide mirrors or alternative download links. Please be cautious of other sources claiming to distribute *DX*.

## How do I install it?

Download the latest release, extract the archive, then double-click on `CutTheRope-DX` to start the game.

If you need help extracting the .7z file, you can install 7-Zip from https://www.7-zip.org/.

## Which operating systems are supported?

The following operating systems are officially supported:

- Windows 10 and later
- macOS 15+ (Sonoma)
- The latest version of major Linux distributions

There have been reports of *Cut the Rope: DX* running on older operating systems (for example, Windows 7). However, these are not officially supported, and we do not guarantee a smooth experience on older OS versions.

## I found a bug. How do I report it?

You can report bugs by:

- Posting in the *Cut the Rope Home* [Discord server](https://discord.gg/2Qq5742SaP), or
- Opening an issue on [GitHub](https://github.com/yell0wsuit/cuttherope-dx/issues)

Please include:

- Clear steps to reproduce the issue
- Screenshots or video footage
- Sample level data

Reports without sufficient detail may be difficult to investigate.

## Can I contribute to the project?

Yes! Contributions are welcome, especially from those with C# experience. Please read the [CONTRIBUTING.md](https://github.com/yell0wsuit/cuttherope-dx/blob/main/CONTRIBUTING.md) before getting started.

## Can I open a PR to add custom Om Nom animations, candies, ropes, or other assets to *DX*?

No. Custom or user-generated assets are out of scope for *Cut the Rope: DX*. For experimentation with custom content, please fork the project and make your own modifications.

## Will you add more languages like in *H5DX* or mobile versions?

Yes, additional languages are planned, but this is not a current priority.

New languages depend on community interest and support. Any new translation must be fully completed, tested, and properly proofread.

## Will you add custom key mappings, event toggles, or similar options?

Yes. A dedicated settings page is planned, but this feature is not a current priority.

## Will the game include a video section?

Possibly. If YouTube embeds can be integrated cleanly, we may consider it. However, this is not part of the current roadmap.

## Will I be able to switch between *Cut the Rope* and *Cut the Rope: Experiments*?

We plan to add a "nested box" system that allows both games to be played as packs. Work has not started on this feature yet.

## Can you add a custom level manager for testing levels?

Yes, this is a planned idea, but it is not currently on the roadmap.

## Q&A for rope and candy same X position

### Why setting rope and candy at the same X position make physics wonky?

When they line up vertically, the rope starts as a perfectly straight vertical line. The physics engine has trouble figuring out which way the rope should swing—left or right—so it picks an arbitrary diagonal direction, conflicting with game's gravity and other physics.
The solution is ***don't place the rope hook directly above or below the candy*** (same X position).

### Can it be fixed in the game code?

Technically yes, but it's a tradeoff. The engine could use smarter fallbacks, but that adds complexity for an edge case that's trivially avoided by offsetting the X position a few pixels. It's what 1_1.xml literally does.

```
<candy x="158" ... />
<grab x="159" ... />
```

## About other CTR games in DX

### Will _Time Travel_ content be included in DX?

Well yes and no. Yes, if you’re referring to the *Burger King* web version, where the only mechanics are two candies and two Om Noms.
No, if you’re referring to the mobile/Famobi version. That version is not decompilable to begin with.

### I see that decompiled iOS code for _Time Travel_ might help...?

Not really. _Time Travel_ uses a completely different animation system. Instead of the classic sprite-swap approach used in DX, it relies on Flash-style animations.

There have been attempts to make Flash animation coordinates work with DX, but they have not gone well so far. Without a proper implementation of the Flash animation system, bringing _Time Travel_ content into DX remains out of the question.

### What about _Cut the Rope: Magic_ and _Cut the Rope 2_ in DX?

Don't even think about it. These games are fundamentally different from the original Cut the Rope, and they are not decompilable. Even if decompilation were possible, they would belong in entirely separate packages, not DX.

### How come Cheese, Pillow, and Mechanical Boxes can be ported, but Time Travel can’t?

Because those boxes originate from the Famobi version and are written in JavaScript, which is at least readable.
More importantly, the Famobi version closely resembles the original Internet Explorer web version, allowing us to map similarities and locate the relevant code paths for Cheese, Pillow, and Mechanical Boxes.

Time Travel, however, does not exist in JavaScript form. Porting it would require reverse-engineering the entire codebase from scratch. With limited contributors and resources, understanding and re-implementing the Time Travel code is realistically near-impossible.

## Are there any plans to add Superpowers and Magnet power-ups in *Cut the Rope: DX*?

No. These features are designed to be unlocked through real-money purchases or ads, while *Cut the Rope: DX* is a strictly **non-profit project**. Including paid power-ups could put the project at risk of being viewed as commercial competition, which may invite legal action from ZeptoLab. Additionally, power-ups fundamentally change the gameplay and reduce the original challenge and fun. For these reasons, power-ups ***will never be added*** to DX.

## What is the estimated time of arrival (ETA) for this feature/fix? I can’t wait for it to be merged!

We generally avoid giving ETAs for specific features or bug fixes, as it can feel like setting a deadline that we must meet. This project is developed by volunteers in their spare time, so we ask for your patience.

If you would like to try a new feature or fix before it is merged into the main branch, we have also written a guide on how to build the game yourself:
https://github.com/yell0wsuit/cuttherope-dx/wiki/How-to-compile-the-game-from-source