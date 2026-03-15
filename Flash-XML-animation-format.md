# Flash XML animation format

This document describes the XML animation format used for character and effect animations (Om Nom skins, sleep overlay, bubble effects, etc.). These files are parsed by `FlashXmlImporter.cs` and played back by `FlashXmlTargetAnimationBackend.cs`.

## File location

Animation XML files are stored in `content/images/animations/`. Examples:

- `om_nom_original.xml` — default Om Nom skin
- `fx_sleep.xml` — sleep Z overlay
- `fx_bubbles.xml` — pirate skin bubble effect

## XML structure

```
FlashAnimation (root)
├── @width, @height, @src
├── Image* (visual parts/layers)
│   ├── @name, @src, @quadToDraw, @anchorX, @anchorY,
│   │   @rotationCenterX, @rotationCenterY, @anchor, @parentAnchor
│   ├── Timeline* (per-part animation data, keyed by @ID)
│   │   ├── Pos      — position track
│   │   ├── Scale    — scale track
│   │   ├── Rot      — rotation track
│   │   ├── Skew     — skew track
│   │   ├── Color    — RGBA color track
│   │   └── Action   — action command track
│   └── EmptyTimelines — semicolon-separated timeline IDs with no keyframes
└── Timeline* (root-level timelines, contain only Action tracks)
    └── Action
```

## Root element: `<FlashAnimation>`

| Attribute | Type   | Description                                                 |
| --------- | ------ | ----------------------------------------------------------- |
| `width`   | float  | Stage width in pixels (typically 550)                       |
| `height`  | float  | Stage height in pixels (typically 400)                      |
| `src`     | string | Texture atlas resource name (e.g. `char_animations_smooth`) |

```xml
<FlashAnimation width="550" height="400" src="char_animations_smooth">
```

## Image element: `<Image>`

Each `<Image>` defines a visual part (body part, accessory, etc.) that is rendered as a sprite from the texture atlas.

| Attribute         | Type   | Description                                       |
| ----------------- | ------ | ------------------------------------------------- |
| `name`            | string | Identifier used as a target in cross-part actions |
| `src`             | string | Texture atlas resource name                       |
| `quadToDraw`      | int    | Initial sprite quad index from the texture atlas  |
| `anchorX`         | float  | Custom anchor X offset (normalized)               |
| `anchorY`         | float  | Custom anchor Y offset (normalized)               |
| `rotationCenterX` | float  | Rotation pivot X offset                           |
| `rotationCenterY` | float  | Rotation pivot Y offset                           |
| `anchor`          | string | Anchor mode (e.g. `CUSTOM`)                       |
| `parentAnchor`    | string | Parent anchor mode (e.g. `TOP\|LEFT`)             |

```xml
<Image name="leg_left" src="char_animations_smooth" quadToDraw="85"
       anchorX="0.359719" anchorY="2.51803"
       rotationCenterX="-9.99602" rotationCenterY="-2.57283"
       anchor="CUSTOM" parentAnchor="TOP|LEFT">
```

### `<EmptyTimelines>`

A semicolon-separated list of timeline IDs for which this part has no animation data. The engine creates a hidden timeline for each (sets the part invisible), so the part is properly hidden when those timelines play.

```xml
<EmptyTimelines>0;1;2;3;4;5;6;7;8;9;10</EmptyTimelines>
```

## Timeline element: `<Timeline>`

Timelines group keyframe tracks under a numeric ID. Each `<Image>` can have multiple `<Timeline>` elements. Root-level `<Timeline>` elements (direct children of `<FlashAnimation>`) serve as driver timelines and contain only `<Action>` tracks.

| Attribute | Type | Description         |
| --------- | ---- | ------------------- |
| `ID`      | int  | Timeline identifier |

```xml
<Timeline ID="21">
  <Pos>...</Pos>
  <Scale>...</Scale>
  <Rot>...</Rot>
  <Skew>...</Skew>
  <Color>...</Color>
  <Action>...</Action>
</Timeline>
```

## Keyframe encoding

All track data is stored as a compact string of `+`-separated tokens. Each token has the format:

```
PAYLOAD(INTERPOLATION)@TIME_OFFSET
```

- **PAYLOAD** — comma-separated values (format depends on track type)
- **INTERPOLATION** — integer code controlling how to transition to this keyframe
- **TIME_OFFSET** — float, seconds to delay _relative to the previous keyframe_ (cumulative timing)

### Payload format by track type

| Track    | Element    | Payload                        | Example             |
| -------- | ---------- | ------------------------------ | ------------------- |
| Position | `<Pos>`    | `x,y`                          | `199.7048,164.7599` |
| Scale    | `<Scale>`  | `scaleX,scaleY`                | `0.974313,1.05952`  |
| Rotation | `<Rot>`    | `angle`                        | `-1.52094`          |
| Skew     | `<Skew>`   | `skewX,skewY`                  | `-1.52292,-1.52292` |
| Color    | `<Color>`  | `R,G,B,A`                      | `1,1,1,1`           |
| Action   | `<Action>` | `command,target,param1,param2` | `AC_SDQ,self,118,0` |

### Interpolation codes

