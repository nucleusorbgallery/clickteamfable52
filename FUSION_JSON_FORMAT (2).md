# `.fusion.json` project format (Fusion 2.5 Web)

This document describes the project file read and written by `index.html` (Fusion 2.5 Web, an unofficial browser recreation of Clickteam Fusion 2.5). It is written for AI models and tools that want to generate a project by hand. A file that follows it can be loaded with **File > Open** and run with **F8**.

The format is this replica's own JSON. It is not compatible with real Clickteam `.mfa` / `.ccn` files.

## 1. Rules that matter most

1. The file is one JSON object. `frames` must be a non-empty array, otherwise the file is rejected.
2. Every frame, object, instance, event, comment and group has an integer `id` that is unique in the whole file. Set the top-level `nextId` to a value greater than every id you used.
3. Image ids are a separate namespace: they are the keys of the top-level `images` map.
4. Objects belong to one frame. To use "the same" object in two frames, define it in each frame with a different `id` (the image ids can be shared).
5. Object names are unique inside a frame (case-insensitive) and must not contain `"`. Expressions refer to objects by name.
6. All colors are `#rrggbb` strings (lower-case hex, no alpha, no names).
7. Conditions and actions are identified by an owner plus an `id` from the tables in section 9. Parameters are positional and must match the listed count and types. An unknown `id` is silently ignored at runtime.
8. Do not add comments or trailing commas: it must be strict JSON.

## 2. Top level

```json
{
  "fx": 1,
  "name": "My Game",
  "author": "",
  "window": { "w": 640, "h": 480 },
  "fps": 60,
  "lives": 3,
  "score": 0,
  "border": "#000000",
  "globalValues": [ { "name": "Level", "v": 1 } ],
  "globalStrings": [ { "name": "Player name", "v": "Anna" } ],
  "sounds": [],
  "images": { },
  "frames": [ ],
  "nextId": 100
}
```

| Field | Type | Meaning |
|---|---|---|
| `fx` | number | Format version, always `1`. |
| `name`, `author` | string | Application name and author. |
| `window` | `{w,h}` | Size of the game display in pixels. A frame larger than the window scrolls. |
| `fps` | number | Ticks per second (1-240). Events run once per tick. |
| `lives`, `score` | number | Initial lives and score of the player. |
| `border` | color | Page color around the game in exported builds. |
| `globalValues` | `[{name,v}]` | Up to 26 numbers, index 0 = "Global Value A". Kept between frames. |
| `globalStrings` | `[{name,v}]` | Up to 26 strings, index 0 = "Global String A". |
| `sounds` | `[{name,src}]` | Imported samples; `src` is an audio data URL. Usually `[]`. |
| `images` | map | Image bank, see section 3. |
| `frames` | array | The frames, in play order. The application starts at the first one. |
| `nextId` | number | Greater than every `id` in the file. |

Built-in sound names that always exist without being listed in `sounds`: `Beep`, `Click`, `Coin`, `Explosion`, `Hit`, `Jump`, `Laser`, `Lose`, `PowerUp`.

## 3. Images

```json
"images": {
  "1": { "src": "data:image/png;base64,iVBORw0...", "hx": 16, "hy": 16, "ax": 16, "ay": 16 }
}
```

| Field | Meaning |
|---|---|
| key | Image id (positive integer as a string). Referenced by active animations and backdrops. |
| `src` | A data URL the browser can decode as an image. |
| `hx`, `hy` | Hot spot in image pixels: the pixel that sits at the object's X, Y. Used by actives only. |
| `ax`, `ay` | Action point: where objects launched with the `shoot` action appear. |

**Tip for generators:** `src` can be an SVG data URL, which is much easier to write than base64 PNG. Give the `<svg>` explicit `width` and `height`, use single quotes inside it, and write `#` as `%23`:

```
data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='32' height='32'><circle cx='16' cy='16' r='15' fill='%23e02030'/></svg>
```

Transparent pixels are not part of the collision shape: collisions are pixel-precise (alpha above about 35%) unless the object sets `boxCollision`.

## 4. Frames

```json
{
  "id": 1, "name": "Level 1", "w": 640, "h": 480, "bg": "#ffffff",
  "layers": [ { "name": "Layer 1", "visible": true, "locked": false, "xc": 1, "yc": 1 } ],
  "objects": [ ],
  "instances": [ ],
  "events": [ ]
}
```

| Field | Meaning |
|---|---|
| `w`, `h` | Size of the play area. Coordinates start at 0,0 in the top-left corner, Y grows downwards. |
| `bg` | Background color. |
| `layers` | At least one. Drawn in array order (index 0 at the back). `xc` / `yc` are scrolling coefficients: `1` follows the camera, `0.5` scrolls at half speed (parallax), `0` never scrolls. `locked` only affects the editor. |
| `objects` | Object definitions (section 5). |
| `instances` | Where the objects are placed (section 6). |
| `events` | The event list (section 7). |

## 5. Objects

Every object has `id`, `type` and `name`. There are two families:

- **Background objects** (`backdrop`, `quick`): static scenery. They never appear in events.
- **Event objects** (`active`, `string`, `counter`, `score`, `lives`, `button`): they get a column in the event editor and can be used in conditions and actions.

