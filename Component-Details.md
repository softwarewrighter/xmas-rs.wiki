# Component Details

This page provides an in-depth look at each component, enum, and function in the xmas-rs application.

## Table of Contents

- [Enums](#enums)
  - [LightColor](#lightcolor-enum)
  - [ImageShape](#imageshape-enum)
  - [SelectionMode](#selectionmode-enum)
  - [ColorMode](#colormode-enum)
  - [AnimationMode](#animationmode-enum)
  - [ViewMode](#viewmode-enum)
- [Components](#components)
  - [ChainLight Component](#chainlight-component)
  - [App Component](#app-component)
- [State Management](#state-management)
- [Event Handlers](#event-handlers)
- [Rendering Logic](#rendering-logic)
- [CSS Components](#css-components)

---

## Enums

### LightColor Enum

**Location**: `src/main.rs` (lines 25-89)

#### Purpose

Represents the 8 festive colors available for Christmas lights.

#### Definition

```rust
#[derive(Clone, PartialEq, Copy, Debug)]
pub enum LightColor {
    Red,
    Green,
    White,
    Yellow,
    Blue,
    Purple,
    Orange,
    Pink,
}
```

#### Methods

**`as_class(&self) -> &'static str`**

Converts the enum variant to a CSS class name.

**`as_rgb(&self) -> &'static str`**

Returns the hex color code for SVG fill replacement.

| Color | CSS Class | RGB Code |
|-------|-----------|----------|
| Red | red | #ff0000 |
| Green | green | #00cc00 |
| White | white | #ffffff |
| Yellow | yellow | #ffdd00 |
| Blue | blue | #0088ff |
| Purple | purple | #aa00ff |
| Orange | orange | #ff8800 |
| Pink | pink | #ff66cc |

**`all() -> Vec<LightColor>`**

Returns all color variants for iteration.

**`name(&self) -> &str`**

Returns the display name for UI dropdowns.

---

### ImageShape Enum

**Location**: `src/main.rs` (lines 91-163)

#### Purpose

Represents the 13 unique Christmas light shapes available.

#### Definition

```rust
#[derive(Clone, PartialEq, Copy, Debug)]
pub enum ImageShape {
    Stocking,
    XmasTree,
    Snowman,
    Star,
    Reindeer,
    Snowflake,
    Lightbulb,
    Icicle,
    CandyCane,
    Ornament,
    Snowman2,
    SantaSleigh,
    Wreath,
}
```

#### Methods

**`all() -> Vec<ImageShape>`**

Returns all shapes in alphabetical order by display name.

**`name(&self) -> &str`**

Returns the human-readable name for UI display.

**`svg_content(&self) -> &'static str`**

Returns the embedded SVG content for the shape (loaded via `include_str!` at compile time).

#### Shape to SVG Mapping

| Shape | Display Name | SVG File |
|-------|--------------|----------|
| CandyCane | Candy Cane | candy-cane.svg |
| XmasTree | Christmas Tree | xmas-tree.svg |
| Icicle | Icicle | icicle.svg |
| Lightbulb | Light Bulb | lightbulb.svg |
| Ornament | Ornament | ornament.svg |
| Reindeer | Reindeer | reindeer.svg |
| SantaSleigh | Santa's Sleigh | santa-sleigh.svg |
| Snowflake | Snowflake | snowflake-1.svg |
| Snowman | Snowman | snowman.svg |
| Snowman2 | Snowman 2 | snowman-2.svg |
| Star | Star | star.svg |
| Stocking | Stocking | stocking.svg |
| Wreath | Wreath | xmas-wreath.svg |

---

### SelectionMode Enum

**Location**: `src/main.rs` (lines 165-186)

#### Purpose

Controls how images are selected to fill the light chain positions.

#### Definition

```rust
#[derive(Clone, PartialEq, Copy)]
pub enum SelectionMode {
    Repeat1,  // 1 image repeated 8 times
    Repeat2,  // 2 images alternating
    Repeat3,  // 3 images repeating
    Repeat4,  // 4 images repeating
    Manual8,  // 8 images selected manually
    Random8,  // 8 random images
}
```

#### Selection Patterns

```mermaid
flowchart TD
    subgraph Repeat1[Repeat1 - 1 Image]
        R1[A A A A A A A A]
    end

    subgraph Repeat2[Repeat2 - 2 Images]
        R2[A B A B A B A B]
    end

    subgraph Repeat4[Repeat4 - 4 Images]
        R4[A B C D A B C D]
    end

    subgraph Manual8[Manual8 - 8 Images]
        M8[A B C D E F G H]
    end
```

---

### ColorMode Enum

**Location**: `src/main.rs` (lines 188-206)

#### Purpose

Determines how colors are applied to the light chain.

#### Definition

```rust
#[derive(Clone, PartialEq, Copy)]
pub enum ColorMode {
    PerImage,    // Each position has its own color
    AllSame,     // All images same color
    Alternating, // Even/odd alternate between two colors
    Rainbow,     // Cycle through all colors
    RepeatMatch, // Repeated images get same color
}
```

#### Color Application Logic

```mermaid
flowchart TD
    INPUT[Chain of Shapes] --> MODE{ColorMode?}

    MODE -->|Rainbow| RAINBOW[Cycle through 8 colors]
    MODE -->|PerImage| PER[Each position gets indexed color]
    MODE -->|AllSame| SAME[All get primary_color]
    MODE -->|Alternating| ALT[Even: primary, Odd: secondary]
    MODE -->|RepeatMatch| MATCH[Same shape = same color]

    RAINBOW --> OUTPUT[Colored Chain]
    PER --> OUTPUT
    SAME --> OUTPUT
    ALT --> OUTPUT
    MATCH --> OUTPUT
```

---

### AnimationMode Enum

**Location**: `src/main.rs` (lines 208-230)

#### Purpose

Controls the animation effect applied to the lights.

#### Definition

```rust
#[derive(Clone, PartialEq, Copy)]
pub enum AnimationMode {
    Solid,    // Always on
    Blink,    // Classic blink
    Fade,     // Fade in and out
    Sequence, // Lights turn on/off in sequence
    Wave,     // Color wave through lights
    Chase,    // Chasing pattern
}
```

#### Animation Details

| Mode | CSS Class | Duration Multiplier | Delay Pattern |
|------|-----------|---------------------|---------------|
| Solid | anim-solid | N/A | None |
| Blink | anim-blink | 1x | index % 4 * 250ms |
| Fade | anim-fade | 1x | index % 4 * 250ms |
| Sequence | anim-sequence | 8x | index * 150ms |
| Wave | anim-wave | 2x | index * 150ms |
| Chase | anim-chase | 4x | index * 150ms |

---

### ViewMode Enum

**Location**: `src/main.rs` (lines 232-245)

#### Purpose

Controls which view is displayed to the user.

#### Definition

```rust
#[derive(Clone, PartialEq, Copy)]
pub enum ViewMode {
    Settings,  // Configuration UI with 8 light preview
    Demo,      // Full frame display with 40 lights
}
```

---

## Components

### ChainLight Component

**Location**: `src/main.rs` (lines 247-322)

#### Purpose

Renders a single animated light with dynamic SVG coloring.

#### Props

```rust
#[derive(Properties, PartialEq)]
struct ChainLightProps {
    shape: ImageShape,
    color: LightColor,
    index: usize,
    animation_mode: AnimationMode,
    speed: i32,
    is_playing: bool,
    #[prop_or(0)]
    rotation: i32,  // For side lights in demo mode
}
```

#### Rendering Flow

```mermaid
flowchart TD
    PROPS[ChainLightProps] --> COLOR[Get color RGB]
    PROPS --> SVG[Get SVG content]

    COLOR --> REPLACE[Replace fill=#000000 with color]
    SVG --> REPLACE

    REPLACE --> STYLED[Apply animation class]
    STYLED --> DELAY[Calculate animation delay]
    DELAY --> DURATION[Map speed to duration]

    DURATION --> RENDER[Render div with SVG]

    RENDER --> OUTPUT[Animated Light Element]
```

#### CSS Variables Set

- `--anim-delay`: Staggered delay based on index
- `--anim-duration`: Speed-based duration (500ms to 2000ms)

---

### App Component

**Location**: `src/main.rs` (lines 329-1007)

#### Purpose

Main application component managing all state and UI rendering.

#### State Variables

```mermaid
graph TD
    subgraph ViewState[View State]
        VIEW_MODE[view_mode: ViewMode]
        MESSAGE[christmas_message: String]
    end

    subgraph ChainConfig[Chain Configuration]
        SELECTION[selection_mode: SelectionMode]
        COLOR_MODE[color_mode: ColorMode]
        ANIMATION[animation_mode: AnimationMode]
        IMAGES[selected_images: Vec of ImageShape]
    end

    subgraph ColorConfig[Color Configuration]
        PRIMARY[primary_color: LightColor]
        SECONDARY[secondary_color: LightColor]
    end

    subgraph PlaybackState[Playback State]
        SPEED[speed: i32]
        PLAYING[is_playing: bool]
        SEED[random_seed: usize]
    end
```

#### Component Lifecycle

```mermaid
sequenceDiagram
    participant Main
    participant Renderer
    participant App
    participant State
    participant DOM

    Main->>Renderer: Create Yew Renderer
    Renderer->>App: Mount Component
    App->>State: Initialize all use_state hooks
    App->>App: Create all callbacks
    App->>DOM: Render initial Settings view

    loop User Interactions
        DOM->>App: User event
        App->>State: Update relevant state
        State->>App: Trigger re-render
        App->>DOM: Update view
    end
```

---

## State Management

### Initial State Values

| State | Type | Initial Value |
|-------|------|---------------|
| view_mode | ViewMode | Settings |
| christmas_message | String | "Merry Christmas!" |
| selection_mode | SelectionMode | Repeat4 |
| color_mode | ColorMode | Rainbow |
| animation_mode | AnimationMode | Fade |
| speed | i32 | 3 |
| is_playing | bool | true |
| selected_images | Vec | [Stocking, XmasTree, Snowman, Star, Reindeer, Snowflake, Lightbulb, Icicle] |
| primary_color | LightColor | Red |
| secondary_color | LightColor | Green |
| random_seed | usize | 42 |

### Chain Building Logic

```mermaid
flowchart TD
    START[Build Chain] --> MODE{SelectionMode?}

    MODE -->|Repeat1| R1[8x first image]
    MODE -->|Repeat2| R2[Alternate first 2 images]
    MODE -->|Repeat3| R3[Cycle first 3 images]
    MODE -->|Repeat4| R4[Cycle first 4 images]
    MODE -->|Manual8| M8[Use all 8 selected]
    MODE -->|Random8| RND[Generate 8 random]

    R1 --> COLORS[Apply ColorMode]
    R2 --> COLORS
    R3 --> COLORS
    R4 --> COLORS
    M8 --> COLORS
    RND --> COLORS

    COLORS --> CHAIN[Vec of ImageShape and LightColor tuples]
```

---

## Event Handlers

### View Mode Change

```mermaid
sequenceDiagram
    User->>Select: Change view mode
    Select->>on_view_mode_change: Trigger callback
    on_view_mode_change->>view_mode: Set new mode
    view_mode->>App: Trigger re-render
    App->>DOM: Show Settings or Demo view
```

### Selection Mode Change

Updates `selection_mode` state, which triggers chain rebuilding on next render.

### Color Mode Change

Updates `color_mode` state, affecting how colors are applied to the chain.

### Animation Mode Change

Updates `animation_mode` state, changing the CSS class applied to each ChainLight.

### Speed Change

```rust
// Speed validation and update
if let Ok(value) = input.value().parse::<i32>() {
    if (1..=5).contains(&value) {
        speed.set(value);
    }
}
```

### Image Selection

Each image slot (0-7) has its own change handler created via `make_image_change_handler(slot)`.

---

## Rendering Logic

### Settings View

Renders:
- 8 ChainLight components in a row
- Control panel with all configuration options
- Message input for demo mode

### Demo View

Renders a rectangular frame of 40 lights:
- **Top row**: 15 lights (indices 0-14)
- **Right column**: 5 lights (indices 15-19), rotated -90°
- **Bottom row**: 15 lights (indices 20-34), rotated 180°
- **Left column**: 5 lights (indices 35-39), rotated 90°
- **Center**: Christmas message with glow effect

```mermaid
graph TD
    subgraph DemoFrame[Demo Frame Layout]
        TOP[Top: 15 lights]
        LEFT[Left: 5 lights]
        CENTER[Message]
        RIGHT[Right: 5 lights]
        BOTTOM[Bottom: 15 lights]
    end

    TOP --- LEFT
    TOP --- RIGHT
    LEFT --- CENTER
    RIGHT --- CENTER
    LEFT --- BOTTOM
    RIGHT --- BOTTOM
```

---

## CSS Components

### Animation Keyframes

#### @keyframes blink
```css
0%, 49% { opacity: 1; transform: scale(1); }
50%, 100% { opacity: 0.2; transform: scale(0.9); }
```

#### @keyframes fade
```css
0%, 100% { opacity: 0.3; transform: scale(0.95); }
50% { opacity: 1; transform: scale(1); }
```

#### @keyframes sequence
```css
0%, 10% { opacity: 1; transform: scale(1); }
12.5%, 100% { opacity: 0.2; transform: scale(0.9); }
```

#### @keyframes wave
```css
0%, 100% { opacity: 0.4; transform: scale(0.95); filter: brightness(0.6); }
25% { opacity: 1; transform: scale(1.05); filter: brightness(1.3); }
50% { opacity: 0.7; transform: scale(1); filter: brightness(1); }
```

#### @keyframes chase
```css
0%, 20% { opacity: 1; transform: scale(1.1); }
25%, 95% { opacity: 0.3; transform: scale(0.9); }
100% { opacity: 1; transform: scale(1.1); }
```

### Color Glow Effects

Each color has a corresponding drop-shadow filter:

```css
.chain-light.red {
    filter: drop-shadow(0 0 25px #ff0000)
            drop-shadow(0 0 50px rgba(255, 0, 0, 0.7));
}
```

### Paused State

```css
.chain-light.paused {
    animation-play-state: paused !important;
    opacity: 0.3 !important;
    filter: grayscale(50%) !important;
}
```

---

**Related Pages**:
- [[Architecture]] - High-level system architecture
- [[Build-and-Deployment]] - Build and deployment process
- [[Home]] - Wiki home page