| Code | Name          | Description                                |
| ---- | ------------- | ------------------------------------------ |
| 0    | Linear        | Linear interpolation between keyframes     |
| 1    | Immediate     | Jump to value instantly (no interpolation) |
| 2    | Ease in       | Slow start, accelerating                   |
| 3    | Ease out      | Fast start, decelerating                   |
| 4    | Ease in-out   | Slow start and end                         |
| 5    | Ease mirrored | Mirrored easing curve                      |
| 6    | Hold          | Hold the previous value                    |

### Full token example

```
199.7048,164.7599(1)@0+203.4906,160.7076(0)@0.06666667+203.5,160.6976(0)@0.1
```

Broken down:

| Token                             | Payload (x, y)   | Interp    | Time Offset |
| --------------------------------- | ---------------- | --------- | ----------- |
| `199.7048,164.7599(1)@0`          | (199.70, 164.76) | Immediate | 0s          |
| `203.4906,160.7076(0)@0.06666667` | (203.49, 160.71) | Linear    | +0.067s     |
| `203.5,160.6976(0)@0.1`           | (203.50, 160.70) | Linear    | +0.1s       |

The time offsets are cumulative: the second keyframe fires at 0.067s, the third at 0.167s (0.067 + 0.1).

## Action commands

Action keyframes trigger runtime state changes on parts. The payload is 4 comma-separated fields: `command,target,param1,param2`.

### Available commands

| Command  | Name                | Param1           | Param2                    |
| -------- | ------------------- | ---------------- | ------------------------- |
| `AC_SDQ` | Set Draw Quad       | quad index (int) | unused (0)                |
| `AC_SV`  | Set Visibility      | unused (0)       | visible (1) or hidden (0) |
| `AC_SAP` | Set Anchor Point    | anchorX (float)  | anchorY (float)           |
| `AC_SRC` | Set Rotation Center | centerX (float)  | centerY (float)           |

### Target

- `"self"` — the `<Image>` that owns this timeline
- Any other string — resolved by `name` attribute of another `<Image>` in the same animation

### Action grouping

Multiple actions at the same point in time are grouped. The first action in a group carries the actual time offset; subsequent actions in the same group use `@0`. A new group starts when a token has a time offset greater than ~0.0001s.

```xml
<Action>AC_SV,self,0,1(1)@0+AC_SDQ,self,118,0(1)@0+AC_SAP,self,-0.05,-0.05(1)@0</Action>
```

This fires three actions simultaneously at t=0: set visible, set quad 118, set anchor (-0.05, -0.05).

## Timeline playback

### Looping

Timelines mapped to `IdleLoop` or `Sleeping` animation states are set to loop (replay from the beginning when finished). All other timelines play once.

### Playback rate

The base frame duration is 1/30s (30 FPS).

Certain timelines (configured per skin as "slow timelines") play at 0.6x speed. This allows 30 FPS animation data to be played smoothly in 60 FPS game framerate without needing to double the keyframes in the XML.

### Follow-up timelines

When a non-looping timeline finishes, the skin definition can specify a follow-up timeline to automatically transition to (e.g., greeting -> idle loop).

### Duration calculation

A timeline's duration is the maximum cumulative time offset across all its tracks (position, scale, rotation, skew, color, action).

### Root timelines

Root-level `<Timeline>` elements (direct children of `<FlashAnimation>`) act as driver timelines. They contain only `<Action>` tracks and their duration is the sum of all action keyframe time offsets. They drive completion callbacks and idle cadence timing.

## Complete example

```xml
<FlashAnimation width="550" height="400" src="char_animations_smooth">
  <Image name="leg_left" src="char_animations_smooth" quadToDraw="85"
         anchorX="0.359719" anchorY="2.51803"
         rotationCenterX="-9.99602" rotationCenterY="-2.57283"
         anchor="CUSTOM" parentAnchor="TOP|LEFT">
    <Timeline ID="0">
      <Pos>213.8231,231.4808(1)@0+213.8231,231.4808(4)@0.3+213.8231,231.4808(4)@1</Pos>
      <Scale>0.750454,0.750581(1)@0+0.750454,0.750581(4)@0.3+0.750454,0.750581(4)@1</Scale>
      <Color>1,1,1,1(1)@0+1,1,1,1(4)@0.3+1,1,1,1(4)@1</Color>
      <Skew>0,0(1)@0+0,0(4)@0.3+0,0(4)@1</Skew>
      <Action>AC_SV,self,0,1(1)@0+AC_SDQ,self,85,0(1)@0+AC_SAP,self,0.359719,2.51803(1)@0+AC_SRC,self,-9.99602,-2.57283(1)@0+AC_SV,self,0,1(4)@0.3+AC_SDQ,self,85,0(4)@0+AC_SAP,self,0.359719,2.51803(4)@0+AC_SRC,self,-9.99602,-2.57283(4)@0+AC_SV,self,0,1(4)@1+AC_SDQ,self,85,0(4)@0+AC_SAP,self,0.359719,2.51803(4)@0+AC_SRC,self,-9.99602,-2.57283(4)@0</Action>
    </Timeline>
    <EmptyTimelines>21;22;23;24;25;26;27;28;29</EmptyTimelines>
  </Image>

  <!-- Root-level driver timeline -->
  <Timeline ID="0">
    <Action>AC_SV,self,0,1(1)@0+AC_SV,self,0,1(4)@0.3+AC_SV,self,0,1(4)@1</Action>
  </Timeline>
</FlashAnimation>
```
