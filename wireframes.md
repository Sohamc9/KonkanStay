# KonkanStay wireframes

Planned layout sketches made before the page markup and stylesheet. Desktop is 1280 px; mobile is 360 px. The 768 px layout uses the same mobile-first order with wider gutters and a two-column room grid.

## Home — mobile (360 px)

```text
┌──────────────────────────┐
│ KONKANSTAY               │ shared header
│ Home   Rooms   Contact   │ nav stays visible on mobile
├──────────────────────────┤
│                          │
│  HERO PHOTO              │
│  A slower kind           │
│  of seaside              │
│  stay                    │
│  [Explore rooms]         │
├──────────────────────────┤
│  HIGHLIGHTS              │
│  [01] Sea nearby         │
│  [02] Home-cooked meals  │
│  [03] Local experiences  │
├──────────────────────────┤
│  A NOTE FROM OUR GUESTS  │
│  “...”                   │
│  “...”                   │
├──────────────────────────┤
│  shared footer            │
└──────────────────────────┘
```

## Home — desktop (1280 px)

```text
┌────────────────────────────────────────────────────────────────────┐
│ KONKANSTAY     Home   Rooms   Contact                    [Enquire] │
├────────────────────────────────────────────────────────────────────┤
│ HERO COPY + CTA                         │       WIDE HERO PHOTO    │
│ A slower kind of seaside stay           │       (coastal home)     │
├────────────────────────────────────────────────────────────────────┤
│ HIGHLIGHTS:       Sea nearby  │ Home-cooked meals │ Local moments │
├────────────────────────────────────────────────────────────────────┤
│ A NOTE FROM OUR GUESTS:    “...”                    “...”           │
├────────────────────────────────────────────────────────────────────┤
│ shared footer                                                      │
└────────────────────────────────────────────────────────────────────┘
```

## Rooms — mobile (360 px)

```text
┌──────────────────────────┐
│ shared header            │
│ Home   Rooms   Contact   │
├──────────────────────────┤
│ ROOMS                    │
│ Find your corner...      │
├──────────────────────────┤
│ ┌──────────────────────┐ │
│ │      ROOM PHOTO      │ │ .card .card--featured
│ │ Garden Room          │ │
│ │ 2 guests · queen bed │ │
│ │ from ₹3,200 / night  │ │
│ └──────────────────────┘ │
│ ┌──────────────────────┐ │
│ │      ROOM PHOTO      │ │ .card .card--standard
│ │ Courtyard Room       │ │
│ │ features + price     │ │
│ └──────────────────────┘ │
│ ┌──────────────────────┐ │
│ │      ROOM PHOTO      │ │
│ │ Sea Breeze Room      │ │
│ │ features + price     │ │
│ └──────────────────────┘ │
│ ┌──────────────────────┐ │
│ │      ROOM PHOTO      │ │
│ │ Family Loft          │ │
│ │ features + price     │ │
│ └──────────────────────┘ │
├──────────────────────────┤
│ shared footer            │
└──────────────────────────┘
```

## Rooms — desktop (1280 px)

```text
┌────────────────────────────────────────────────────────────────────┐
│ shared header / nav                                                │
├────────────────────────────────────────────────────────────────────┤
│ ROOMS                                           Intro copy          │
├──────────────────────────────┬─────────────────────────────────────┤
│ ┌──────────────┐ ┌───────────┐│  Four reusable .card components     │
│ │ PHOTO        │ │ PHOTO     ││  arranged in a two-column CSS Grid  │
│ │ Garden Room  │ │ Courtyard ││  with modifier classes             │
│ │ features     │ │ features  ││                                     │
│ │ price        │ │ price     ││                                     │
│ └──────────────┘ └───────────┘│                                     │
│ ┌──────────────┐ ┌───────────┐│                                     │
│ │ PHOTO        │ │ PHOTO     ││                                     │
│ │ Sea Breeze   │ │ Family    ││                                     │
│ │ features     │ │ features  ││                                     │
│ │ price        │ │ price     ││                                     │
│ └──────────────┘ └───────────┘│                                     │
├──────────────────────────────┴─────────────────────────────────────┤
│ shared footer                                                      │
└────────────────────────────────────────────────────────────────────┘
```

## Contact — mobile (360 px)

```text
┌──────────────────────────┐
│ shared header            │
│ Home   Rooms   Contact   │
├──────────────────────────┤
│ GET IN TOUCH             │
│ Tell us about your stay  │
├──────────────────────────┤
│ ENQUIRY FORM             │
│ Name [required]          │
│ Email [required]         │
│ Phone [optional]         │
│ Arrival [required]       │
│ Guests [required]        │
│ Message [required]       │
│ [Send enquiry]           │
├──────────────────────────┤
│ FIND US                  │
│ Embedded map             │
│ Directions               │
├──────────────────────────┤
│ shared footer            │
└──────────────────────────┘
```

## Contact — desktop (1280 px)

```text
┌────────────────────────────────────────────────────────────────────┐
│ shared header / nav                                                │
├────────────────────────────────────────────────────────────────────┤
│ GET IN TOUCH  | short invitation                                  │
├────────────────────────────────┬───────────────────────────────────┤
│ ENQUIRY FORM                   │ FIND US                           │
│ Name / Email                   │ Embedded map                      │
│ Phone / Arrival / Guests       │ Directions from Mumbai & Pune     │
│ Message                        │                                   │
│ [Send enquiry]                 │                                   │
├────────────────────────────────┴───────────────────────────────────┤
│ shared footer                                                      │
└────────────────────────────────────────────────────────────────────┘
```
