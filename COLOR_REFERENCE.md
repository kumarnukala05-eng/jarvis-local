# 🎨 JARVIS UI - Color & Design Reference

## Official Color Palette

### Avengers Age of Ultron - Jarvis Theme

```
┌─────────────────────────────────────────────────────────────┐
│ PRIMARY GOLD                                               │
│ #d4af37 - RGB(212, 175, 55)                               │
│ Used: Text, borders, accents, backgrounds (10% opacity)   │
│ Hex Visual: ████████████████████████████████              │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│ BRIGHT GOLD                                                │
│ #ffd700 - RGB(255, 215, 0)                                │
│ Used: User messages, highlights, interactive states       │
│ Hex Visual: ████████████████████████████████              │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│ DARK NAVY BASE                                             │
│ #0a1428 - RGB(10, 20, 40)                                 │
│ Used: Primary background                                  │
│ Hex Visual: ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓              │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│ VERY DARK NAVY                                             │
│ #050810 - RGB(5, 8, 16)                                   │
│ Used: Vignette effect, deep shadows                       │
│ Hex Visual: ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░              │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│ PURE BLACK                                                 │
│ #000000 - RGB(0, 0, 0)                                    │
│ Used: Final vignette layer                                │
│ Hex Visual: ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░              │
└─────────────────────────────────────────────────────────────┘
```

---

## Component Color Usage

### Message Bubbles
```
AI Message (Left)
├─ Background: rgba(212, 175, 55, 0.08) → rgba(10, 20, 40, 0.04)
├─ Border: rgba(212, 175, 55, 0.5) 4px left
├─ Text: #d4af37 (standard gold)
└─ Shadow: rgba(0, 0, 0, 0.4) outer + rgba(212, 175, 55, 0.1) inset

User Message (Right)
├─ Background: rgba(212, 175, 55, 0.1) → rgba(10, 20, 40, 0.02)
├─ Border: rgba(212, 175, 55, 0.7) 4px left
├─ Text: #ffd700 (bright gold)
└─ Shadow: rgba(0, 0, 0, 0.4) outer + rgba(212, 175, 55, 0.1) inset
```

### Buttons

#### Icon Button (Settings, Volume)
```
State: Idle
├─ Background: linear-gradient(135deg, rgba(212, 175, 55, 0.1), rgba(212, 175, 55, 0.05))
├─ Border: 2px rgba(212, 175, 55, 0.3)
├─ Color: #d4af37
└─ Glow: 0 0 15px rgba(212, 175, 55, 0.1)

State: Hover
├─ Background: linear-gradient(135deg, rgba(212, 175, 55, 0.2), rgba(212, 175, 55, 0.1))
├─ Border: 2px rgba(212, 175, 55, 0.6)
├─ Color: #d4af37
├─ Glow: 0 0 30px rgba(212, 175, 55, 0.3)
└─ Transform: scale(1.08)

State: Active
├─ Transform: scale(0.95)
└─ Glow: 0 0 10px rgba(212, 175, 55, 0.1)
```

#### Microphone Button
```
State: Idle
├─ Background: radial-gradient(circle at 30% 30%, rgba(212, 175, 55, 0.15), rgba(212, 175, 55, 0.05))
├─ Border: 2px rgba(212, 175, 55, 0.4)
├─ Color: #ffd700
└─ Glow: 0 0 30px rgba(212, 175, 55, 0.2)

State: Hover
├─ Background: radial-gradient(circle at 30% 30%, rgba(212, 175, 55, 0.25), rgba(212, 175, 55, 0.1))
├─ Border: 2px rgba(212, 175, 55, 0.7)
├─ Color: #ffd700
├─ Glow: 0 0 50px rgba(212, 175, 55, 0.4)
└─ Transform: scale(1.1)

State: Listening (Animated)
├─ Border: 2px rgba(212, 175, 55, 0.8)
├─ Glow (0%): 0 0 30px rgba(212, 175, 55, 0.3), scale(1)
├─ Glow (50%): 0 0 70px rgba(212, 175, 55, 0.5), scale(1.15)
└─ Duration: 1s infinite
```

---

## Layout & Spacing