All event objects share these fields, and all of them should be present:

| Field | Type | Meaning |
|---|---|---|
| `visible` | bool | Visible when the frame starts. |
| `alpha` | 0-255 | Transparency: 0 = opaque, 255 = invisible. |
| `values` | `[{name,v}]` | Alterable values (numbers), index 0 = A. Use `[]` if none. Must be an array. |
| `strings` | `[{name,v}]` | Alterable strings, index 0 = A. Use `[]` if none. Must be an array. |
| `flags` | number | Initial internal flags bit mask, normally `0`. |
| `follow` | bool | `true` = the object scrolls with the frame. `false` = it stays fixed on screen (use for HUD). |

### 5.1 `active`

The moving, animated game object. Its X, Y is the position of the image hot spot.

```json
{
  "id": 10, "type": "active", "name": "Hero",
  "visible": true, "alpha": 0, "values": [], "strings": [], "flags": 0, "follow": true,
  "anims": {
    "stopped": { "speed": 50, "loop": true, "dirs": { "0": [1] } },
    "walking": { "speed": 20, "loop": true, "dirs": { "0": [2, 1, 3, 1], "16": [5, 4, 6, 4] } }
  },
  "movement": { "t": "static" },
  "destroyFar": true, "boxCollision": false, "autoRotate": false
}
```

| Field | Meaning |
|---|---|
| `anims` | Map of animation name to `{speed, loop, dirs}`. `stopped` is required and needs at least one image. |
| `anims.*.speed` | 0-100. 100 = a new image every tick, 50 = every 2 ticks, 0 = never advances on its own. |
| `anims.*.loop` | Repeat when finished. |
| `anims.*.dirs` | Map of direction (`"0"` to `"31"`) to a list of image ids. The direction closest to the object's current direction is used, so one entry `"0"` is enough for objects that do not turn. |
| `movement` | See section 5.2. |
| `destroyFar` | Destroy the object when it is more than 480 pixels outside the frame. Set `false` for the player. |
| `boxCollision` | Use the image rectangle instead of its pixels for collisions. Recommended for platform characters. |
| `autoRotate` | Rotate the picture to follow the direction (11.25 degrees per direction step). |

Animation names with a built-in behaviour: `stopped` (default), `walking` (moving), `jumping` and `falling` (platform movement in the air), `climbing` (on a ladder), `appearing` (played once when created), `disappearing` (played once when destroyed, then the object is removed). Other names (`running`, `bouncing`, `shooting`, `crouching`, `standing up`, or your own) only play through the `anim` action.

**Directions** are numbers from 0 to 31, counter-clockwise: 0 = right, 8 = up, 16 = left, 24 = down.

**Speeds** are 0-100. One unit is 6.25 pixels per second, so speed 40 is 250 pixels per second.

### 5.2 Movements

| `t` | Fields | Behaviour |
|---|---|---|
| `static` | `dir0` (optional initial direction) | Does not move by itself. |
| `bounce` | `speed`, `decel`, `rand`, `atStart` (bool), `dirs` (array of possible initial directions, one is picked at random) | Moves in a straight line. It only bounces when an event runs the `bounce` action. |
| `eight` | `speed`, `accel`, `decel`, `dirs` (`8` or `4`), `dir0` (optional) | Player control with the arrow keys. `accel` / `decel` of 100 are instant. |
| `platform` | `speed`, `accel`, `decel`, `gravity`, `jump`, `jumpCtl` (`up`, `shift`, `space`, `none`), `ladders` (bool) | Left / right arrows, jumping and gravity. Automatically collides with background objects whose `obstacle` is `obstacle`, `platform` or `ladder`. Typical values: speed 40, accel 40, decel 50, gravity 35, jump 50. |
| `mouse` | `minX`, `maxX`, `minY`, `maxY` (numbers or `null` for no limit) | Follows the mouse pointer inside the given area. |
| `racecar` | `speed`, `accel`, `decel`, `rot` | Up accelerates, down brakes, left / right rotate. |
| `path` | `nodes` (`[{x,y,s}]`: relative move in pixels and speed), `loop`, `reverse` | Follows the nodes from its start position. `reverse: true` walks back and forth. |

Only the `platform` movement handles obstacles on its own. For the other movements write events, for example "collides with the background" then `stop` or `bounce`.

### 5.3 `backdrop`

A picture. X, Y is its top-left corner.

```json
{ "id": 11, "type": "backdrop", "name": "Rock", "image": 7, "obstacle": "obstacle" }
```

`obstacle` is one of `none`, `obstacle` (solid), `platform` (can be jumped through from below) or `ladder`.

### 5.4 `quick` (Quick Backdrop)

A rectangle or ellipse drawn without an image. X, Y is its top-left corner.

```json
{ "id": 12, "type": "quick", "name": "Ground", "w": 320, "h": 64, "shape": "rect",
  "fill": "solid", "color": "#7a4a1e", "color2": "#ffffff", "gradDir": "v",
  "border": 0, "borderColor": "#000000", "obstacle": "obstacle" }
```

`shape`: `rect` or `ellipse`. `fill`: `solid`, `gradient` (from `color` to `color2`, `gradDir` `v` or `h`) or `none`. `border` is the outline width in pixels. `obstacle` as for backdrops. Each instance can override the size (section 6).

