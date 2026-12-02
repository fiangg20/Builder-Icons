# Builder Icons

A searchable cheat sheet of every icon name in Roblox's built-in **BuilderIcons** font: **793 icons across 14 categories**.

BuilderIcons is a vector icon font that ships with Roblox. You show an icon by putting its **name** in a `TextLabel` (or any text-based UI object) and setting the font. No image uploads, no asset IDs.

> **Heads up:** BuilderIcons is not officially documented by Roblox. Names, paths, or availability may change in a future update.

---

## Table of contents

- [Quick start](#quick-start)
- [Usage on Roblox](#usage-on-roblox)
  - [In a TextLabel](#in-a-textlabel)
  - [Regular vs Filled](#regular-vs-filled)
  - [Rich Text](#rich-text)
  - [Helper function](#helper-function)
  - [Icon + text on one label](#icon--text-on-one-label)
- [Usage on a website](#usage-on-a-website)
- [Notes and caveats](#notes-and-caveats)
- [Icon reference](#icon-reference)
  - [Social Media](#social-media) (21)
  - [PlayStation](#playstation) (33)
  - [Xbox](#xbox) (32)
  - [Avatar & Body](#avatar--body) (52)
  - [Clothing & Fashion](#clothing--fashion) (27)
  - [Makeup](#makeup) (4)
  - [Media Controls](#media-controls) (28)
  - [Communication](#communication) (30)
  - [Text Formatting](#text-formatting) (33)
  - [UI Elements](#ui-elements) (56)
  - [Developer](#developer) (18)
  - [E-Commerce](#e-commerce) (12)
  - [Arrows & Navigation](#arrows--navigation) (95)
  - [Other](#other) (352)

---

## Quick start

1. Pick a name from the [icon reference](#icon-reference), e.g. `robux`.
2. Set the label's `FontFace` to the BuilderIcons font.
3. Set `Text` to the icon name.

```lua
local label = script.Parent -- a TextLabel
label.FontFace = Font.new("rbxasset://LuaPackages/Packages/_Index/BuilderIcons/BuilderIcons/BuilderIcons.json")
label.Text = "robux"
label.TextSize = 32
label.TextColor3 = Color3.fromRGB(255, 255, 255)
```

The icon is text, so it follows normal text properties: `TextSize` for size, `TextColor3` for color, `TextTransparency`, `TextStrokeColor3`, and so on.

---

## Usage on Roblox

### In a TextLabel

```lua
local BUILDER_ICONS = Font.new("rbxasset://LuaPackages/Packages/_Index/BuilderIcons/BuilderIcons/BuilderIcons.json")

local iconLabel = Instance.new("TextLabel")
iconLabel.Size = UDim2.fromOffset(40, 40)
iconLabel.BackgroundTransparency = 1
iconLabel.FontFace = BUILDER_ICONS
iconLabel.Text = "heart"          -- any name from the reference below
iconLabel.TextSize = 32
iconLabel.TextColor3 = Color3.fromRGB(255, 80, 120)
iconLabel.Parent = screenGui
```

Type the icon **name** as the text. Pasting the raw Unicode glyph does not work; the name (or Rich Text, below) is what triggers the icon.

### Regular vs Filled

One font file defines two faces. In `BuilderIcons.json`, **Regular** is weight 400 (`BuilderIcons-Regular.ttf`) and **Bold** is weight 700 (`BuilderIcons-Filled.ttf`), so ask for the Bold weight to get the Filled icons:

```lua
-- Regular (outline)
label.FontFace = Font.new("rbxasset://LuaPackages/Packages/_Index/BuilderIcons/BuilderIcons/BuilderIcons.json")

-- Filled (Bold weight)
label.FontFace = Font.new("rbxasset://LuaPackages/Packages/_Index/BuilderIcons/BuilderIcons/BuilderIcons.json", Enum.FontWeight.Bold)
```

### Rich Text

Turn on `RichText` and wrap the icon name in a `<font>` tag to mix icons with normal text:

```lua
label.RichText = true
label.Text = 'Buy now <font family="rbxasset://LuaPackages/Packages/_Index/BuilderIcons/BuilderIcons/BuilderIcons.json">robux</font>'
```

### Helper function

```lua
local FONT_PATH = "rbxasset://LuaPackages/Packages/_Index/BuilderIcons/BuilderIcons/BuilderIcons.json"

local function icon(name: string, filled: boolean?): string
    local weight = filled and ' weight="bold"' or "" -- Filled = bold weight (the Rich Text weight attribute is untested)
    return `<font family="{FONT_PATH}"{weight}>{name}</font>`
end

label.RichText = true
label.Text = icon("shopping-cart") .. " Cart  " .. icon("heart", true) .. " Saved"
```

### Icon + text on one label

Icons are glyphs, so they sit inline with text and scale with `TextSize`:

```lua
label.RichText = true
label.Text = `{icon("circle-check")} Done`
```

## Usage on a website

The same font also works in plain HTML/CSS. Each icon name is a **ligature** inside the font, so you write the name as text and the browser swaps it for the icon, the same idea as Material Icons.

### Font files

Both faces are extracted from Roblox and kept in this repository:

| Style | Weight | File |
|:--|:--|:--|
| Regular (outlined) | `400` | [`BuilderIcons-Regular.ttf`](https://github.com/fiangg20/Builder-Icons/raw/refs/heads/main/fonts/ExtraContent/LuaPackages/Packages/_Index/BuilderIcons/BuilderIcons/Font/BuilderIcons-Regular.ttf) |
| Filled | `700` (bold) | [`BuilderIcons-Filled.ttf`](https://github.com/fiangg20/Builder-Icons/raw/refs/heads/main/fonts/ExtraContent/LuaPackages/Packages/_Index/BuilderIcons/BuilderIcons/Font/BuilderIcons-Filled.ttf) |

This is the same mapping Roblox uses: **Regular is weight 400, Bold is the Filled face.**

### 1. Load the font

```css
@font-face {
  font-family: "Builder Icons";
  src: url("https://github.com/fiangg20/Builder-Icons/raw/refs/heads/main/fonts/ExtraContent/LuaPackages/Packages/_Index/BuilderIcons/BuilderIcons/Font/BuilderIcons-Regular.ttf") format("truetype");
  font-weight: 400;
  font-style: normal;
  font-display: block;
}

@font-face {
  font-family: "Builder Icons";
  src: url("https://github.com/fiangg20/Builder-Icons/raw/refs/heads/main/fonts/ExtraContent/LuaPackages/Packages/_Index/BuilderIcons/BuilderIcons/Font/BuilderIcons-Filled.ttf") format("truetype");
  font-weight: 700;
  font-style: normal;
  font-display: block;
}
```

> For a real site, **download the two `.ttf` files and host them yourself** (for example in `/fonts/`) and point `url()` at your copy. The GitHub links above are fine for a quick test, but raw GitHub URLs are rate-limited and not meant to be used as a CDN.

### 2. Add an icon class

```css
.bi {
  font-family: "Builder Icons";
  font-weight: 400;          /* Regular */
  font-style: normal;
  font-size: 24px;           /* icon size */
  line-height: 1;
  display: inline-block;
  white-space: nowrap;       /* keep hyphenated names on one line */
  letter-spacing: normal;
  text-transform: none;      /* uppercase or letter-spacing breaks the ligature */
  font-feature-settings: "liga";
  font-variant-ligatures: common-ligatures;
  -webkit-font-smoothing: antialiased;
}

.bi-filled { font-weight: 700; }   /* Filled */
```

### 3. Use it in HTML

```html
<!-- Regular -->
<span class="bi" aria-hidden="true">robux</span>

<!-- Filled -->
<span class="bi bi-filled" aria-hidden="true">heart</span>

<!-- Colored and sized with normal CSS -->
<span class="bi" style="color:#ff5078; font-size:32px" aria-hidden="true">shopping-cart</span>

<!-- Inside a button, with a text label for screen readers -->
<button><span class="bi" aria-hidden="true">circle-check</span> Done</button>
```

Icons are text, so `color`, `font-size`, `text-shadow`, `opacity` and so on all work. Use `aria-hidden="true"` on decorative icons, because a screen reader would otherwise read out the icon name.

### Set an icon with JavaScript

```js
const el = document.querySelector(".bi");
el.textContent = "github";           // swap the icon by name
el.classList.toggle("bi-filled");    // switch Regular <-> Filled
```

### Website notes

- **Single-letter name.** The `x` icon cannot be a ligature (it would just be the letter x). Use its codepoint instead: `<span class="bi">&#xF21C;</span>`.
- **Missing icons.** The extracted `.ttf` files do **not** contain 12 of the newest icons from the reference below: `eyedropper`, `speaker-no-lines`, `generic-stick-l-down`, `generic-stick-l-left`, `generic-stick-l-right`, `generic-stick-l-up`, `generic-stick-r-down`, `generic-stick-r-left`, `generic-stick-r-right`, `generic-stick-r-up`, `rectangle-left-pane-chevron-left` and `rectangle-left-pane-chevron-right`. On a website these show as plain text. Re-extract the fonts from a current Roblox install to get them.
- **Flash of plain text.** Until the font loads, the icon name shows as normal text. `font-display: block` hides it briefly instead. You can also preload the files with `<link rel="preload" as="font" type="font/ttf" crossorigin href="...">`.
- **Licensing.** BuilderIcons is a Roblox asset. Roblox publishes a separate license for Builder Sans, Builder Extended and Builder Mono, and it does not name the icon font. Check you are allowed to use it on a public site.

---

## Notes and caveats

- **Not official.** Roblox does not document this font. Pin your icon names and test after major Roblox updates.
- **Font path.** Some sources use `rbxasset://LuaPackages/Packages/_Index/BuilderIcons/BuilderIcons/BuilderIcons.json`, others use `rbxasset://fonts/families/BuilderIcons.json`. If one does not load for you, try the other.
- **Text only.** Icons render in `TextLabel`, `TextButton`, and `TextBox`. They do not work in an `ImageLabel`.
- **Names are typed, not pasted.** Use the names from the reference below. An undefined character shows a placeholder glyph.
- **Text filtering.** Some brand icons (for example GitHub, YouTube, Guilded) may not be filtered the way other text is. Do not show them to users who should not see them.
- **Stability.** If you need a guaranteed-stable result, export the icons as images and upload them yourself.
- **Newest icons.** 12 icons in the list are missing from the `.ttf` files in this repo (see [Website notes](#website-notes)). They only matter if you load the extracted fonts yourself; Roblox's own font is the source of truth in-game.
- **Names are verbatim.** A few names contain spelling quirks (`ps-triagle`, `horiztonal-lines-descending-rectangle`, `globe-simplipfied-speech-bubble`). They are listed exactly as they appear in the font, so type them as written.

---

## Icon reference

Every name below is typed into `Text` as shown (without the backticks).


### Social Media

**21 icons**

|   |   |   |   |
|:--|:--|:--|:--|
| `amazon` | `android` | `apple` | `discord` |
| `facebook` | `figma` | `github` | `guilded` |
| `instagram` | `linkedin` | `messenger` | `meta` |
| `microsoft` | `slack` | `tencent-qq` | `tik-tok` |
| `twitch` | `twitter` | `we-chat` | `whatsapp` |
| `youtube` |  |  |  |

### PlayStation

**33 icons**

|   |   |   |   |
|:--|:--|:--|:--|
| `playstation` | `playstation-circle` | `ps-circle` | `ps-circle-pressed` |
| `ps-circle-unpressed` | `ps-dpad` | `ps-dpad-down` | `ps-dpad-left` |
| `ps-dpad-right` | `ps-dpad-up` | `ps-l1` | `ps-l2` |
| `ps-l3` | `ps-r1` | `ps-r2` | `ps-r3` |
| `ps-square` | `ps-square-pressed` | `ps-square-unpressed` | `ps-stick-left` |
| `ps-stick-right` | `ps-triagle` | `ps-triangle-pressed` | `ps-triangle-unpressed` |
| `ps-x` | `ps-x-pressed` | `ps-x-unpressed` | `ps4-options` |
| `ps4-share` | `ps4-touchpad` | `ps5-options` | `ps5-share` |
| `ps5-touchpad` |  |  |  |

### Xbox

**32 icons**

|   |   |   |   |
|:--|:--|:--|:--|
| `xbox` | `xbox-a` | `xbox-a-pressed` | `xbox-a-unpressed` |
| `xbox-b` | `xbox-b-pressed` | `xbox-b-unpressed` | `xbox-dpad` |
| `xbox-dpad-down` | `xbox-dpad-left` | `xbox-dpad-right` | `xbox-dpad-up` |
| `xbox-lb` | `xbox-lt` | `xbox-menu` | `xbox-rb` |
| `xbox-rt` | `xbox-stick-left` | `xbox-stick-left-directional` | `xbox-stick-left-horizontal` |
| `xbox-stick-left-vertical` | `xbox-stick-right` | `xbox-stick-right-directional` | `xbox-stick-right-horizontal` |
| `xbox-stick-right-vertical` | `xbox-view` | `xbox-x` | `xbox-x-pressed` |
| `xbox-x-unpressed` | `xbox-y` | `xbox-y-pressed` | `xbox-y-unpressed` |

### Avatar & Body

**52 icons**

|   |   |   |   |
|:--|:--|:--|:--|
| `arm` | `arm-left` | `arm-right` | `beard` |
| `dot-frame-head-blank` | `dot-frame-person-standing` | `dot-frame-tshirt` | `eyebrows` |
| `eyelashes` | `face-winking` | `head-blank` | `head-blush` |
| `head-female` | `head-freckles` | `head-lips` | `head-male` |
| `leg` | `leg-left` | `leg-right` | `lips` |
| `lips-lipstick-makeup-brush` | `lipstick` | `nose` | `person` |
| `person-arrow-from-bottom-right` | `person-check` | `person-circle-slash` | `person-climbing` |
| `person-clock` | `person-crouching` | `person-falling` | `person-graduate` |
| `person-jumping` | `person-magnifying-glass` | `person-photo-camera` | `person-play` |
| `person-play-clock` | `person-plus` | `person-racing` | `person-rectangle-horizontal-line` |
| `person-running` | `person-standing` | `person-standing-arrow-reverse` | `person-standing-dual-arrows-vertical` |
| `person-standing-gear` | `person-swimming` | `person-teleport` | `person-trash-can` |
| `person-walking` | `person-walking-dual-chevrons-horizontal` | `person-with-smaller-person` | `torso` |

### Clothing & Fashion

**27 icons**

|   |   |   |   |
|:--|:--|:--|:--|
| `backpack` | `belt` | `bow-tie` | `butterfly-wings` |
| `clothes-hanger` | `dress` | `glasses` | `hat-fedora` |
| `hat-toque` | `jacket` | `mirror-standing` | `necklace` |
| `pants` | `pants-2d-text` | `purse` | `shirt` |
| `shirt-2d-text` | `shirt-pants` | `shoe` | `shoe-left` |
| `shoe-right` | `shorts` | `sweater` | `tshirt` |
| `tshirt-2d-text` | `tshirt-dual-arrows` | `tshirt-play` |  |

### Makeup

**4 icons**

|   |   |   |   |
|:--|:--|:--|:--|
| `compact-makeup-brush` | `eye-with-eyeliner` | `mascara` | `two-makeup-brushes` |

### Media Controls

**28 icons**

|   |   |   |   |
|:--|:--|:--|:--|
| `audio-wave-dotted-line` | `frame-record` | `frame-soundwave` | `music-note` |
| `pause-large` | `pause-small` | `play-large` | `play-small` |
| `play-xlarge` | `skip-end-large` | `skip-end-small` | `skip-next-large` |
| `skip-next-small` | `skip-previous-large` | `skip-previous-small` | `skip-start-large` |
| `skip-start-small` | `skip-to-first-frame-large` | `skip-to-first-frame-small` | `skip-to-last-frame-large` |
| `skip-to-last-frame-small` | `speaker` | `speaker-no-lines` | `speaker-slash` |
| `speaker-triangle-exclamation` | `speaker-x` | `stop-large` | `stop-small` |

### Communication

**30 icons**

|   |   |   |   |
|:--|:--|:--|:--|
| `envelope` | `headphones` | `headphones-arrow-up` | `headphones-arrow-up-lock` |
| `headphones-slash` | `headphones-x` | `headphones-x-lock` | `microphone` |
| `microphone-slash` | `microphone-text-box` | `microphone-triangle-exclamation` | `paper-airplane` |
| `phone` | `phone-arrow-diagonal-down` | `phone-arrow-diagonal-up` | `phone-down` |
| `phone-plus` | `phone-triangle-exclamation` | `phone-volume` | `phone-x` |
| `speech-bubble-align-center` | `speech-bubble-align-left` | `speech-bubble-exclamation` | `speech-bubble-round` |
| `video-camera` | `video-camera-arrow-to-bottom-left` | `video-camera-arrow-to-top-right` | `video-camera-slash` |
| `video-camera-triangle-exclamation` | `video-camera-x` |  |  |

### Text Formatting

**33 icons**

|   |   |   |   |
|:--|:--|:--|:--|
| `four-bars-horizontal-center-aligned` | `four-bars-horizontal-chevron-left` | `four-bars-horizontal-chevron-right` | `four-bars-horizontal-justified-aligned` |
| `four-bars-horizontal-left-aligned` | `four-bars-horizontal-right-aligned` | `list-bulleted` | `list-numbered` |
| `paragraph` | `quotation` | `text-b-bold` | `text-box-microphone` |
| `text-ff-farm` | `text-g-arrow-down` | `text-h-humane` | `text-h-subscript-1` |
| `text-h-subscript-2` | `text-h-subscript-3` | `text-hl-halal` | `text-i-italic` |
| `text-in-balance` | `text-lc-local` | `text-o-organic` | `text-s-seafood` |
| `text-s-strikethrough` | `text-sd-supplier-diversity` | `text-t-serif` | `text-u-underline` |
| `text-uppercase-a-lowercase-a` | `text-v-vegetarian` | `text-vg-vegan` | `text-x-subscript-2` |
| `text-x-superscript-2` |  |  |  |

### UI Elements

**56 icons**

|   |   |   |   |
|:--|:--|:--|:--|
| `check` | `check-large` | `check-small` | `checkmark-square` |
| `circle-check` | `circle-i` | `circle-minus` | `circle-play` |
| `circle-plus` | `circle-question` | `circle-slash` | `circle-three-dots-horizontal` |
| `circle-three-dots-vertical` | `circle-x` | `crop` | `frame-collapsed` |
| `frame-corners` | `frame-expanded` | `grid` | `minus` |
| `minus-small` | `nine-dots-grid` | `picture-in-picture` | `plus-large` |
| `plus-small` | `sidebar` | `sidebar-right` | `six-dots-two-column-grid` |
| `square-check` | `square-minus` | `squares-grid-plus` | `squares-grid-qr` |
| `stacked-squares-arrow-down-left` | `stacked-squares-arrow-up-right` | `stacked-squares-plus` | `three-bars-horizontal` |
| `three-bars-horizontal-chevron-left` | `three-bars-horizontal-narrowing` | `three-bars-horizontal-triangles-vertical` | `three-bars-vertical-triangles-horizontal` |
| `three-bars-x-aligned-center` | `three-bars-x-aligned-left` | `three-bars-x-aligned-right` | `three-bars-y-aligned-bottom` |
| `three-bars-y-aligned-center` | `three-bars-y-aligned-top` | `three-dots-horizontal` | `three-dots-vertical` |
| `three-horizontal-bars-wrapping-right` | `three-sliders-horizontal` | `three-stacked-squares-tilted` | `two-stacked-squares` |
| `two-stacked-squares-code` | `two-switches-horizontal` | `x` | `x-small` |

### Developer

**18 icons**

|   |   |   |   |
|:--|:--|:--|:--|
| `code` | `controller` | `controller-with-cog` | `cube-question-mark` |
| `cube-vertexes` | `gear` | `generic-dpad` | `hack-week` |
| `hammer-code` | `keyboard` | `lab-beaker` | `nexus` |
| `ro-gro` | `speedometer` | `square-bar-graph` | `square-code` |
| `studio` | `teletype` |  |  |

### E-Commerce

**12 icons**

|   |   |   |   |
|:--|:--|:--|:--|
| `building-store` | `gift-box` | `gift-card` | `premium` |
| `roblox-plus` | `robux` | `shopping-basket` | `shopping-basket-check` |
| `shopping-cart` | `tag-sparkle` | `tag-sparkle-arrow-up` | `wallet` |

### Arrows & Navigation

**95 icons**

|   |   |   |   |
|:--|:--|:--|:--|
| `arrow-curl-to-left` | `arrow-curl-to-right` | `arrow-curved-path-left` | `arrow-curved-path-right` |
| `arrow-down-to-line` | `arrow-large-down` | `arrow-large-left` | `arrow-large-right` |
| `arrow-large-up` | `arrow-medium-down` | `arrow-medium-left` | `arrow-medium-right` |
| `arrow-medium-up` | `arrow-progress-up` | `arrow-right-from-portrait-rectangle` | `arrow-right-to-portrait-rectangle` |
| `arrow-rotate-down-dashed` | `arrow-rotate-right` | `arrow-rotate-right-dashed` | `arrow-small-down` |
| `arrow-small-left` | `arrow-small-right` | `arrow-small-up` | `arrow-spin-clockwise` |
| `arrow-spin-clockwise-10` | `arrow-spin-clockwise-15` | `arrow-spin-clockwise-30` | `arrow-spin-clockwise-dashed` |
| `arrow-spin-clockwise-dashed-dot` | `arrow-spin-counter-clockwise` | `arrow-spin-counter-clockwise-10` | `arrow-spin-counter-clockwise-15` |
| `arrow-spin-counter-clockwise-30` | `arrow-thick-to-left` | `arrow-thick-to-right` | `arrow-up-from-landscape-rectangle` |
| `arrow-up-from-line` | `arrow-up-right-from-square` | `arrow-wide-down` | `arrow-wide-left` |
| `arrow-wide-right` | `arrow-wide-short-down` | `arrow-wide-short-left` | `arrow-wide-short-right` |
| `arrow-wide-short-up` | `arrow-wide-up` | `arrow-winding-down-left` | `arrow-winding-down-right` |
| `arrow-winding-up-left` | `arrow-winding-up-right` | `arrows-small-directional` | `caret-small-down` |
| `caret-small-left` | `caret-small-right` | `caret-small-up` | `chevron-large-condense-down` |
| `chevron-large-condensed-up` | `chevron-large-down` | `chevron-large-down-to-line` | `chevron-large-left` |
| `chevron-large-left-to-line` | `chevron-large-right` | `chevron-large-right-to-line` | `chevron-large-up` |
| `chevron-large-up-to-line` | `chevron-small-down` | `chevron-small-down-to-line` | `chevron-small-left` |
| `chevron-small-left-to-line` | `chevron-small-right` | `chevron-small-right-to-line` | `chevron-small-up` |
| `chevron-small-up-to-line` | `dual-arrows-horizontal` | `dual-arrows-horizontal-text-v-a` | `dual-arrows-large-horizontal` |
| `dual-arrows-large-vertical` | `dual-arrows-to-corners` | `dual-arrows-vertical` | `dual-arrows-vertical-four-horizontal-lines` |
| `three-chevrons-enlarging-down` | `three-chevrons-enlarging-up` | `two-arrows-branch-right` | `two-arrows-down-and-up` |
| `two-arrows-down-and-up-to-center` | `two-arrows-from-center` | `two-arrows-left-and-right-to-center` | `two-arrows-left-right` |
| `two-arrows-loop-clockwise` | `two-arrows-loop-clockwise-1` | `two-arrows-loop-clockwise-infinity` | `two-arrows-spin-clockwise` |
| `two-arrows-spin-clockwise-plus` | `two-arrows-switch-right` | `two-arrows-to-center` |  |

### Other

**352 icons**

|   |   |   |   |
|:--|:--|:--|:--|
| `3d-cube-arrow-left` | `5-g-signal-fair` | `5-g-signal-good` | `5-g-signal-poor` |
| `at-sign` | `beans` | `bell` | `bell-clock` |
| `bell-plus` | `bell-slash` | `binoculars` | `book-closed` |
| `book-open` | `bookmark` | `bug` | `building-bank` |
| `bullet-flying` | `calendar` | `calendar-plus` | `calendar-star` |
| `camera-slash` | `camera-small` | `chain-link` | `chain-link-slash` |
| `chart-four-vertical-bars` | `chart-line` | `chart-pie` | `chart-scatter-plot` |
| `chart-three-horizontal-bars` | `chart-three-vertical-bars` | `circle` | `circle-arrow-down` |
| `circle-arrow-left` | `circle-arrow-right` | `circle-arrow-up` | `circle-british-pound-sign` |
| `circle-dashed` | `circle-dashed-person` | `circle-dollar-sign` | `circle-face-emoji` |
| `circle-line-target-cursor` | `circle-outline` | `circle-person` | `circle-person-three-horizontal-bars-wrapping-right` |
| `circle-star` | `clipboard-pencil` | `clock` | `clock-dashed` |
| `clock-spin-reverse` | `clock-spin-reverse-dashed` | `cloud` | `cloud-arrow-down` |
| `compass` | `computer-monitor` | `constrain-x-center` | `constrain-x-pin-both` |
| `constrain-x-pin-end` | `constrain-x-pin-scale` | `constrain-x-pin-start` | `constrain-x-scale-both` |
| `constrain-x-scale-end` | `constrain-x-scale-pin` | `constrain-x-scale-start` | `constrain-y-center` |
| `constrain-y-pin-both` | `constrain-y-pin-end` | `constrain-y-pin-scale` | `constrain-y-pin-start` |
| `constrain-y-scale-both` | `constrain-y-scale-end` | `constrain-y-scale-pin` | `constrain-y-scale-start` |
| `corner-radius-bottom-left` | `corner-radius-bottom-right` | `corner-radius-top-left` | `corner-radius-top-right` |
| `credit-card` | `cross-frame` | `crosshairs` | `crosshairs-slash` |
| `crown` | `cube` | `cursor` | `cursor-stars` |
| `curved-rectangle-megaphone` | `design-assist` | `diagonal-line-pattern` | `diagonal-line-pattern-sticker` |
| `diamond` | `diamond-simplified` | `disguise-nose-glasses` | `document-circle-slash` |
| `document-list-heart` | `document-question-mark` | `door-open-arrow-to-bottom-right` | `double-chevron-large-condense-down` |
| `double-chevron-large-condensed-up` | `double-chevron-large-down` | `double-chevron-large-left` | `double-chevron-large-right` |
| `double-chevron-large-up` | `egg` | `eraser` | `ethernet` |
| `eye` | `eye-slash` | `eyedropper` | `file-box` |
| `fingerprint` | `fish` | `five-vertical-lines-wave` | `flag` |
| `flame` | `floppy-disk` | `folder` | `folder-tabs` |
| `folder-tilt` | `fountain-pen-nib` | `four-rectangles-mason-grid` | `four-squares-diamond-grid` |
| `four-squares-grid` | `frame-bubble-slash` | `frame-bubble-soundwave` | `frame-camera` |
| `frame-camera-center` | `frame-face` | `frame-person-torso` | `frame-single-bar-horizontal` |
| `frame-small-diamond` | `frame-video-camera` | `generic-stick-l-down` | `generic-stick-l-left` |
| `generic-stick-l-right` | `generic-stick-l-up` | `generic-stick-r-down` | `generic-stick-r-left` |
| `generic-stick-r-right` | `generic-stick-r-up` | `globe-detailed` | `globe-simplified` |
| `globe-simplipfied-speech-bubble` | `google` | `hand-arrow-down` | `hand-curved-arrow-left` |
| `hand-dual-arrows` | `hand-ellipse` | `hand-grip` | `hand-grip-2x-text` |
| `hand-half-ellipse` | `hand-two-arrows-horizontal` | `hashtag` | `heart` |
| `hexagon-binding-complex` | `hexagon-dot` | `horiztonal-lines-descending-rectangle` | `house` |
| `image` | `image-circle-slash` | `image-person` | `image-stacked` |
| `key` | `key-alt` | `key-apostrophe` | `key-arrow-down` |
| `key-arrow-left` | `key-arrow-right` | `key-arrow-up` | `key-asterisk` |
| `key-backspace` | `key-caps-lock` | `key-caret` | `key-comma` |
| `key-command` | `key-control` | `key-grave-accent` | `key-period` |
| `key-return` | `key-shift` | `key-shift-down` | `key-shift-right-chevron` |
| `key-space` | `key-tab` | `language-characters` | `lightning-bolt` |
| `line-frame-plus` | `line-horizontal` | `line-segment-horizontal` | `line-segment-vertical` |
| `line-vertical` | `location-pin` | `location-pin-map` | `lock-closed` |
| `lollipop` | `luau` | `magnifying-glass` | `magnifying-glass-minus` |
| `magnifying-glass-plus` | `megaphone` | `megaphone-cheer` | `memory-card` |
| `middle-dot` | `milk` | `moments` | `moon` |
| `moon-with-stars` | `mouse-button-center` | `mouse-button-left` | `mouse-button-right` |
| `mouse-scrollwheel` | `nebula` | `ninja` | `octogon` |
| `page` | `paint-brush` | `paint-bucket` | `parrot` |
| `peanut` | `pencil` | `pencil-square` | `photo-camera` |
| `photo-camera-face` | `photo-camera-face-lightning-bolt` | `photo-camera-slash` | `pig` |
| `pin` | `pin-slash` | `pistachio` | `pumpkin` |
| `react` | `rectangle-cursor` | `rectangle-left-pane-chevron-left` | `rectangle-left-pane-chevron-right` |
| `rectangle-line-divider` | `rectangle-list` | `rectangle-list-pencil` | `rectangle-numbers-counting` |
| `rectangle-person-with-three-horizontal-lines` | `rectangle-play-stacked` | `rectangle-right-pane-chevron-left` | `rectangle-right-pane-chevron-right` |
| `rectangle-two-chevrons-fill-x` | `rectangle-two-chevrons-fill-y` | `rectangle-two-chevrons-fit-x` | `rectangle-two-chevrons-fit-y` |
| `rectangle-two-chevrons-x-axis` | `rectangle-two-chevrons-y-axis` | `roblox-classic` | `rosette-seven-point` |
| `rosette-ten-point` | `ruler` | `sesame-seeds` | `seven-point-rosette` |
| `shield-check` | `shield-lock` | `shrimp` | `signal-exclamation` |
| `small-square-over-dashed-large-square` | `smartphone-portrait` | `square` | `square-arrow-rotate-bottom-left` |
| `square-arrow-rotate-bottom-right` | `square-arrow-rotate-top-left` | `square-arrow-rotate-top-right` | `square-bone` |
| `square-books` | `square-clipping-circle` | `square-corner-line` | `square-corner-line-small` |
| `square-dashed-person-standing` | `square-dots-increasing-size` | `square-dual-arrows-horizontal` | `square-dual-arrows-to-corner` |
| `square-face-emoji` | `square-face-sound` | `square-face-waving-hand` | `square-face-winking` |
| `square-person` | `square-small` | `square-text-alt` | `square-text-esc` |
| `square-text-fix-width` | `square-text-ip` | `square-text-l` | `square-text-r` |
| `square-thick-line-bottom` | `square-thick-line-frame` | `square-thick-line-left` | `square-thick-line-right` |
| `square-thick-line-top` | `square-two-parallel-thick-lines-left-right` | `square-two-parallel-thick-lines-top-bottom` | `stackable-check` |
| `stackable-exclamation` | `stackable-i` | `stackable-star` | `stackable-x` |
| `star` | `star-three-vertical-bars` | `sun` | `sword` |
| `tag` | `tag-arrow-up` | `ten-point-rosette` | `three-box-flowchart` |
| `three-people` | `three-ring-note` | `three-small-squares` | `thumb-down` |
| `thumb-up` | `tilt` | `toggle-left` | `toggle-right` |
| `trash-can` | `triangle` | `triangle-exclamation` | `triple-chevron-large-condense-down` |
| `triple-chevron-large-condensed-up` | `trophy` | `two-bars-x-aligned-center-to-line` | `two-bars-x-aligned-left-to-line` |
| `two-bars-x-aligned-right-to-line` | `two-bars-y-aligned-bottom-to-line` | `two-bars-y-aligned-center-to-line` | `two-bars-y-aligned-top-to-line` |
| `two-carets-bar-horizontal-flip` | `two-carets-bar-vertical-flip` | `two-controllers-curved-arrow-right` | `two-folders` |
| `two-horizontal-bars-dot` | `two-location-pins-connecting-arrow` | `two-people` | `two-people-speech-bubble` |
| `two-rulers-cursor` | `two-sliders-horizontal` | `two-sliders-vertical` | `two-speech-bubbles` |
| `two-squares-arrow-down` | `two-squares-arrow-left` | `two-vertical-bars-dot` | `two-vertical-bars-text-auto-width` |
| `verified-backplate` | `verified-check` | `verified-mono` | `wheat` |
| `wifi-signal-fair` | `wifi-signal-good` | `wifi-signal-poor` | `windows-app-close` |
| `windows-app-fullscreen` | `windows-app-minimize` | `windows-app-restore` | `xr-headset` |

---

## Credits

- Icon names compiled from the BuilderIcons font. The extracted `.ttf` files live in `fonts/` in this repository.
- BuilderIcons is a Roblox font. This repository is an unofficial reference and is not affiliated with Roblox Corporation.
- Usage details based on the community DevForum post [Roblox's secret BuilderIcons font and how to use it](https://devforum.roblox.com/t/robloxs-secret-buildericons-font-and-how-to-use-it/4620737).
