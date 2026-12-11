# BenchWise Health logo kit

Three identities drawn as one family: **BenchWise Health** (the company), **Clinic Impact** and **Surgical Performance** (the products). The rule that ties them together: an evergreen line and exactly one mint dot, with the name set in Fraunces SemiBold.

Wordmarks are converted to outlines, so the logos display correctly without any font installed.

## What is in each folder

Each of `benchwise-health/`, `clinic-impact/` and `surgical-performance/` has the same contents. `NAME` below is the folder name.

| File | Use it for |
| --- | --- |
| `svg/NAME-logo-horizontal.svg` | App header and nav bar, email signature, documents |
| `svg/NAME-logo-stacked.svg` | Login screen, splash, cover pages |
| `svg/NAME-mark.svg` | Collapsed sidebar, avatars, anywhere the name is already written nearby |
| `svg/NAME-…-reversed.svg` | The same three, for evergreen or other dark backgrounds |
| `svg/NAME-app-icon.svg` | Icon tile with rounded corners |
| `png/` | Transparent PNG copies of the above at two sizes each, for tools that do not take SVG |
| `favicon/favicon.ico` | Browser tab (16, 32 and 48 px in one file) |
| `favicon/favicon-32.png`, `icon-192.png`, `icon-512.png` | PNG tab icon and installable-app icons |
| `favicon/apple-touch-icon.png` | iPhone and iPad home screen (180 px, square corners because iOS rounds them) |
| `html-snippet.txt` | Paste-ready favicon tag and inline header logo for a single HTML file |

Prefer the SVG files wherever the tool accepts them. They stay sharp at every size.

## Adding to a Next.js app (the CRM)

1. Copy the product's `svg/` files into `public/brand/`.
2. Copy `favicon/favicon.ico` to `app/favicon.ico`, `favicon/icon-512.png` to `app/icon.png`, and `favicon/apple-touch-icon.png` to `app/apple-icon.png`.
3. Use the horizontal logo in the header. Width and height keep the right proportions at 32 px tall:

```tsx
import Image from "next/image";

// Clinic Impact: 156 x 32
<Image src="/brand/clinic-impact-logo-horizontal.svg" alt="Clinic Impact" width={156} height={32} priority />

// Surgical Performance: 231 x 32
<Image src="/brand/surgical-performance-logo-horizontal.svg" alt="Surgical Performance" width={231} height={32} priority />

// BenchWise Health: 200 x 32
<Image src="/brand/benchwise-health-logo-horizontal.svg" alt="BenchWise Health" width={200} height={32} priority />
```

4. Import `brand-tokens.css` once (for example in `app/globals.css`) to get the colors and font stacks as CSS variables. Load Fraunces (weight 600) and Inter from Google Fonts.

Tailwind, if you use it:

```js
// tailwind.config.js → theme.extend.colors
bw: {
  evergreen: "#0B3D2E",
  mint: "#1FC98B",
  jade: "#0B7F57",
  ink: "#14231D",
  slate: "#5B6B64",
  mist: "#E3EAE6",
  paper: "#F5F8F6",
}
```

## Adding to a single-file HTML dashboard

Open the product's `html-snippet.txt`. It has two blocks: a favicon `<link>` tag to paste inside `<head>`, and the header logo as inline SVG to paste where the title sits. Nothing else needs to be hosted.

## Colors

| Name | Hex | Use |
| --- | --- | --- |
| Evergreen | `#0B3D2E` | Logo line, headings, dark surfaces, primary buttons |
| Mint | `#1FC98B` | The dot. Highlights and "above benchmark" in charts. Never text on white |
| Jade | `#0B7F57` | Links, button hover, accent text on white (passes contrast) |
| Ink | `#14231D` | Body text |
| Slate | `#5B6B64` | Secondary text |
| Mist | `#E3EAE6` | Borders and gridlines |
| Paper | `#F5F8F6` | Page background |

## Type

- **Fraunces SemiBold (600)**: headlines, product names, big numbers. This is the wordmark face.
- **Inter (400, 500, 600)**: body, labels, tables, the interface. Turn on tabular numbers for columns of figures.

Both are free Google Fonts.

## Rules

- Keep clear space around a logo equal to half the mark's height.
- Smallest sizes: horizontal logo 24 px tall, mark alone 16 px.
- Use the reversed files on dark backgrounds; do not recolor the standard ones.
- Mint appears once per logo, as the dot. Do not add a second accent color.
- Do not stretch, outline, add shadows, or retype the name in another font.