### 5.5 `string`

```json
{ "id": 13, "type": "string", "name": "Message", "visible": true, "alpha": 0, "values": [], "strings": [], "flags": 0, "follow": true,
  "paragraphs": ["Hello", "Second paragraph"], "font": "Arial", "size": 16, "bold": false, "italic": false,
  "color": "#000000", "align": "left", "w": 160, "h": 22 }
```

Shows `paragraphs[0]` at start; `\n` makes a new line. X, Y is the top-left corner. `align` (`left`, `center`, `right`) is relative to the width `w`.

### 5.6 `counter`

```json
{ "id": 14, "type": "counter", "name": "Coins", "visible": true, "alpha": 0, "values": [], "strings": [], "flags": 0, "follow": false,
  "initial": 0, "min": 0, "max": 999999, "display": "numbers",
  "font": "Arial", "size": 24, "color": "#000000", "color2": "#404040", "w": 120, "h": 14 }
```

`display`: `numbers`, `hbar`, `vbar` or `hidden`. For bars, `w` and `h` are the bar size, `color` the filled part and `color2` the background, and X, Y is the top-left corner. For `numbers`, **X, Y is the bottom-right corner of the text** (numbers are right-aligned). The value is always clamped between `min` and `max`.

### 5.7 `score` and `lives`

```json
{ "id": 15, "type": "score", "name": "Score", "visible": true, "alpha": 0, "values": [], "strings": [], "flags": 0, "follow": false,
  "font": "Arial", "size": 24, "color": "#000000" }
{ "id": 16, "type": "lives", "name": "Lives", "visible": true, "alpha": 0, "values": [], "strings": [], "flags": 0, "follow": false,
  "display": "icons", "font": "Arial", "size": 24, "color": "#000000" }
```

They display the player's score and lives. Change those with the `player` actions (`addscore`, `sublives`, ...), not through the object. `score` is positioned like a `numbers` counter (X, Y = bottom-right). `lives` with `display: "icons"` draws one heart per life, 20 pixels apart, from its top-left corner; with `display: "numbers"` it is positioned like the score.

### 5.8 `button`

```json
{ "id": 17, "type": "button", "name": "Play button", "visible": true, "alpha": 0, "values": [], "strings": [], "flags": 0, "follow": true,
  "text": "Play", "font": "Arial", "size": 13, "w": 90, "h": 28 }
```

X, Y is the top-left corner. Test it with the `clicked` condition.

## 6. Instances

```json
{ "id": 30, "oi": 10, "x": 100, "y": 200, "layer": 0 }
```

| Field | Meaning |
|---|---|
| `oi` | The `id` of an object of the same frame. |
| `x`, `y` | Position in frame pixels. What the point refers to depends on the object type (hot spot, top-left or bottom-right, see section 5). |
| `layer` | Index in the frame's `layers`. |
| `w`, `h` | Optional, `quick` objects only: size of this instance. |

An object may have several instances, or none at all (for example a bullet that is only created by events). Inside a layer, background objects are drawn first, then the other instances in array order (later = in front).

## 7. Events

`events` is an array of three kinds of nodes:

```json
{ "type": "comment", "id": 40, "text": "Player controls", "bg": "#fffbd0", "color": "#333333" }

{ "type": "group", "id": 41, "name": "Boss fight", "active": false, "events": [ ] }

{ "type": "event", "id": 42,
  "conds": [ { "obj": 10, "id": "collide", "p": [20] } ],
  "acts":  [ { "obj": 20, "id": "destroy", "p": [] },
             { "obj": "player", "id": "addscore", "p": ["10"] } ] }
```

- A **group** contains nested events and can be switched on and off with the `grpon` / `grpoff` actions, which refer to it by `name` (group names must be unique in the frame). `active` is its state when the frame starts.
- An **event** runs its actions, in order, when all its conditions are true. An optional `"off": true` disables it.

### 7.1 Conditions and actions

Both have the same shape:

```json
{ "obj": <owner>, "id": "<id>", "p": [ <parameters> ], "neg": false }
```

- `obj` is either a system name (`"special"`, `"sound"`, `"story"`, `"create"`, `"player"`, `"timer"`) or the numeric `id` of an event object of the frame. For an object, the available ids depend on its `type` (section 9; `common` means every event object type).
- `p` lists the parameters in the order given in section 9. Use `[]` when there are none.
- `neg: true` negates a condition (conditions only).

### 7.2 How events are evaluated

- Each tick, movements and animations are updated first, then all events run from top to bottom.
- An object condition **selects** the instances for which it is true. Later conditions of the same event filter that selection further, and the actions apply only to the selected instances. Objects that no condition mentions are not filtered: an action applies to all their instances.
- `collide` / `overlap` select both objects involved, so `Ball collides with Brick` followed by `Brick: destroy` destroys only the bricks that were hit.
- After a `collide`, `backcol` or `leaving` condition, the `stop` and `bounce` actions use that collision to move the object back out and reflect its direction.
- In an expression, `X( "Enemy" )` reads the selected instance when the action is running on that same object (each instance reads its own value), otherwise the first selected instance.
- A condition `{ "obj": "special", "id": "or", "p": [] }` between two conditions splits the list into alternatives: the event runs if any alternative is entirely true.
- Events containing `special` / `onloop` run only inside a fast loop started by the `loop` action, never during the normal pass.
- `story` / `start` is true only on the first tick of the frame. `special` / `always` is true every tick.
- Going past the last frame (`next`), or the `end` action, stops the application.

