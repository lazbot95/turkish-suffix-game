# Ek Fabrikası — Suffix Assembly Line

A factory/conveyor belt themed interactive activity that teaches Turkish suffix agglutination. A root word enters from the left, travels through suffix stations, and the player taps to attach the correct suffix at each station. Wrong attachment = the machine jams.

Turkish is uniquely suited to this because suffix stacking IS the language.

---

## Concept

Players stand on a virtual factory floor. A conveyor belt carries word blocks through a series of stations. At each station, the belt stops and the player must choose the correct suffix from a set of options. Correct choice triggers a stamping animation — the suffix is pressed onto the word. Wrong choice causes the machine to jam: warning lights flash, the belt shakes and halts. The word grows visually as suffixes stack, making agglutination tangible.

---

## Screens

### 1. Start Screen
- Game title: **EK FABRİKASI** (large, amber/gold, glowing)
- Subtitle: **SUFFIX ASSEMBLY LINE** (spaced uppercase, muted)
- Animated conveyor belt decoration (moving segment lines)
- **Start Game** button (primary, amber border)
- **Settings** button (secondary)

### 2. Game Screen

#### Top Bar
| Left | Center | Right |
|------|--------|-------|
| Settings gear button | Word counter (e.g. "1 / 3") | Score + Streak display |

#### Station Progress Track
- Horizontal row of numbered circles connected by lines
- States: **upcoming** (gray), **active** (amber glow, enlarged), **completed** (green with checkmark)
- Lines between nodes also transition: gray → green as stations complete

#### Word Area (center of screen)
- **Station Label**: e.g. "Station 2: Possessive" — amber badge
- **Hint Box**: lightbulb icon + plain target meaning (e.g. "houses", "our houses", "glasses"). No grammar jargon — just the word the player is trying to build. Visible when hints are enabled in settings
- **Word Display**: horizontal row of morpheme blocks
  - Root morpheme: amber background/border
  - Added suffixes: green background/border, pop-in animation
  - Current empty slot: dashed border, pulsing, shows "?"
- **Word Meaning**: displayed below the word, shows the English translation at the current stage. The part of the English meaning that corresponds to the suffix being added is **colored in accent/amber** to visually connect the Turkish suffix to its English equivalent. Example progression:
  - Root: ev → "house"
  - After -ler: evler → "house**s**" (colored: "s")
  - After -imiz: evlerimiz → "**our** houses" (colored: "our")
  - After -de: evlerimizde → "**in** our houses" (colored: "in")

#### Conveyor Belt (decorative, below word area)
- Dark belt surface with repeating segment lines that scroll horizontally
- Top and bottom metallic rails (gradient)
- Spinning rollers at intervals
- Amber glow effect that flashes on correct answers
- Belt pauses on wrong answers

#### Controls (bottom section)
- **Suffix Buttons**: 2–4 large buttons (configurable) showing suffix options with "-" prefix
  - Hover: lifts up, amber border glow
  - Correct: turns green, scale animation
  - Wrong: turns red, shake animation, then disables
  - Optional meaning label below each suffix (when Show Meanings is on)
- **Timer Bar**: gradient bar (red→amber→green) that drains. Hidden unless timer is enabled
- **Progress Info**: "Progress: 3 / 7 stations"

### 3. Complete Screen
- Title: "Level Complete!" with stars
- 2×2 result grid:
  - Score (total points)
  - Accuracy (correct / total attempts as %)
  - Best Streak (longest consecutive correct)
  - Words Built (count)
- **Next Level** button (primary)
- **Retry** button (secondary)

---

## Game Mechanics

### Flow
1. Game starts → first word's root appears on belt at Station 1
2. Belt animates, word stops at active station
3. Suffix options appear as buttons
4. Player picks a suffix:
   - **Correct**: suffix stamped onto word, belt advances to next station
   - **Wrong**: machine jams, button disables, player retries from remaining options
5. After all stations for a word → celebrate, show final word + meaning
6. Next word loads (or level completes if all words done)

