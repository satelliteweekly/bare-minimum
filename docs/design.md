# Design system: pencil-pastel marbles

The look: **a hand-drawn sketchbook**. Cream paper, ink lines with a slight wobble, and pastel fills hatched like coloured pencil. The tone is calm, warm and a little playful, never gym-bro. The reference is `docs/showcase/bare-minimum-marbles-showcase.png`, and the source of truth is `index.html`.

## Colour

| Token | Hex | Use |
|---|---|---|
| `--bg` | `#FBF6EC` | Cream paper background |
| `--ink` | `#2F2C36` | Text, outlines, dark buttons |
| `--sub` | `#5F5967` | Secondary text |
| `--card` | `#FFFDF8` | Cards and sheets |
| `--line` | `#E3DACB` | Hairlines, borders |
| `--em` | `#D9785C` | Ember: main call to action, the full stop in the wordmark, handwritten accents |
| `--gold` | `#D6AE3C` | Shiny marbles, PRs |
| `--sage` | `#4F8A49` | "Lid on" ticks, success |

**Marble pastels.** Each is drawn as a fill plus a pencil hatch at 38°, with the hatch line at 75% opacity.

| Name | Fill | Hatch |
|---|---|---|
| peach | `#F6C4AE` | `#D9785C` |
| blue | `#C8DCF1` | `#6D9DD0` |
| butter | `#F8E7AA` | `#D6AE3C` |
| lilac | `#DDD0EF` | `#9A80CC` |
| sage | `#CFE3C2` | `#6FA368` |

**Muscle colours:**
- Chest: peach
- Back: blue
- Shoulders: butter
- Arms: lilac
- Core: sage
- Legs: peach
- Glutes: blue

## Type

- **Fraunces** for headings and the wordmark, with `font-variation-settings: 'SOFT' 100, 'opsz' 144`. The wordmark is italic: "bare minimum" plus an ember full stop.
- **Inter Tight** for UI and body text, weights 400–700.
- **Caveat** for handwritten notes, tips and asides ("quick sense check", "whatever you pick, we start small").

## Texture (SVG filters)

- **`wob`:** a small displacement on outlines so lines look hand-drawn.
- **`cr`:** a crayon or grain mask for soft fills, such as the blob behind exercise art.
- **Hatch patterns:** `h-peach`, `h-blue`, `h-butter`, `h-lilac`, `h-sage`.

## The jar and the marble

**Jar**
- A hand-drawn glass jar outline. A red dashed line marks the "4 marbles" level.
- When full, a coloured lid pops on and the label reads "lid on ✓". Otherwise it reads "x to go".

**Marbles**
- **Normal:** a hatched pastel circle with an ink outline.
- **Shiny:** gold, with a small star, plus sparkles and a chime when it drops.
- **Small:** a smaller marble, used for bare-minimum sets.
- Marbles stack two per row with a slight jitter, like a real pile.

**Motion and sound**
- The marble flies from the set preview into its jar along an arc (about 0.7 s), then lands with a clink.
- The lid pops when the fourth marble lands.
- The demo synthesises a clink, a chime, a pop and a tick with WebAudio, plus phone vibration.

## Components

- **Cards:** card background, 1.5 px line border, 22–24 px radius.
- **Buttons:** pill-shaped and 54 px tall. Ink for primary, ember for "go" moments, and an outline style for secondary.
- **Chips and option cards:** a tinted pastel fill when selected, with an ink tick in a circle.
- **Bottom sheets:** the jar detail and "Short on time?", with a grab handle and a close (×) button.
- **Nav:** Plan · Shelf · *raised round home button* · Learn · Us.
- **Setup:** a back arrow and progress dots at the top.
- **Session progress:** a segmented bar, plus a mini strip of all seven jars with the target jar highlighted.

## Voice

- Short, kind, plain. Gently funny. Never shouty, never guilt.
- Examples:
  - "The least you can do. That still works."
  - "Small is what sticks."
  - "A small session today beats a perfect one that never happens."
  - "Need to stop? What you've done already counts."
- A sense check, not a lecture: "5 days is a big jump from zero."
- British English. Numbers as digits ("2 × 20 min").