### 7.3 Parameter types

| Type | JSON value | Example |
|---|---|---|
| `expr` | String holding a numeric expression (section 8). | `"X( \"Ball\" ) + 10"` |
| `str` | String holding a text expression. Literal text needs inner quotes. | `"\"Game over\""` |
| `cmp` | One of `"="`, `"<>"`, `"<="`, `"<"`, `">="`, `">"`. | `">="` |
| `object` | Numeric id of an event object of the frame. | `20` |
| `key` | A `KeyboardEvent.code` value. | `"Space"`, `"ArrowLeft"`, `"KeyA"`, `"Digit1"`, `"Enter"`, `"ShiftLeft"` |
| `time` | Number of milliseconds. | `1500` |
| `pos` | `{ "x": "<expr>", "y": "<expr>", "rel": <object id or null> }`. With `rel`, X and Y are offsets from that object. X and Y are strings. | `{ "x": "0", "y": "-40", "rel": 10 }` |
| `dir` | `{ "dirs": [<0-31>, ...] }`; with several directions one is chosen at random. For the `shoot` action, `{ "dirs": [0], "same": true }` uses the direction of the shooter. | `{ "dirs": [8] }` |
| `anim` | Animation name. | `"walking"` |
| `color` | `#rrggbb`. | `"#ff0000"` |
| `altval`, `altstr` | Index 0-25 of an alterable value / string of the object (0 = A). | `0` |
| `gval`, `gstr` | Index 0-25 of a global value / string. | `2` |
| `frame` | The `id` of a frame (not its position). | `3` |
| `sound` | Name of a built-in or imported sample. | `"Coin"` |
| `zone` | `{ "x1", "y1", "x2", "y2" }` in frame pixels. | `{ "x1": 0, "y1": 0, "x2": 100, "y2": 50 }` |
| `borders` | Bit mask: 1 = left, 2 = right, 4 = top, 8 = bottom (15 = any). | `8` |
| `click` | `{ "b": 0 or 1 or 2, "dbl": false }` (left, middle, right button). | `{ "b": 0, "dbl": false }` |
| `group` | The `name` of a group of events. | `"Boss fight"` |

## 8. Expressions

Expressions are strings evaluated at runtime.

- Numbers: `12`, `3.5`. Strings: `"text"` (no escape sequences; use `NewLine$` for a line break).
- Operators, lowest to highest priority: `or` `xor`, `and` (bitwise on integers), `=` `<>` `<` `>` `<=` `>=` (give 1 or 0), `+` `-`, `*` `/` `mod`, `^`, unary `-`. Parentheses are allowed.
- `+` joins when either side is a string: `"Score: " + Str$(Score)`.
- Division by zero gives 0. Angles are in degrees.
- Function names are case-insensitive. Functions without parameters are written without parentheses: `XMouse`, `timer`.
- Object functions take the object **name** as a string: `X( "Hero" )`. If no instance exists they return 0 (or an empty string).
- Alterable and global values use a letter: `Alterable Value A( "Hero" )`, `Alterable String B( "Hero" )`, `Global Value C`, `Global String A`.

The full list of functions is in section 9.3.

## 9. Reference

These tables are generated from the application's own definitions. In the "Text" column, `%o` is the object name and `%0`, `%1`... are the parameters in order.

### 9.1 Conditions