### Scoring
| Event | Points |
|-------|--------|
| Correct on first try | +100 |
| Correct with active streak (3+) | +150 |
| Wrong answer | streak resets to 0 |
| Timer runs out | streak resets, station reloads |

### Correct Answer Effects
- Button flashes green
- Suffix morpheme pops into the word display
- Belt glow flashes amber
- Score popup floats up ("+100" or "+150")
- Station node turns green with checkmark
- Belt resumes, word advances

### Wrong Answer (Machine Jam) Effects
- Button flashes red and shakes
- Warning lights (3 red circles) flash at top of factory
- Entire factory area shakes (CSS shake animation)
- Conveyor belt pauses (animation freeze)
- Streak resets to 0
- After ~0.8s: jam clears, wrong button stays disabled, player retries

### Word Completion Effects
- All station nodes green
- Word display plays celebration animation (scale + rotate wiggle)
- Final meaning shown below word
- Brief pause (1.6s) before next word loads

---

## Settings

Accessible from both the start screen and in-game via gear icon. Slides in as a right-side panel with backdrop blur.

### Difficulty Preset
Segmented control: **Easy** / **Medium** / **Hard**

Selecting a preset auto-configures all settings below:

| Setting | Easy | Medium | Hard |
|---------|------|--------|------|
| Number of Choices | 2 | 3 | 4 |
| Show Hints | On | On | Off |
| Show Meanings | On | Off | Off |
| Timer | Off | Off | On |
| Belt Speed | Slow | Normal | Fast |

Individual settings can still be adjusted after picking a preset.

### Individual Settings

| Setting | Type | Description |
|---------|------|-------------|
| **Number of Choices** | Segmented (2/3/4) | How many suffix options per station |
| **Show Hints** | Toggle | Grammar tips shown at each station |
| **Show Meanings** | Toggle | Suffix translations shown on buttons |
| **Show Target** | Toggle | Reveals the final word being built |
| **Enable Timer** | Toggle | Adds time pressure per station |
| **Belt Speed** | Segmented (Slow/Normal/Fast) | Controls conveyor belt animation speed |

### Timer Durations by Difficulty
- Easy: 15 seconds per station
- Medium: 10 seconds per station
- Hard: 7 seconds per station

---

## Visual Design

### Theme
Industrial factory — dark, warm, mechanical. Think: clean modern game UI with factory accents, not literal grimy factory.

### Color Palette
| Token | Value | Usage |
|-------|-------|-------|
| Background | `#0d1117` | Main background |
| Background 2 | `#161b22` | Cards, top bar, controls |
| Background 3 | `#21262d` | Buttons, hover states |
| Border | `#30363d` | Subtle borders |
| Accent | `#f0a030` | Amber/gold — titles, active states, highlights |
| Accent Glow | `rgba(240,160,48,.25)` | Glow effects |
| Success | `#3fb950` | Correct answers, completed stations |
| Danger | `#f85149` | Wrong answers, warning lights |
| Text | `#e6edf3` | Primary text |
| Text Secondary | `#8b949e` | Labels, descriptions |
| Belt | `#1a1f29` | Conveyor belt surface |

### Typography
- Font: System UI stack (`-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif`)
- Title: 28–42px, weight 800, letter-spacing 3px
- Word morphemes: 22–32px, weight 700
- UI labels: 12–14px, weight 600, uppercase, letter-spacing 1–2px
- Body text: 14–16px

### Key Animations
- `belt-scroll`: repeating background-position shift (conveyor movement)
- `spin`: roller rotation (synced with belt speed)
- `pop-in`: scale 0→1 with overshoot (suffix appearing)
- `pulse-border`: border color oscillation (empty suffix slot)
- `shake`: horizontal jitter (wrong answer / machine jam)
- `float-up`: translate up + fade out (score popup)
- `flash-red`: opacity + box-shadow pulse (warning lights)
- `celebrate`: scale + slight rotation wiggle (word completion)

### Responsive Breakpoints
| Width | Adjustments |
|-------|-------------|
| > 768px | Default desktop layout, max-width 820px |
| ≤ 480px | Compact padding, smaller station nodes, smaller suffix buttons |

---

