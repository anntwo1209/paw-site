# Purpose at Work website

The landing page for Purpose at Work Pte Ltd. Plain HTML and CSS, with no build step.

## Preview

    python3 -m http.server 8000 --directory public

Then open http://localhost:8000.

## Deploy on Vercel

Import this repository. `vercel.json` already points Vercel at `public/`, so leave the build settings empty.

## Where things are

| To change | Edit |
|---|---|
| Wording | `public/index.html` |
| Resources page | `public/resources/index.html` (copy a "resource" section to add another) |
| Colours, type sizes, spacing | `public/css/style.css` (brand values are at the top) |
| Link preview image | `public/images/share.jpg` (1200 x 630) |
| Photos | `public/images/hero.webp` and `public/images/conversation.webp` |

## Brand rules used here

- White page, ink `#1F1F1F`, marigold `#F9B946`. Marigold is for fills and lines, never text on white.
- Source Sans 3, hosted in `public/fonts` under the SIL Open Font Licence.
- Greyscale photos with rounded corners, one per section.
- One connector line per page.