| Owner | `id` | Parameters | Text |
|---|---|---|---|
| `special` | `always` | - | Always |
| `special` | `never` | - | Never |
| `special` | `compare` | 0: `expr` First value<br>1: `cmp` Comparison<br>2: `expr` Second value | %0 %1 %2 |
| `special` | `gcmp` | 0: `gval` Global value<br>1: `cmp` Comparison<br>2: `expr` Value | %0 %1 %2 |
| `special` | `once` | - | Only one action when event loops |
| `special` | `runonce` | - | Run this event once |
| `special` | `restrict` | 0: `time` Restrict actions for | Restrict actions for %0 |
| `special` | `repeat` | 0: `expr` Number of times | Repeat %0 times |
| `special` | `chance` | 0: `expr` Chances<br>1: `expr` Out of | %0 chance out of %1 |
| `special` | `groupon` | 0: `group` Group of events | Group %0 is activated |
| `special` | `onloop` | 0: `str` Name of the loop | On loop %0 |
| `special` | `or` | - | OR |
| `sound` | `nosound` | - | No sample is playing |
| `story` | `start` | - | Start of Frame |
| `story` | `cmpframe` | 0: `cmp` Comparison<br>1: `expr` Frame number | Frame number %0 %1 |
| `create` | `total` | 0: `cmp` Comparison<br>1: `expr` Number | Total number of objects %0 %1 |
| `player` | `keypress` | 0: `key` Key | Upon pressing "%0" |
| `player` | `keydown` | 0: `key` Key | Repeat while "%0" is pressed |
| `player` | `anykey` | - | Upon pressing any key |
| `player` | `click` | 0: `click` Mouse button | User clicks with %0 |
| `player` | `clickzone` | 0: `click` Mouse button<br>1: `zone` Zone | User clicks with %0 within zone %1 |
| `player` | `clickobj` | 0: `click` Mouse button<br>1: `object` Select the object to click on | User clicks with %0 on %1 |
| `player` | `mousedown` | 0: `click` Mouse button | Repeat while %0 is pressed |
| `player` | `mouseover` | 0: `object` Choose an object | Mouse pointer is over %0 |
| `player` | `mousezone` | 0: `zone` Zone | Mouse pointer lays within zone %0 |
| `player` | `lives0` | - | Number of lives reaches 0 |
| `player` | `cmpscore` | 0: `cmp` Comparison<br>1: `expr` Score | Score %0 %1 |
| `player` | `cmplives` | 0: `cmp` Comparison<br>1: `expr` Lives | Number of lives %0 %1 |
| `timer` | `every` | 0: `time` Every | Every %0 |
| `timer` | `equals` | 0: `time` Time | Timer equals %0 |
| `timer` | `greater` | 0: `time` Time | Timer is greater than %0 |
| `timer` | `less` | 0: `time` Time | Timer is less than %0 |
| `common` | `collide` | 0: `object` Select the object to test collision with | Collision between %o and %0 |
| `common` | `overlap` | 0: `object` Select the object to test overlap with | %o is overlapping %0 |
| `common` | `backcol` | - | %o collides with the background |
| `common` | `backover` | - | %o is overlapping a backdrop |
| `active` | `stopped` | - | %o is stopped |
| `active` | `cmpspeed` | 0: `cmp` Comparison<br>1: `expr` Speed | Speed of %o %0 %1 |
| `active` | `onground` | - | %o is standing on the ground |
| `active` | `cmpdir` | 0: `dir` Direction(s) to test | %o is facing %0 |
| `common` | `leaving` | 0: `borders` Borders | %o leaves the play area on the %0 |
| `common` | `outside` | - | %o is out of the play area |
| `common` | `cmpx` | 0: `cmp` Comparison<br>1: `expr` X coordinate | X position of %o %0 %1 |
| `common` | `cmpy` | 0: `cmp` Comparison<br>1: `expr` Y coordinate | Y position of %o %0 %1 |
| `active` | `animplay` | 0: `anim` Animation | Animation %0 of %o is playing |
| `active` | `animover` | 0: `anim` Animation | Animation %0 of %o is over |
| `active` | `cmpframe` | 0: `cmp` Comparison<br>1: `expr` Frame | Animation frame of %o %0 %1 |
| `counter` | `cmp` | 0: `cmp` Comparison<br>1: `expr` Value | %o %0 %1 |
| `string` | `cmptext` | 0: `cmp` Comparison<br>1: `str` Text | Text of %o %0 %1 |
| `button` | `clicked` | - | %o clicked |
| `common` | `visible` | - | %o is visible |
| `common` | `altcmp` | 0: `altval` Alterable value<br>1: `cmp` Comparison<br>2: `expr` Value | %0 of %o %1 %2 |
| `common` | `flagon` | 0: `expr` Flag number (0-31) | %o: internal flag %0 is on |
| `common` | `flagoff` | 0: `expr` Flag number (0-31) | %o: internal flag %0 is off |
| `common` | `pick` | - | Pick one of %o |
| `common` | `count` | 0: `cmp` Comparison<br>1: `expr` Number | Number of %o %0 %1 |
| `common` | `none` | - | No more %o in the frame |

### 9.2 Actions