### Main Grid
```
┌─────────────────────────────────────────────────────────────┐
│                    HOLOGRAPHIC BACKDROP                    │
│              (60px grid, scanlines, flicker)               │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│                   [ARC REACTOR - CENTER]                   │
│                      (240x240px SVG)                       │
│                                                             │
├─────────────────────────────────────────────────────────────┤
│                   HUD MESSAGES DISPLAY                     │
│                 (85% width, max 1000px)                    │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│              CONTROL PANEL (3 sections)                    │
│        [Settings]    [Microphone]    [Volume] [Test]      │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Spacing Reference
```
Gap (Controls):        30px
Gap (Sections):        16px
Icon Buttons:          44x44px
Microphone:            70x70px
Message Padding:       14px 18px
Modal Padding:         32px
Border Radius:         2-3px (sharp angles, technical)
```

---

## Font Usage

### Typography Scale

```
┌─────────────────────────────────────────────────────────────┐
│ HEADING (Modal Title)                                      │
│ Font: Orbitron (700)                                       │
│ Size: 18px / Letter-spacing: 3px                           │
│ Color: #ffd700 (Bright Gold)                               │
│ Text: "JARVIS SETTINGS"                                    │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│ LABEL (Input Fields)                                       │
│ Font: Orbitron (700)                                       │
│ Size: 11px / Letter-spacing: 2px                           │
│ Color: #d4af37 (Primary Gold)                              │
│ Text: "VOICE NAME"                                         │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│ BUTTON TEXT                                                │
│ Font: Orbitron (700)                                       │
│ Size: 12px / Letter-spacing: 1px                           │
│ Color: #ffd700 (Bright Gold)                               │
│ Text: "SEND TEST"                                          │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│ BODY TEXT (Messages)                                       │
│ Font: Space Mono (400)                                     │
│ Size: 13-14px / Line-height: 1.6                           │
│ Color: #d4af37 (AI) / #ffd700 (User)                       │
│ Text: "How can I assist you today?"                        │
└─────────────────────────────────────────────────────────────┘
```

---

## Shadow & Glow System

### Box Shadows (3 Types)

#### 1. Subtle Glow (Idle)
```css
box-shadow: 0 0 15px rgba(212, 175, 55, 0.1), 
            inset 0 0 10px rgba(212, 175, 55, 0.05);
```

#### 2. Medium Glow (Hover)
```css
box-shadow: 0 0 30px rgba(212, 175, 55, 0.3), 
            inset 0 0 15px rgba(212, 175, 55, 0.1);
```

#### 3. Intense Glow (Active/Listening)
```css
box-shadow: 0 0 60px rgba(212, 175, 55, 0.5), 
            inset 0 0 40px rgba(212, 175, 55, 0.2);
```

### Drop Shadows (SVG)

#### Reactor Idle
```css
filter: drop-shadow(0 0 15px rgba(212, 175, 55, 0.1));
```

#### Reactor Active
```css
filter: drop-shadow(0 0 60px rgba(212, 175, 55, 0.6)) 
        drop-shadow(0 0 30px rgba(255, 200, 0, 0.3));
```

---

## Background Gradients

### Main Background
```css
background: linear-gradient(
  135deg,
  #0a1428 0%,
  #1a2847 25%,
  #050810 75%,
  #000000 100%
);
```

### Vignette Overlay
```css
background: radial-gradient(
  ellipse at 50% 50%,
  transparent 0%,
  rgba(0, 0, 0, 0.3) 50%,
  rgba(0, 0, 0, 0.8) 100%
);
```

### Modal Panel
```css
background: linear-gradient(
  135deg,
  rgba(10, 20, 40, 0.95) 0%,
  rgba(20, 30, 60, 0.9) 100%
);
```

---

## Animation Timing

| Animation | Duration | Easing |
|-----------|----------|--------|
| Flicker | 0.15s | - |
| Reactor Pulse | 0.8s | ease-in-out |
| Core Pulse | 0.8s | ease-in-out |
| Message Slide | 0.4s | cubic-bezier(0.34, 1.56, 0.64, 1) |
| Microphone Pulse | 1s | ease-in-out |
| Button Hover | 0.3s | ease |
| All Transitions | 0.3s | ease |

---

## Dark Mode Considerations

Current theme IS dark mode. For light mode:
- Reverse backgrounds: Navy → Gold, Gold → Navy
- Adjust opacity values
- Increase contrast ratios
- Test readability

---

## Accessibility Notes

- Text contrast: ✅ Gold on dark navy (high)
- Button sizes: ✅ Minimum 44x44px (touch-friendly)
- Focus states: ⚠️ Could add visible outlines
- Colors only: ⚠️ Add alternative indicators
- Animation: ✅ Smooth 0.3-1s (not jarring)

---

## CSS Variables (Could Use)

For easier customization:
```css
:root {
  --gold-primary: #d4af37;
  --gold-bright: #ffd700;
  --navy-dark: #0a1428;
  --navy-darker: #050810;
  --black: #000000;
  --glow-small: 15px;
  --glow-medium: 30px;
  --glow-large: 60px;
}
```

---

## Export Information

**Theme Name**: Jarvis - Avengers Age of Ultron
**Primary Color**: #d4af37 (212, 175, 55)
**Accent Color**: #ffd700 (255, 215, 0)
**Background**: #0a1428 to #000000 gradient
**Font Stack**: Orbitron (display) + Space Mono (body)
**Design Pattern**: Holographic UI with glassmorphism
**Status**: Production Ready

---

**Generated**: 23 May 2026
**Version**: 1.0
**Reference**: Avengers: Age of Ultron (2015)
