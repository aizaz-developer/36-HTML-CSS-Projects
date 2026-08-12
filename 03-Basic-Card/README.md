# Project 03 — Basic Card

**Skills:** Box-shadow &middot; Border-radius

**Live Demo:** [View Project](https://aizaz-developer.github.io/html-css-36-projects/03-basic-card/)

---

## What This Project Teaches

| Skill | What It Does |
|-------|-------------|
| `border-radius` | Rounds the corners of boxes and buttons |
| `box-shadow` | Adds a soft shadow behind elements to create depth |
| `object-fit: cover` | Makes images fill a box without stretching |
| `position: absolute` | Places elements exactly where you want them |
| `:hover` | Changes styles when you move your mouse over something |

---

## The Card Structure
┌─────────────────────────┐  ← .card (white box + shadow)
│  ┌─────────────────┐    │
│  │    [IMAGE]      │    │  ← .card-image-wrapper
│  │  [Popular]      │    │     ↑ .badge (absolute position)
│  └─────────────────┘    │
│  ┌─────────────────┐    │
│  │ [Adventure]     │    │  ← .tag
│  │ Swiss Alps...   │    │  ← h2
│  │ Experience...   │    │  ← p
│  │                 │    │
│  │ $1,299  [Book]  │    │  ← .card-footer (flex)
│  └─────────────────┘    │
└─────────────────────────┘
plain

---

## Key CSS Values Used

| Property | Value | Result |
|----------|-------|--------|
| `border-radius` | `16px` | Soft rounded card corners |
| `border-radius` | `9999px` | Pill-shaped badge and tag |
| `border-radius` | `8px` | Rounded button |
| `box-shadow` | `0 10px 15px -3px rgba(0,0,0,0.1)` | Subtle card shadow |
| `box-shadow` | `0 20px 25px -5px rgba(0,0,0,0.15)` | Deeper shadow on hover |

---

## Files

| File | Purpose |
|------|---------|
| `index.html` | Card markup — image, badge, text, button |
| `styles.css` | All styling — shadows, rounded corners, layout |

---

## What the Hover Does

1. **Card lifts up** (`translateY(-6px)`) — moves 6px upward
2. **Shadow gets deeper** — looks like it's floating higher
3. **Image zooms in** (`scale(1.05)`) — subtle 5% zoom effect
4. **Button turns darker blue** — shows it's clickable