| Owner | `id` | Parameters | Text |
|---|---|---|---|
| `special` | `setg` | 0: `gval` Global value<br>1: `expr` Enter value | Set %0 to %1 |
| `special` | `addg` | 0: `gval` Global value<br>1: `expr` Value to add | Add %1 to %0 |
| `special` | `subg` | 0: `gval` Global value<br>1: `expr` Value to subtract | Subtract %1 from %0 |
| `special` | `setgs` | 0: `gstr` Global string<br>1: `str` Enter text | Set %0 to %1 |
| `special` | `grpon` | 0: `group` Group of events | Activate group %0 |
| `special` | `grpoff` | 0: `group` Group of events | Deactivate group %0 |
| `special` | `loop` | 0: `str` Name of the loop<br>1: `expr` Number of loops | Start loop %0 %1 times |
| `special` | `stoploop` | 0: `str` Name of the loop | Stop loop %0 |
| `sound` | `play` | 0: `sound` Sample | Play sample %0 |
| `sound` | `playloop` | 0: `sound` Sample | Play and loop sample %0 |
| `sound` | `stop` | - | Stop any sample |
| `sound` | `vol` | 0: `expr` Volume (0-100) | Set main volume to %0 |
| `story` | `next` | - | Next frame |
| `story` | `prev` | - | Previous frame |
| `story` | `jump` | 0: `frame` Frame | Jump to frame %0 |
| `story` | `restart` | - | Restart the current frame |
| `story` | `restartapp` | - | Restart the application |
| `story` | `end` | - | End the application |
| `story` | `pause` | - | Pause the application |
| `story` | `center` | 0: `pos` Center display at | Center display at %0 |
| `story` | `scrollx` | 0: `expr` X coordinate | Center display at X=%0 |
| `story` | `scrolly` | 0: `expr` Y coordinate | Center display at Y=%0 |
| `story` | `bg` | 0: `color` Color | Set frame background color to %0 |
| `create` | `create` | 0: `object` Select the object to create<br>1: `pos` Create object at | Create %0 at %1 |
| `player` | `setscore` | 0: `expr` Score | Set Score to %0 |
| `player` | `addscore` | 0: `expr` Value to add | Add %0 to Score |
| `player` | `subscore` | 0: `expr` Value to subtract | Subtract %0 from Score |
| `player` | `setlives` | 0: `expr` Lives | Set Number of Lives to %0 |
| `player` | `addlives` | 0: `expr` Value to add | Add %0 to Number of Lives |
| `player` | `sublives` | 0: `expr` Value to subtract | Subtract %0 from Number of Lives |
| `player` | `hidemouse` | - | Hide Windows mouse pointer |
| `player` | `showmouse` | - | Show Windows mouse pointer |
| `timer` | `set` | 0: `time` Set timer to | Set timer to %0 |
| `active` | `stop` | - | Stop |
| `active` | `start` | - | Start |
| `active` | `bounce` | - | Bounce |
| `active` | `reverse` | - | Reverse |
| `active` | `speed` | 0: `expr` Speed (0-100) | Set speed to %0 |
| `active` | `maxspeed` | 0: `expr` Maximum speed (0-100) | Set maximum speed to %0 |
| `active` | `gravity` | 0: `expr` Gravity (0-100) | Set gravity to %0 |
| `active` | `wrap` | - | Wrap around play area |
| `active` | `jump` | - | Jump |
| `common` | `setpos` | 0: `pos` Set position | Set position at %0 |
| `common` | `setx` | 0: `expr` X coordinate | Set X position to %0 |
| `common` | `sety` | 0: `expr` Y coordinate | Set Y position to %0 |
| `common` | `swap` | 0: `object` Choose an object | Swap position with %0 |
| `active` | `setdir` | 0: `dir` Direction | Set direction to %0 |
| `active` | `setdirn` | 0: `expr` Direction (0-31) | Set direction to %0 |
| `active` | `lookat` | 0: `pos` Look in the direction of | Look at %0 |
| `active` | `anim` | 0: `anim` Animation | Change animation sequence to %0 |
| `active` | `animframe` | 0: `expr` Frame number (0 = first) | Change animation frame to %0 |
| `active` | `animspeed` | 0: `expr` Speed (0-100) | Change animation speed to %0 |
| `active` | `animstop` | - | Stop animation |
| `active` | `animstart` | - | Start animation |
| `active` | `animrestore` | - | Restore animation sequence |
| `active` | `angle` | 0: `expr` Angle (degrees) | Set angle to %0 |
| `active` | `scale` | 0: `expr` Scale (1.0 = 100%) | Set scale to %0 |
| `active` | `shoot` | 0: `object` Select the object to launch<br>1: `expr` Speed of the object (0-100)<br>2: `dir` Direction of the launch | Launch %0 at speed %1 %2 |
| `counter` | `set` | 0: `expr` Enter value | Set Counter to %0 |
| `counter` | `add` | 0: `expr` Value to add | Add %0 to Counter |
| `counter` | `sub` | 0: `expr` Value to subtract | Subtract %0 from Counter |
| `counter` | `min` | 0: `expr` Enter value | Set minimum value to %0 |
| `counter` | `max` | 0: `expr` Maximum | Set maximum value to %0 |
| `string` | `text` | 0: `str` Enter text | Set alterable string to %0 |
| `string` | `para` | 0: `expr` Paragraph number (1 = first) | Display paragraph %0 |
| `string` | `nextpara` | - | Display next paragraph |
| `string` | `prevpara` | - | Display previous paragraph |
| `string` | `color` | 0: `color` Color | Set color to %0 |
| `button` | `text` | 0: `str` Enter text | Change text to %0 |
| `button` | `enable` | - | Enable |
| `button` | `disable` | - | Disable |
| `common` | `hide` | - | Make invisible |
| `common` | `show` | - | Reappear |
| `common` | `flash` | 0: `time` Flash period | Flash during %0 |
| `common` | `alpha` | 0: `expr` Coefficient (0 = opaque, 255 = transparent) | Set alpha-blending coefficient to %0 |
| `common` | `front` | - | Bring to front |
| `common` | `back` | - | Bring to back |
| `common` | `layer` | 0: `expr` Layer number (1 = first) | Move to layer %0 |
| `common` | `altset` | 0: `altval` Alterable value<br>1: `expr` Enter value | Set %0 to %1 |
| `common` | `altadd` | 0: `altval` Alterable value<br>1: `expr` Value to add | Add %1 to %0 |
| `common` | `altsub` | 0: `altval` Alterable value<br>1: `expr` Value to subtract | Subtract %1 from %0 |
| `common` | `flagset` | 0: `expr` Flag number (0-31) | Set internal flag %0 on |
| `common` | `flagclr` | 0: `expr` Flag number (0-31) | Set internal flag %0 off |
| `common` | `flagtog` | 0: `expr` Flag number (0-31) | Toggle internal flag %0 |
| `common` | `altstr` | 0: `altstr` Alterable string<br>1: `str` Enter text | Set %0 to %1 |
| `common` | `destroy` | - | Destroy |

