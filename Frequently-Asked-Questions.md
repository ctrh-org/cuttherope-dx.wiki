## What is _Cut the Rope: DX_?

_Cut the Rope: DX_ means _Decompiled Extra_. It is a fan-made enhancement of the original PC version of _Cut the Rope_.

ZeptoLab developed the original game. The _DX_ project improves the original code, adds features, and improves the game experience.

The project is part of the _[Cut the Rope Home](https://ctrhome.github.io/)_ fan project. @yell0wsuit leads the project.

> [!NOTE]
> ZeptoLab does not sponsor, approve, or support this project.
>
> ZeptoLab owns all rights to the original game and its assets.

## Where can I download the game?

Download the latest version from the [Releases page](https://github.com/yell0wsuit/cuttherope-dx/releases).

The following websites are the only official download sources:

- :point_right: https://github.com/yell0wsuit/cuttherope-dx
- :point_right: https://ctrhome.github.io/

We do not provide download mirrors or alternative download links.

Other websites can distribute modified or unsafe files. Download the game only from an official source.

## How do I install the game?

1. Download the latest release.
2. Extract the archive.
3. Double-click `CutTheRope-DX` to start the game.

If your computer cannot extract the `.7z` file, install 7-Zip from https://www.7-zip.org/.

## Which operating systems are supported?

_Cut the Rope: DX_ officially supports these operating systems:

- Windows 10 and later versions
- macOS 15 Sequoia and later versions on Apple silicon
- Current versions of major Linux distributions, such as Ubuntu and Linux Mint

We do not support older operating systems.

The game supports only 64-bit operating systems. The build tools cannot create 32-bit versions.

Use a 64-bit operating system. Most software vendors no longer support 32-bit platforms.

## How do I report a bug?

Report a bug through one of these services:

- Post a report in the _Cut the Rope Home_ [Discord server](https://discord.gg/2Qq5742SaP).
- Open an issue on [GitHub](https://github.com/yell0wsuit/cuttherope-dx/issues).

Include the following information:

- Clear steps that reproduce the problem
- Screenshots or a video
- Sample level data, when applicable

Provide enough information for the developers to reproduce the problem. The developers cannot investigate an incomplete report.

## Can I contribute to the project?

Yes. We welcome contributions, especially from developers with C# experience.

Before you contribute, read the [CONTRIBUTING.md](https://github.com/yell0wsuit/cuttherope-dx/blob/main/CONTRIBUTING.md) file.

## Can I submit custom animations, candy, ropes, or other assets?

No. _Cut the Rope: DX_ does not accept custom or user-created assets.

To experiment with custom assets, create a fork of the project. Add your changes to that fork.

## Can I submit custom game mechanics?

No. _Cut the Rope: DX_ preserves official _Cut the Rope_ content and gameplay.

The project does not accept custom or unofficial game mechanics. Decisions about unofficial mechanics can become subjective and difficult to maintain.

To create custom mechanics, create a fork of the project. Add your mechanics to that fork.

## Can I add or update a translation?

Yes. [PR #188](https://github.com/yell0wsuit/cuttherope-dx/pull/188) added official languages from the mobile versions of _Cut the Rope_.

Some languages can have missing _DX_-specific text. Other languages can require corrections.

Submit translation changes through Crowdin:

https://crowdin.com/project/cuttherope-dx/

Before we include a translation, volunteers must complete these tasks:

1. Translate all required text.
2. Test the translation in the game.
3. Check the translation for language errors.
4. Correct all identified errors.

## Will you add custom key controls, event controls, or similar settings?

Yes. We plan to add a separate settings page.

This feature is not a current development priority.

## Will the game include a video section?

We might add a video section if the game can display YouTube videos correctly.

This feature is not a current development priority.

## Will players be able to switch between _Cut the Rope_ and _Cut the Rope: Experiments_?

We plan to create a nested-box system. This system will provide both games as separate level packs.

This feature is not a current development priority.

## Will you add a custom level manager?

We plan to add a custom level manager for level testing.

This feature is not a current development priority.

In the meantime, use [Cut the Rope DX: Level Editor](https://github.com/yell0wsuit/ctrdx-editor) to test levels.

## Rope and candy alignment

### Why does the physics behave incorrectly when the rope and candy have the same X-coordinate?

When the objects have the same X-coordinate, the rope starts as a straight vertical line.

The physics engine cannot determine whether the rope should move left or right. It selects one diagonal direction.

This direction can conflict with gravity and other physics calculations.

Therefore, do not place the rope hook directly above or below the candy. Move one object a few pixels horizontally.

### Can the game code correct this behavior?

Yes, but the correction would add complexity for a situation that level designers can easily avoid.

The game could select a predefined direction when the rope is vertical. However, the selected direction could produce unexpected movement.

Offset the X-coordinate by at least one pixel. The original `1_1.xml` level uses this method:

```xml
<candy x="158" ... />
<grab x="159" ... />
```

## Content from other _Cut the Rope_ games

### Will _Cut the Rope: Time Travel_ content be included?

Yes. [PR #233](https://github.com/yell0wsuit/cuttherope-dx/pull/233) added support for two or more candies.

This support permits levels with two Om Noms and two candies.

The PC physics mode uses physics from the web version of _Cut the Rope: Time Travel_. The mobile physics mode uses the mobile version.

We plan to add more objects from the mobile version of _Time Travel_.

### Will you add _Cut the Rope 2_ or _Cut the Rope: Magic_ content?

No. These games use systems that differ substantially from the original _Cut the Rope_.

_Cut the Rope: DX_ extends the custom physics engine from the original game. _Cut the Rope 2_ uses the [Box2D](https://box2d.org/) physics engine.

The two engines calculate ropes, gravity, candy movement, and collisions differently. Their physics systems cannot share code directly.

A faithful implementation would require developers to recreate most gameplay and physics systems. This work would create a separate game instead of an extension.

_Cut the Rope: Magic_ also uses different gameplay systems and project structures. Therefore, the project will not add either game.

<details>
<summary><strong>Detailed explanation</strong></summary>

A physics engine calculates rope movement, candy movement, gravity, and collisions.

ZeptoLab created a small custom physics engine for the original _Cut the Rope_. The developers designed it specifically for that game.

_Cut the Rope: DX_ extends this custom engine.

_Cut the Rope 2_ uses Box2D, which is a separate general-purpose physics engine. Box2D performs physics calculations differently from the original engine.

Developers cannot copy the physics systems from _Cut the Rope 2_ into _DX_. They would need to recreate most of the game.

Some _DX_ effects resemble effects from _Cut the Rope 2_. These effects are visual only and do not change gameplay.

The same limitations apply to _Cut the Rope: Magic_.

</details>

## Will you add the Superpowers and Magnet power-ups?

No. ZeptoLab designed these power-ups for access through ads or purchases.

_Cut the Rope: DX_ is a non-profit project. Similar paid features could create legal concerns about competition with ZeptoLab products.

The power-ups would also change the original game balance and reduce the intended challenge.

For these reasons, the project will not add the Superpowers or Magnet power-ups.

## When will you complete a feature or correction?

We do not usually provide estimated completion dates for individual features or corrections.

The project depends on volunteers who contribute during their available time. An estimated date can create an obligation that volunteers cannot meet.

To test an unfinished feature or correction, compile the relevant development version.

Use this guide:

https://github.com/yell0wsuit/cuttherope-dx/wiki/How-to-compile-the-game-from-source

## Will you release _Cut the Rope: DX_ on Android or iOS?

No. _Cut the Rope: DX_ enhances the original PC version and remains a PC-focused project.

The project does not replace ZeptoLab mobile games.

A mobile release could compete directly with official ZeptoLab products. This competition could create legal risks for the project.

For these reasons, the project will not release _Cut the Rope: DX_ on Android or iOS.