## Data Structure

Content is organized as levels → words → stations. This structure is designed for easy content addition.

```
LEVELS[] → Level
  ├── id: number
  └── words[] → Word
        ├── root: string              (e.g. "ev")
        ├── rootMeaning: string       (e.g. "house")
        ├── stations[] → Station
        │     ├── category: string    (e.g. "Plural", "Possessive", "Case")
        │     ├── hint: string        (plain target meaning, e.g. "houses", "our houses")
        │     ├── correct: string     (the right suffix, e.g. "ler")
        │     ├── options: string[]   (all possible choices including correct)
        │     └── meaningParts[]      (English meaning with highlighted suffix equivalent)
        │           ├── text: string  (e.g. "our")
        │           └── highlight: bool (true = this part maps to the current suffix)
        ├── finalWord: string         (e.g. "evlerimizde")
        └── finalMeaning: string      (e.g. "in our houses")
```

### Example Entry
```json
{
  "root": "ev",
  "rootMeaning": "house",
  "stations": [
    {
      "category": "Plural",
      "hint": "houses",
      "correct": "ler",
      "options": ["ler", "lar", "lık", "sız"],
      "meaningParts": [
        { "text": "house", "highlight": false },
        { "text": "s", "highlight": true }
      ]
    },
    {
      "category": "Possessive",
      "hint": "our houses",
      "correct": "imiz",
      "options": ["imiz", "ımız", "ünüz", "leri"],
      "meaningParts": [
        { "text": "our ", "highlight": true },
        { "text": "houses", "highlight": false }
      ]
    },
    {
      "category": "Case",
      "hint": "in our houses",
      "correct": "de",
      "options": ["de", "da", "den", "dan"],
      "meaningParts": [
        { "text": "in ", "highlight": true },
        { "text": "our houses", "highlight": false }
      ]
    }
  ],
  "finalWord": "evlerimizde",
  "finalMeaning": "in our houses"
}
```

### Meaning Display Behavior

At each station, the English meaning updates to show the word's meaning *at that stage*. The portion that maps to the suffix being added is rendered in the **accent color (amber)**, while the rest stays in the default text color.

Visual example of the progression:

| Stage | Turkish | English Display |
|-------|---------|-----------------|
| Root | ev | house |
| +ler | evler | house**s** |
| +imiz | evlerimiz | **our** houses |
| +de | evlerimizde | **in** our houses |

The bold/colored parts show the player exactly what their suffix choice means in English — creating a direct visual link between the Turkish suffix and its English equivalent.

---

## Keyboard Support

| Key | Action |
|-----|--------|
| `1` | Select first suffix option |
| `2` | Select second suffix option |
| `3` | Select third suffix option |
| `4` | Select fourth suffix option |

---

## Content Plan (to be developed)

### Suffix Categories to Cover
- **Plural**: -ler / -lar
- **Possessive**: -im, -in, -i, -imiz, -iniz, -leri (and back-vowel variants)
- **Case**: nominative, accusative (-ı/-i), dative (-a/-e), locative (-da/-de), ablative (-dan/-den)
- **Derivational**: -lık/-lik, -cı/-ci, -sız/-siz, -lı/-li
- **Tense**: -yor, -acak/-ecek, -dı/-di, -mış/-miş
- **Negation**: -ma/-me
- **Question**: mı/mi/mu/mü

### Difficulty Progression
- **Level 1**: 2-station words, common nouns, basic suffixes (plural + case)
- **Level 2**: 3-station words, mixed noun/verb roots, possessives
- **Level 3**: 3–4 station words, verb conjugation chains
- **Level 4+**: Complex agglutination (4+ suffixes), tense + negation + question stacking

---

## Technical Notes

- Single HTML file, no dependencies — all CSS and JS inline
- No framework — vanilla JavaScript with simple state management
- Settings persist in-memory per session (could add localStorage later)
- Suffix choices always include the correct answer (shuffled randomly among distractors)
- Responsive design with mobile-first considerations
- All animations use CSS keyframes for performance
- Touch-friendly button sizes (minimum ~68px on mobile)