### 9.3 Expression functions

"Owner" tells which kind of object the function is about; `%o` stands for an object name.

| Owner | Syntax | Returns |
|---|---|---|
| `special` | `Sin(Angle)` | Math > Sin |
| `special` | `Cos(Angle)` | Math > Cos |
| `special` | `Tan(Angle)` | Math > Tan |
| `special` | `ATan2(Y, X)` | Math > ATan2 |
| `special` | `Sqr(Value)` | Math > Square root |
| `special` | `Abs(Value)` | Math > Absolute value |
| `special` | `Int(Value)` | Math > Integer part |
| `special` | `Floor(Value)` | Math > Floor |
| `special` | `Ceil(Value)` | Math > Ceil |
| `special` | `Round(Value)` | Math > Round |
| `special` | `Min(A, B)` | Math > Minimum |
| `special` | `Max(A, B)` | Math > Maximum |
| `special` | `Pi` | Math > Pi |
| `special` | `Random(Maximum)` | Random > Random(n): 0 to n-1 |
| `special` | `RRandom(Minimum, Maximum)` | Random > RRandom(a, b): a to b |
| `special` | `Str$(Number)` | Strings > Convert number to string |
| `special` | `Val(String)` | Strings > Convert string to number |
| `special` | `Len(String)` | Strings > Length of string |
| `special` | `Left$(String, Length)` | Strings > Left$ |
| `special` | `Right$(String, Length)` | Strings > Right$ |
| `special` | `Mid$(String, Start, Length)` | Strings > Mid$ |
| `special` | `Upper$(String)` | Strings > Upper$ |
| `special` | `Lower$(String)` | Strings > Lower$ |
| `special` | `NewLine$` | Strings > New line |
| `special` | `Global Value A` | Global values > Retrieve global value A |
| `special` | `Global String A` | Global values > Retrieve global string A |
| `special` | `LoopIndex("loop")` | Fast loops > Loop index |
| `story` | `Frame` | Current frame number |
| `story` | `FrameWidth` | Frame width |
| `story` | `FrameHeight` | Frame height |
| `story` | `XLeftFrame` | Scrolling > X coordinate of left edge of display |
| `story` | `XRightFrame` | Scrolling > X coordinate of right edge of display |
| `story` | `YTopFrame` | Scrolling > Y coordinate of top edge of display |
| `story` | `YBottomFrame` | Scrolling > Y coordinate of bottom edge of display |
| `create` | `TotalObjects` | Total number of objects |
| `player` | `XMouse` | Current X position of the mouse |
| `player` | `YMouse` | Current Y position of the mouse |
| `player` | `Score` | Player 1 score |
| `player` | `Lives` | Player 1 number of lives |
| `timer` | `timer` | Timer value, in 1/1000 of a second |
| `timer` | `FrameRate` | Frame rate |
| `common` | `X( "%o" )` | Position > X Coordinate |
| `common` | `Y( "%o" )` | Position > Y Coordinate |
| `common` | `XLeft( "%o" )` | Position > X of left edge |
| `common` | `XRight( "%o" )` | Position > X of right edge |
| `common` | `YTop( "%o" )` | Position > Y of top edge |
| `common` | `YBottom( "%o" )` | Position > Y of bottom edge |
| `common` | `OWidth( "%o" )` | Size > Width |
| `common` | `OHeight( "%o" )` | Size > Height |
| `active` | `Speed( "%o" )` | Movement > Speed |
| `active` | `Dir( "%o" )` | Movement > Direction (0-31) |
| `active` | `Image( "%o" )` | Animation > Current frame |
| `active` | `Angle( "%o" )` | Scale / Angle > Angle |
| `active` | `Scale( "%o" )` | Scale / Angle > Scale |
| `counter` | `value( "%o" )` | Current value |
| `string`, `button` | `string$( "%o" )` | Current text |
| `common` | `Alterable Value A( "%o" )` | Values > Alterable Value A |
| `common` | `Alterable String A( "%o" )` | Values > Alterable String A |
| `common` | `NObjects( "%o" )` | Count > Number of objects |
| `common` | `Fixed( "%o" )` | Fixed value |

## 10. Complete example

A small but complete game: move the blue square with the arrow keys and catch the star. It uses SVG data URLs for its two images and can be loaded as is.

