# D277 Skill: Design Themes

> 5 pre-built color/font themes. Pick one and replace the placeholders in style.css.

---

## Theme 1: Clean Modern (Default)

Best for: Any state. Neutral, professional, safe choice.

```
TEXT_COLOR:      #333333
BG_COLOR:        #ffffff
HEADING_COLOR:   #1a1a2e
PRIMARY_COLOR:   #16213e
PRIMARY_DARK:    #0f1729
ACCENT_COLOR:    #e94560
BORDER_COLOR:    #d0d0d0
STRIPE_COLOR:    #f5f5f5
SIDEBAR_BG:      #f0f4f8
INFO_BG:         #eef2f7
FOOTER_BG:       #1a1a2e
FOOTER_TEXT:     #cccccc
FOOTER_LINK:     #e94560
Font stack:      'Segoe UI', Tahoma, Geneva, Verdana, sans-serif
```

---

## Theme 2: Earth Tones

Best for: Western/Southern states, nature-heavy states (Colorado, Montana, Oregon, etc.)

```
TEXT_COLOR:      #3d3229
BG_COLOR:        #faf8f5
HEADING_COLOR:   #5c4033
PRIMARY_COLOR:   #6b4f3a
PRIMARY_DARK:    #4a3628
ACCENT_COLOR:    #c17f3e
BORDER_COLOR:    #d4c5b2
STRIPE_COLOR:    #f3ede4
SIDEBAR_BG:      #ede5d8
INFO_BG:         #f5efe6
FOOTER_BG:       #3d3229
FOOTER_TEXT:     #c4b5a0
FOOTER_LINK:     #c17f3e
Font stack:      Georgia, 'Times New Roman', Times, serif
```

---

## Theme 3: Bold & Dark

Best for: Tech-forward states (California, Washington), urban-focused selections.

```
TEXT_COLOR:      #e0e0e0
BG_COLOR:        #121212
HEADING_COLOR:   #ffffff
PRIMARY_COLOR:   #1e88e5
PRIMARY_DARK:    #1565c0
ACCENT_COLOR:    #ff6d00
BORDER_COLOR:    #333333
STRIPE_COLOR:    #1a1a1a
SIDEBAR_BG:      #1e1e1e
INFO_BG:         #1c2833
FOOTER_BG:       #0a0a0a
FOOTER_TEXT:     #888888
FOOTER_LINK:     #1e88e5
Font stack:      'Segoe UI', 'Helvetica Neue', Arial, sans-serif
```

**Note:** With dark themes, ensure sufficient color contrast for accessibility. Text on dark backgrounds should be light enough to read easily.

---

## Theme 4: Coastal Blue

Best for: Coastal/ocean states (Florida, Hawaii, Maine, California, etc.)

```
TEXT_COLOR:      #2c3e50
BG_COLOR:        #ffffff
HEADING_COLOR:   #1a5276
PRIMARY_COLOR:   #2980b9
PRIMARY_DARK:    #1f6f9f
ACCENT_COLOR:    #e67e22
BORDER_COLOR:    #bdc3c7
STRIPE_COLOR:    #ebf5fb
SIDEBAR_BG:      #d6eaf8
INFO_BG:         #eaf2f8
FOOTER_BG:       #1a5276
FOOTER_TEXT:     #aed6f1
FOOTER_LINK:     #e67e22
Font stack:      'Trebuchet MS', 'Lucida Grande', 'Lucida Sans', sans-serif
```

---

## Theme 5: State Colors (Custom)

Build a theme from the state's official colors. Most states have official colors tied to their flag or seal.

**How to use:**
1. Search "[State name] official colors hex code"
2. Use the primary state color as `PRIMARY_COLOR`
3. Derive darker/lighter shades for the other values
4. Keep text readable (dark text on light background or vice versa)

**Example — Texas:**
```
PRIMARY_COLOR:   #002868  (blue from Texas flag)
ACCENT_COLOR:    #BF0A30  (red from Texas flag)
BG_COLOR:        #ffffff
```

**Example — Oregon:**
```
PRIMARY_COLOR:   #002D62  (navy from Oregon flag)
ACCENT_COLOR:    #C59217  (gold from Oregon flag)
BG_COLOR:        #ffffff
```

---

## How to Apply a Theme

1. Choose a theme above
2. Open `style.css`
3. Find-and-replace each `[PLACEHOLDER]` with the corresponding value
4. Preview in a browser and adjust if needed

| Placeholder in CSS | Replace with |
|---|---|
| `[TEXT_COLOR]` | Theme's TEXT_COLOR value |
| `[BG_COLOR]` | Theme's BG_COLOR value |
| `[HEADING_COLOR]` | Theme's HEADING_COLOR value |
| `[PRIMARY_COLOR]` | Theme's PRIMARY_COLOR value |
| `[PRIMARY_DARK]` | Theme's PRIMARY_DARK value |
| `[ACCENT_COLOR]` | Theme's ACCENT_COLOR value |
| `[BORDER_COLOR]` | Theme's BORDER_COLOR value |
| `[STRIPE_COLOR]` | Theme's STRIPE_COLOR value |
| `[SIDEBAR_BG]` | Theme's SIDEBAR_BG value |
| `[INFO_BG]` | Theme's INFO_BG value |
| `[FOOTER_BG]` | Theme's FOOTER_BG value |
| `[FOOTER_TEXT]` | Theme's FOOTER_TEXT value |
| `[FOOTER_LINK]` | Theme's FOOTER_LINK value |
