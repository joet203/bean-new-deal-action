# Bean New Deal Action Page

Civic action tool to help people email Massachusetts legislators about **Bill S922**, the Bean New Deal (An Act Relative to a Bean New Deal), which would fund grants, training, and infrastructure to help MA farmers grow dry beans as a climate-resilient, soil-enriching crop.

**Live:** [mabeans.vercel.app](https://mabeans.vercel.app)

## Features

- Two email templates: Committee Chair and Your Own Senator (tab-switched)
- Optional address field — removes address from template when empty
- For non-constituent emails, address goes in signature; for own senator, stays in opening sentence
- Personalized email templates with name/address replacement
- Sponsor-specific thank-you email variant
- Dropdown lists of all 39 MA senators and 158 representatives
- Priority-ordered sections: Chair, Your Senator, Sponsors, Vice Chairs, Committee
- Auto-expands committee sections after first email sent
- Emailed-state tracking on contact cards
- Mobile responsive

## Tech Stack

Single-file vanilla HTML/CSS/JS. Zero dependencies, zero build step.

## Color Palette

- Deep Espresso `#3E2723`
- Warm Terracotta `#C17817`
- Charcoal `#2B2D42`

## Deploy

```bash
vercel --prod --yes
```