```json
{
  "fx": 1,
  "name": "Star Catcher",
  "author": "",
  "window": { "w": 640, "h": 480 },
  "fps": 60,
  "lives": 3,
  "score": 0,
  "border": "#000000",
  "globalValues": [],
  "globalStrings": [],
  "sounds": [],
  "nextId": 100,
  "images": {
    "1": { "src": "data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='32' height='32'><rect x='1' y='1' width='30' height='30' rx='7' fill='%232b79d8' stroke='%23123c78' stroke-width='2'/><circle cx='11' cy='13' r='3' fill='%23ffffff'/><circle cx='21' cy='13' r='3' fill='%23ffffff'/></svg>", "hx": 16, "hy": 16, "ax": 16, "ay": 16 },
    "2": { "src": "data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='24' height='24'><polygon points='12,1 15,9 23,9 17,14 19,23 12,18 5,23 7,14 1,9 9,9' fill='%23ffd23f' stroke='%23a67c00'/></svg>", "hx": 12, "hy": 12, "ax": 12, "ay": 12 }
  },
  "frames": [
    {
      "id": 1, "name": "Game", "w": 640, "h": 480, "bg": "#141c38",
      "layers": [ { "name": "Layer 1", "visible": true, "locked": false, "xc": 1, "yc": 1 } ],
      "objects": [
        { "id": 2, "type": "active", "name": "Player",
          "visible": true, "alpha": 0, "values": [], "strings": [], "flags": 0, "follow": true,
          "anims": { "stopped": { "speed": 50, "loop": true, "dirs": { "0": [1] } } },
          "movement": { "t": "eight", "speed": 50, "accel": 80, "decel": 80, "dirs": 8 },
          "destroyFar": false, "boxCollision": false, "autoRotate": false },
        { "id": 3, "type": "active", "name": "Star",
          "visible": true, "alpha": 0, "values": [], "strings": [], "flags": 0, "follow": true,
          "anims": { "stopped": { "speed": 50, "loop": true, "dirs": { "0": [2] } } },
          "movement": { "t": "static" },
          "destroyFar": true, "boxCollision": false, "autoRotate": false },
        { "id": 4, "type": "score", "name": "Score",
          "visible": true, "alpha": 0, "values": [], "strings": [], "flags": 0, "follow": false,
          "font": "Arial", "size": 24, "color": "#ffffff" },
        { "id": 5, "type": "string", "name": "Help",
          "visible": true, "alpha": 0, "values": [], "strings": [], "flags": 0, "follow": true,
          "paragraphs": ["Arrow keys: catch the star"], "font": "Arial", "size": 16, "bold": false, "italic": false,
          "color": "#9fb4d8", "align": "center", "w": 400, "h": 22 },
        { "id": 6, "type": "quick", "name": "Floor", "w": 640, "h": 16, "shape": "rect",
          "fill": "solid", "color": "#2c3a66", "color2": "#ffffff", "gradDir": "v",
          "border": 0, "borderColor": "#000000", "obstacle": "none" }
      ],
      "instances": [
        { "id": 10, "oi": 6, "x": 0, "y": 464, "layer": 0 },
        { "id": 11, "oi": 2, "x": 320, "y": 300, "layer": 0 },
        { "id": 12, "oi": 3, "x": 480, "y": 160, "layer": 0 },
        { "id": 13, "oi": 4, "x": 628, "y": 36, "layer": 0 },
        { "id": 14, "oi": 5, "x": 120, "y": 12, "layer": 0 }
      ],
      "events": [
        { "type": "comment", "id": 20, "text": "Catching the star moves it somewhere else and gives 10 points.", "bg": "#fffbd0", "color": "#333333" },
        { "type": "event", "id": 21,
          "conds": [ { "obj": 2, "id": "collide", "p": [3] } ],
          "acts": [
            { "obj": 3, "id": "setpos", "p": [ { "x": "40 + Random(560)", "y": "60 + Random(360)", "rel": null } ] },
            { "obj": "player", "id": "addscore", "p": ["10"] },
            { "obj": "sound", "id": "play", "p": ["Coin"] }
          ] },
        { "type": "event", "id": 22,
          "conds": [ { "obj": 2, "id": "leaving", "p": [15] } ],
          "acts": [ { "obj": 2, "id": "stop", "p": [] } ] },
        { "type": "event", "id": 23,
          "conds": [ { "obj": "special", "id": "always", "p": [] } ],
          "acts": [ { "obj": 3, "id": "angle", "p": ["Angle( \"Star\" ) + 3"] } ] },
        { "type": "event", "id": 24,
          "conds": [ { "obj": "timer", "id": "equals", "p": [4000] } ],
          "acts": [ { "obj": 5, "id": "destroy", "p": [] } ] },
        { "type": "event", "id": 25,
          "conds": [ { "obj": "player", "id": "cmpscore", "p": [">=", "100"] } ],
          "acts": [ { "obj": "story", "id": "restart", "p": [] }, { "obj": "player", "id": "setscore", "p": ["0"] } ] }
      ]
    }
  ]
}
```

## 11. Checklist before saving a generated file

- `frames` is not empty, and every frame has at least one layer.
- All ids are unique integers and `nextId` is larger than all of them.
- Every instance `oi`, every condition / action `obj`, and every `object` or `pos.rel` parameter points to an object of the **same frame**. Every `frame` parameter is an existing frame id.
- Every image id used in `anims` or in a backdrop's `image` exists in `images`.
- Every active has a `stopped` animation with at least one image.
- Every event object has `values` and `strings` arrays.
- Background objects (`backdrop`, `quick`) are never used as `obj` or as an `object` parameter.
- Each condition and action has the exact number of parameters listed in section 9, with the right JSON type (`time` is a number, `expr` is a string, `pos.x` / `pos.y` are strings).
- Text parameters (`str`) contain an expression: write `"\"Hello\""`, not `"Hello"`.
- Object names inside expressions match the object's `name` exactly, and that object is in the same frame.
- Colors are `#rrggbb`.
