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
- macOS 15+ (Sequoia), Apple Silicon chip
- Current versions of major Linux distributions, such as Ubuntu and Linux Mint

Older operating systems are not officially supported and will not receive official support in the future.

The game is available only for 64-bit operating systems. 32-bit systems are not supported and will not be considered, because the tools used to build DX do not provide 32-bit targets.

We strongly recommend upgrading to a 64-bit system where possible, as 32-bit platforms have been considered obsolete for many years.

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

## Can I open a PR to add custom Om Nom animations, candies, ropes, or other assets in *DX*?

No. Custom or user-generated assets are out of scope for *Cut the Rope: DX*. For experimentation with custom content, please fork the project and make your own modifications.

## Can I open a PR to add custom mechanics in *DX*?

No. *DX*'s goal is to preserve official *Cut the Rope* content and gameplay. Custom or unofficial mechanics are out of scope.

Adding new mechanics would require coding work and agreement on what should or should not belong in *DX*, which can quickly become subjective. We recommend implementing custom mechanics in a fork instead.

## Will you add new languages, or update ones that are missing or mistranslated?

As of [PR #188](https://github.com/yell0wsuit/cuttherope-dx/pull/188), *DX* has added official languages from the mobile versions of *Cut the Rope*. However, some languages may still be missing newer *DX*-specific strings or need proofreading.

Translation updates are handled through Crowdin:

https://crowdin.com/project/cuttherope-dx/

We welcome volunteer support. Any new or updated translation must be completed, tested in-game, and properly proofread before it can be included.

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

Yes. Thanks to [PR #233](https://github.com/yell0wsuit/cuttherope-dx/pull/233), you can now have 2+ candies in DX, which makes it possible to build levels with 2 Om Noms and 2 candies.

For PC physics, we use the physics from the web version of *Cut the Rope: Time Travel*. For mobile physics, we use the mobile version.

We plan to port more objects from the mobile version of *Time Travel* soon.

### What about _Cut the Rope: Magic_ and _Cut the Rope 2_ in DX?

Don't even think about it. These games look like *Cut the Rope*, but under the hood they are fundamentally different games, and that difference is the whole problem. *Cut the Rope 2* and *Cut the Rope: Magic* use [Box2D](https://box2d.org/), a completely different physics engine from the original *Cut the Rope* engine that DX is built on. As a result, none of their physics-related systems could simply be carried over. Bringing either game to DX would require rebuilding most of its gameplay and physics from scratch—effectively creating a new version of the game.

<details>
<summary><strong>Click to see detailed reasons</strong></summary>

Every <em>Cut the Rope</em> game needs a "physics engine"—the invisible math that decides how the rope swings, how the candy falls, and how everything bumps into everything else. The original <em>Cut the Rope</em> uses a small, custom-made physics engine that ZeptoLab wrote by hand specifically for that game. DX is an expansion of that engine.

<em>Cut the Rope 2</em> threw that engine out and rebuilt the game on top of a completely different, general-purpose physics engine using [Box2D](https://box2d.org/). The ropes, the candy, gravity, collisions—none of it is calculated the same way anymore. It's a bit like two cars that look similar from the outside but one runs on electricity and the other on gasoline: you can't just unbolt the engine from one and drop it into the other. There are no shared parts to copy over.

So "porting CTR2 into DX" isn't a matter of extra effort—there is essentially nothing physics-related that can be reused. Recreating <em>Cut the Rope 2</em> properly would mean building a brand-new game from scratch, not extending DX. DX is, and will remain, the faithful expansion of the original <em>Cut the Rope</em>. The same reasoning applies to <em>Cut the Rope: Magic</em>, whose mechanics and structure are likewise built for a different game.

"But DX already has some CTR2-style finger-trace effects!" Well, hate to break it to you, but those are purely cosmetic visual trails — perfectly safe to recreate. They're not gameplay mechanics at all!
</details>

## Are there any plans to add Superpowers and Magnet power-ups in *Cut the Rope: DX*?

No. These features are designed to be unlocked through real-money purchases or ads, while *Cut the Rope: DX* is a strictly **non-profit project**. Including paid power-ups could put the project at risk of being viewed as commercial competition, which may invite legal action from ZeptoLab. Additionally, power-ups fundamentally change the gameplay and reduce the original challenge and fun. For these reasons, power-ups ***will never be added*** to DX.

## What is the estimated time of arrival (ETA) for this feature/fix? I can’t wait for it to be merged!

We generally avoid giving ETAs for specific features or bug fixes, as it can feel like setting a deadline that we must meet. This project is developed by volunteers in their spare time, so we ask for your patience.

If you would like to try a new feature or fix before it is merged into the main branch, we have also written a guide on how to build the game yourself:
https://github.com/yell0wsuit/cuttherope-dx/wiki/How-to-compile-the-game-from-source

## Are there any plans to release *Cut the Rope: DX* on Android or iOS?

No. *Cut the Rope: DX* has been created as an enhancement of the original PC version and is intended to remain a PC-focused project. **It was never meant to be a replacement for ZeptoLab's official mobile releases, and it will not become one.**

Releasing *DX* on mobile platforms could be viewed as direct competition with ZeptoLab's official mobile releases, which could create legal concerns for the project. For these reasons, *DX* will ***not*** be released on Android or iOS.