# 🎨 ChromaCraft Studio

**A premium color system generator for designers and developers.**

Generate complete, production-ready color systems from a single brand color — with perceptually uniform shade scales, color harmonies, accessibility audits, dark mode palettes, and multi-format export.

[Live Demo →](https://chromacraft-studio.vercel.app/) · [Report Bug →](../../issues) · [Request Feature →](../../issues)

---

![React](https://img.shields.io/badge/React_18-20232A?style=flat&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=flat&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=flat&logo=tailwind-css&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat&logo=vite&logoColor=white)

---

## ✨ Features

- **🎯 One Color In, Full System Out** — Enter any color (HEX, RGB, or HSL) and instantly generate a complete design system
- **🌈 Perceptually Uniform Shades** — 11-step shade scale (50–950) using LAB/LCH color space interpolation, not naive lighten/darken
- **🔄 Interactive Color Wheel** — Drag to adjust hue in real-time with harmony colors visualized on the wheel
- **🎭 Color Harmonies** — Complementary, analogous, triadic, and split-complementary palettes with full shade scales
- **🌙 Dark Mode Generation** — Complete semantic dark palette with a realistic UI mockup preview
- **♿ Accessibility Audit** — WCAG 2.1 contrast ratings for every shade against white and black text
- **✏️ Live Text Preview** — Test custom text with any foreground/background combination and adjustable font sizes
- **🎨 Harmony Mixer** — Side-by-side color pairing previews with contrast ratios
- **💾 Save & Load Palettes** — Save unlimited palettes to local storage for later use
- **📦 Multi-Format Export** — CSS custom properties, Tailwind config, SCSS variables, and JSON with custom naming
- **🪄 Adaptive UI** — The app's own accent color adapts to match your input color
- **📱 Fully Responsive** — Premium experience on desktop, tablet, and mobile

---

## 🖼️ Preview

<div align="center">
  <em>Enter a color and watch your complete design system come to life.</em>
</div>

---

## 🚀 Getting Started

### Prerequisites

- **Node.js** 18+
- **npm**, **yarn**, or **pnpm**

---

### Installation

```bash
# Clone the repository
git clone https://github.com/rehan-devs/chromacraft-studio.git
cd chromacraft-studio

# Install dependencies
npm install

# Start development server
npm run dev
The app will be running at http://localhost:5173
```
---

## 📦 Build for Production

```bash
# Create optimized production build
npm run build

# Preview production build locally
npm run preview
```

The `dist/` folder will contain your production-ready static files.

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| React 18 | UI framework with functional components and hooks. |
| TypeScript | Type safety in strict mode. |
| Vite | Build tool & dev server |
| Tailwind CSS | Utility-first styling |
| Chroma.js | Color science—LAB/LCH interpolation, contrast ratios. |
| React Router v6 | Client-side routing |
| Lucide React | Icon system. |
| Framer Motion | Spring-physics animations and micro-interactions. |
| Zero UI library dependencies | Every component is custom-built. |

---

## 📂 Project Structure
```
src/
├── App.tsx                  # Root application component
├── main.tsx                 # Entry point
├── index.css                # Global styles, fonts, grain texture
├── types/
│   └── index.ts             # TypeScript interfaces
├── hooks/
│   ├── useColorEngine.ts    # Core color system generation
│   ├── useSavedPalettes.ts  # localStorage palette management
│   └── useClipboard.ts      # Clipboard API wrapper
├── utils/
│   ├── colorGenerator.ts    # Shade scales, harmonies, dark mode
│   ├── contrastChecker.ts   # WCAG contrast calculations
│   ├── exporters.ts         # CSS, Tailwind, SCSS, JSON export
│   └── colorParser.ts       # Multi-format color input parsing
└── components/
    ├── Layout/              # Header, Footer
    ├── Input/               # Color input, format toggle, color wheel
    ├── Palette/             # Shade scale, harmonies, dark mode
    ├── Accessibility/       # Contrast grid, live preview
    ├── Export/              # Multi-format code export
    ├── SavedPalettes/       # Palette library drawer
    └── Common/              # Toast, copy button, section title, grain
```
---

## 🎨 Color Science

ChromaCraft Studio uses perceptually uniform color spaces for all color math:

- Shade generation interpolates in LAB space between warm white (#FFFEF9) and warm black (#121210)
- Light tints are subtly desaturated for a natural feel
- Dark shades shift hue slightly toward blue, mimicking natural shadow behavior
- Dark mode palettes are generated using LCH color space for precise lightness and chroma control
- Contrast ratios follow WCAG 2.1 guidelines with AAA/AA/AA Large/Fail ratings

---

## 🎨 🔑 What Makes This Different

- Feature	Typical Tools	ChromaCraft Studio
- Color interpolation	HSL (perceptually uneven)	LAB/LCH (perceptually uniform)
- Dark mode	Manual or none	Auto-generated semantic palette with UI preview
- Accessibility	Basic or separate tool	Integrated audit with live text preview
- Color wheel	Static display	Interactive, draggable with harmony visualization
- Export	Single format	CSS, Tailwind, SCSS, JSON with custom naming
- App feel	Generic dashboard	Editorial design tool with grain texture & micro-interactions

---

## 🎨 🗺️ Roadmap

 - **Color Blindness Simulation** — Preview palettes as seen by colorblind users
 - **Figma Plugin** — Export directly to Figma variables
 - **VS Code Extension** — Generate palettes without leaving your editor
 - **AI Color Naming** — Intelligent, memorable names for your shades
 - **Brand Guidelines Export** — Generate PDF documentation
 - **Team Collaboration** — Share and sync palettes across teams
 - **Color Trend Analysis** — Suggestions based on current design trends

---

## 🎨 🤝 Contributing

Contributions are welcome! Feel free to:

```
Fork the repository
Create your feature branch (git checkout -b feature/amazing-feature)
Commit your changes (git commit -m 'Add amazing feature')
Push to the branch (git push origin feature/amazing-feature)
Open a Pull Request
```

---

## 🎨 📧 Contact

Created by Rehan — GitHub |    [Website](https://rehandevs.vercel.app/) 

⭐ If you find this useful, please star the repo!

---

## 🎨 📄 License
This project is open source and available under the MIT License.

---

<p align="center">Craft color systems with intention.
 <b>Built with ❤️ for designers who care about craft.</b></p>
<!-- gitpulse:contribution index="1" timestamp="2026-05-09" -->
<!-- gitpulse:contribution index="2" timestamp="2026-05-09" -->
<!-- gitpulse:contribution index="3" timestamp="2026-05-09" -->
<!-- gitpulse:contribution index="4" timestamp="2026-05-09" -->
<!-- gitpulse:contribution index="5" timestamp="2026-05-09" -->
<!-- gitpulse:contribution index="6" timestamp="2026-05-09" -->
<!-- gitpulse:contribution index="7" timestamp="2026-05-09" -->
<!-- gitpulse:contribution index="8" timestamp="2026-05-09" -->
<!-- gitpulse:contribution index="9" timestamp="2026-05-09" -->
<!-- gitpulse:contribution index="10" timestamp="2026-05-09" -->
<!-- gitpulse:contribution index="11" timestamp="2026-05-09" -->
<!-- gitpulse:contribution index="12" timestamp="2026-05-09" -->
<!-- gitpulse:contribution index="13" timestamp="2026-05-09" -->
<!-- gitpulse:contribution index="14" timestamp="2026-05-09" -->
<!-- gitpulse:contribution index="15" timestamp="2026-05-09" -->
<!-- gitpulse:contribution index="16" timestamp="2026-05-09" -->
<!-- gitpulse:contribution index="17" timestamp="2026-05-09" -->
<!-- gitpulse:contribution index="18" timestamp="2026-05-09" -->
<!-- gitpulse:contribution index="19" timestamp="2026-05-09" -->
<!-- gitpulse:contribution index="20" timestamp="2026-05-09" -->
<!-- gitpulse:contribution index="21" timestamp="2026-05-18" -->
<!-- gitpulse:contribution index="22" timestamp="2026-05-18" -->
<!-- gitpulse:contribution index="23" timestamp="2026-05-18" -->
<!-- gitpulse:contribution index="24" timestamp="2026-05-18" -->
<!-- gitpulse:contribution index="25" timestamp="2026-05-18" -->
<!-- gitpulse:contribution index="26" timestamp="2026-05-18" -->
<!-- gitpulse:contribution index="27" timestamp="2026-05-18" -->
<!-- gitpulse:contribution index="28" timestamp="2026-05-18" -->
<!-- gitpulse:contribution index="29" timestamp="2026-05-18" -->
<!-- gitpulse:contribution index="30" timestamp="2026-05-18" -->
<!-- gitpulse:contribution index="31" timestamp="2026-05-26" -->
<!-- gitpulse:contribution index="32" timestamp="2026-05-26" -->
<!-- gitpulse:contribution index="33" timestamp="2026-05-26" -->
<!-- gitpulse:contribution index="34" timestamp="2026-05-26" -->
<!-- gitpulse:contribution index="35" timestamp="2026-05-26" -->
<!-- gitpulse:contribution index="36" timestamp="2026-05-26" -->
<!-- gitpulse:contribution index="37" timestamp="2026-05-26" -->
<!-- gitpulse:contribution index="38" timestamp="2026-05-26" -->
<!-- gitpulse:contribution index="39" timestamp="2026-05-26" -->
<!-- gitpulse:contribution index="40" timestamp="2026-05-26" -->
<!-- gitpulse:contribution index="41" timestamp="2026-06-02" -->
<!-- gitpulse:contribution index="42" timestamp="2026-06-02" -->
<!-- gitpulse:contribution index="43" timestamp="2026-06-02" -->
<!-- gitpulse:contribution index="44" timestamp="2026-06-02" -->
<!-- gitpulse:contribution index="45" timestamp="2026-06-02" -->
<!-- gitpulse:contribution index="46" timestamp="2026-06-02" -->
<!-- gitpulse:contribution index="47" timestamp="2026-06-02" -->
<!-- gitpulse:contribution index="48" timestamp="2026-06-02" -->
<!-- gitpulse:contribution index="49" timestamp="2026-06-02" -->
<!-- gitpulse:contribution index="50" timestamp="2026-06-02" -->
<!-- gitpulse:contribution index="51" timestamp="2026-06-16" -->
<!-- gitpulse:contribution index="52" timestamp="2026-06-16" -->
<!-- gitpulse:contribution index="53" timestamp="2026-06-16" -->
<!-- gitpulse:contribution index="54" timestamp="2026-06-16" -->
<!-- gitpulse:contribution index="55" timestamp="2026-06-16" -->
<!-- gitpulse:contribution index="56" timestamp="2026-06-16" -->
<!-- gitpulse:contribution index="57" timestamp="2026-06-16" -->
<!-- gitpulse:contribution index="58" timestamp="2026-06-16" -->
<!-- gitpulse:contribution index="59" timestamp="2026-06-16" -->
<!-- gitpulse:contribution index="60" timestamp="2026-06-16" -->
<!-- gitpulse:contribution index="61" timestamp="2026-06-17" -->
<!-- gitpulse:contribution index="62" timestamp="2026-06-17" -->
<!-- gitpulse:contribution index="63" timestamp="2026-06-17" -->
<!-- gitpulse:contribution index="64" timestamp="2026-06-17" -->
<!-- gitpulse:contribution index="65" timestamp="2026-06-17" -->
<!-- gitpulse:contribution index="66" timestamp="2026-06-17" -->
<!-- gitpulse:contribution index="67" timestamp="2026-06-17" -->
<!-- gitpulse:contribution index="68" timestamp="2026-06-17" -->
<!-- gitpulse:contribution index="69" timestamp="2026-06-17" -->
<!-- gitpulse:contribution index="70" timestamp="2026-06-17" -->
<!-- gitpulse:contribution index="71" timestamp="2026-06-26" -->
<!-- gitpulse:contribution index="72" timestamp="2026-06-26" -->
<!-- gitpulse:contribution index="73" timestamp="2026-06-26" -->
<!-- gitpulse:contribution index="74" timestamp="2026-06-26" -->
<!-- gitpulse:contribution index="75" timestamp="2026-06-26" -->
<!-- gitpulse:contribution index="76" timestamp="2026-06-26" -->
<!-- gitpulse:contribution index="77" timestamp="2026-06-26" -->
<!-- gitpulse:contribution index="78" timestamp="2026-06-26" -->
<!-- gitpulse:contribution index="79" timestamp="2026-06-26" -->
<!-- gitpulse:contribution index="80" timestamp="2026-06-26" --><!-- gitpulse:contribution index="1788143301" timestamp="2026-08-31" -->
<!-- gitpulse:contribution index="1788191489" timestamp="2026-08-31" -->
<!-- gitpulse:contribution index="1788211106" timestamp="2026-08-31" -->
<!-- gitpulse:contribution index="1788226752" timestamp="2026-09-01" -->
<!-- gitpulse:contribution index="1788268007" timestamp="2026-09-01" -->
<!-- gitpulse:contribution index="1788289960" timestamp="2026-09-01" -->
<!-- gitpulse:contribution index="1788310147" timestamp="2026-09-02" -->
<!-- gitpulse:contribution index="1788352453" timestamp="2026-09-02" -->
<!-- gitpulse:contribution index="1788376405" timestamp="2026-09-02" -->
<!-- gitpulse:contribution index="1788397048" timestamp="2026-09-03" -->
<!-- gitpulse:contribution index="1788439017" timestamp="2026-09-03" -->
<!-- gitpulse:contribution index="1788462409" timestamp="2026-09-03" -->
<!-- gitpulse:contribution index="1788482819" timestamp="2026-09-04" -->
<!-- gitpulse:contribution index="1788525053" timestamp="2026-09-04" -->
<!-- gitpulse:contribution index="1788547747" timestamp="2026-09-04" -->
<!-- gitpulse:contribution index="1788568651" timestamp="2026-09-05" -->
<!-- gitpulse:contribution index="1788608344" timestamp="2026-09-05" -->
<!-- gitpulse:contribution index="1788630905" timestamp="2026-09-05" -->
<!-- gitpulse:contribution index="1788654887" timestamp="2026-09-06" -->
<!-- gitpulse:contribution index="1788695899" timestamp="2026-09-06" -->
<!-- gitpulse:contribution index="1788717682" timestamp="2026-09-06" -->
<!-- gitpulse:contribution index="1788741700" timestamp="2026-09-07" -->
<!-- gitpulse:contribution index="1788789527" timestamp="2026-09-07" -->
<!-- gitpulse:contribution index="1788809758" timestamp="2026-09-07" -->
<!-- gitpulse:contribution index="1788828866" timestamp="2026-09-08" -->
<!-- gitpulse:contribution index="1788871080" timestamp="2026-09-08" -->
<!-- gitpulse:contribution index="1788894928" timestamp="2026-09-08" -->
<!-- gitpulse:contribution index="1788915773" timestamp="2026-09-09" -->
<!-- gitpulse:contribution index="1788957878" timestamp="2026-09-09" -->
<!-- gitpulse:contribution index="1788980703" timestamp="2026-09-09" -->
<!-- gitpulse:contribution index="1789001469" timestamp="2026-09-10" -->
<!-- gitpulse:contribution index="1789044174" timestamp="2026-09-10" -->
<!-- gitpulse:contribution index="1789066622" timestamp="2026-09-10" -->
<!-- gitpulse:contribution index="1789087790" timestamp="2026-09-11" -->
<!-- gitpulse:contribution index="1789130234" timestamp="2026-09-11" -->
<!-- gitpulse:contribution index="1789153134" timestamp="2026-09-11" -->
<!-- gitpulse:contribution index="1789174493" timestamp="2026-09-12" -->
<!-- gitpulse:contribution index="1789214298" timestamp="2026-09-12" -->
<!-- gitpulse:contribution index="1789236365" timestamp="2026-09-12" -->
<!-- gitpulse:contribution index="1789259849" timestamp="2026-09-13" -->
<!-- gitpulse:contribution index="1789304808" timestamp="2026-09-13" -->
<!-- gitpulse:contribution index="1789324368" timestamp="2026-09-13" -->
<!-- gitpulse:contribution index="1789346682" timestamp="2026-09-14" -->
<!-- gitpulse:contribution index="1789397058" timestamp="2026-09-14" -->
<!-- gitpulse:contribution index="1789416564" timestamp="2026-09-14" -->
<!-- gitpulse:contribution index="1789434624" timestamp="2026-09-15" -->
<!-- gitpulse:contribution index="1789477740" timestamp="2026-09-15" -->
<!-- gitpulse:contribution index="1789500707" timestamp="2026-09-15" -->
<!-- gitpulse:contribution index="1789520793" timestamp="2026-09-16" -->
<!-- gitpulse:contribution index="1789564168" timestamp="2026-09-16" -->
<!-- gitpulse:contribution index="1789586557" timestamp="2026-09-16" -->
<!-- gitpulse:contribution index="1789607121" timestamp="2026-09-17" -->
<!-- gitpulse:contribution index="1789650195" timestamp="2026-09-17" -->
<!-- gitpulse:contribution index="1789673617" timestamp="2026-09-17" -->
<!-- gitpulse:contribution index="1789693359" timestamp="2026-09-18" -->
<!-- gitpulse:contribution index="1789735416" timestamp="2026-09-18" -->
<!-- gitpulse:contribution index="1789757559" timestamp="2026-09-18" -->
<!-- gitpulse:contribution index="1789779523" timestamp="2026-09-19" -->
<!-- gitpulse:contribution index="1789820223" timestamp="2026-09-19" -->
<!-- gitpulse:contribution index="1789842317" timestamp="2026-09-19" -->
<!-- gitpulse:contribution index="1789864779" timestamp="2026-09-20" -->
<!-- gitpulse:contribution index="1789908716" timestamp="2026-09-20" -->
<!-- gitpulse:contribution index="1789928961" timestamp="2026-09-20" -->
<!-- gitpulse:contribution index="1789951840" timestamp="2026-09-21" -->
<!-- gitpulse:contribution index="1790002273" timestamp="2026-09-21" -->
<!-- gitpulse:contribution index="1790021831" timestamp="2026-09-21" -->
<!-- gitpulse:contribution index="1790040365" timestamp="2026-09-22" -->
<!-- gitpulse:contribution index="1790082412" timestamp="2026-09-22" -->
<!-- gitpulse:contribution index="1790105657" timestamp="2026-09-22" -->
<!-- gitpulse:contribution index="1790126131" timestamp="2026-09-23" -->
<!-- gitpulse:contribution index="1790169713" timestamp="2026-09-23" -->
<!-- gitpulse:contribution index="1790191594" timestamp="2026-09-23" -->
<!-- gitpulse:contribution index="1790211934" timestamp="2026-09-24" -->
<!-- gitpulse:contribution index="1790255624" timestamp="2026-09-24" -->
<!-- gitpulse:contribution index="1790279272" timestamp="2026-09-24" -->
<!-- gitpulse:contribution index="1790298520" timestamp="2026-09-25" -->
<!-- gitpulse:contribution index="1790342139" timestamp="2026-09-25" -->
<!-- gitpulse:contribution index="1790365815" timestamp="2026-09-25" -->
<!-- gitpulse:contribution index="1790385107" timestamp="2026-09-26" -->
<!-- gitpulse:contribution index="1790426431" timestamp="2026-09-26" -->
<!-- gitpulse:contribution index="1790449276" timestamp="2026-09-26" -->
<!-- gitpulse:contribution index="1790471116" timestamp="2026-09-27" -->
<!-- gitpulse:contribution index="1790515930" timestamp="2026-09-27" -->
<!-- gitpulse:contribution index="1790537594" timestamp="2026-09-27" -->
<!-- gitpulse:contribution index="1790558663" timestamp="2026-09-28" -->
<!-- gitpulse:contribution index="1790612881" timestamp="2026-09-28" -->
<!-- gitpulse:contribution index="1790648933" timestamp="2026-09-29" -->
<!-- gitpulse:contribution index="1790692656" timestamp="2026-09-29" -->
<!-- gitpulse:contribution index="1790713628" timestamp="2026-09-29" -->
<!-- gitpulse:contribution index="1790733022" timestamp="2026-09-30" -->
<!-- gitpulse:contribution index="1790779062" timestamp="2026-09-30" -->
<!-- gitpulse:contribution index="1790800383" timestamp="2026-09-30" -->
<!-- gitpulse:contribution index="1790819299" timestamp="2026-10-01" -->
<!-- gitpulse:contribution index="1790867179" timestamp="2026-10-01" -->
<!-- gitpulse:contribution index="1790887687" timestamp="2026-10-01" -->
<!-- gitpulse:contribution index="1790906449" timestamp="2026-10-02" -->
<!-- gitpulse:contribution index="1790951256" timestamp="2026-10-02" -->
<!-- gitpulse:contribution index="1790972511" timestamp="2026-10-02" -->
<!-- gitpulse:contribution index="1790991808" timestamp="2026-10-03" -->
<!-- gitpulse:contribution index="1791032550" timestamp="2026-10-03" -->
<!-- gitpulse:contribution index="1791054025" timestamp="2026-10-03" -->
<!-- gitpulse:contribution index="1791080685" timestamp="2026-10-04" -->
<!-- gitpulse:contribution index="1791121311" timestamp="2026-10-04" -->
<!-- gitpulse:contribution index="1791141106" timestamp="2026-10-04" -->
<!-- gitpulse:contribution index="1791164219" timestamp="2026-10-05" -->
<!-- gitpulse:contribution index="1791218912" timestamp="2026-10-05" -->
<!-- gitpulse:contribution index="1791254502" timestamp="2026-10-06" -->
<!-- gitpulse:contribution index="1791297903" timestamp="2026-10-06" -->
<!-- gitpulse:contribution index="1791319662" timestamp="2026-10-06" -->
<!-- gitpulse:contribution index="1791338762" timestamp="2026-10-07" -->
<!-- gitpulse:contribution index="1791385532" timestamp="2026-10-07" -->
<!-- gitpulse:contribution index="1791406811" timestamp="2026-10-07" -->
<!-- gitpulse:contribution index="1791426702" timestamp="2026-10-08" -->
<!-- gitpulse:contribution index="1791472415" timestamp="2026-10-08" -->
<!-- gitpulse:contribution index="1791493330" timestamp="2026-10-08" -->
<!-- gitpulse:contribution index="1791514050" timestamp="2026-10-09" -->
<!-- gitpulse:contribution index="1791557926" timestamp="2026-10-09" -->
<!-- gitpulse:contribution index="1791578001" timestamp="2026-10-09" -->
<!-- gitpulse:contribution index="1791597935" timestamp="2026-10-10" -->
<!-- gitpulse:contribution index="1791641647" timestamp="2026-10-10" -->
<!-- gitpulse:contribution index="1791661589" timestamp="2026-10-10" -->
<!-- gitpulse:contribution index="1791682416" timestamp="2026-10-11" -->
<!-- gitpulse:contribution index="1791729555" timestamp="2026-10-11" -->
<!-- gitpulse:contribution index="1791748499" timestamp="2026-10-11" -->
<!-- gitpulse:contribution index="1791770643" timestamp="2026-10-12" -->
<!-- gitpulse:contribution index="1791825809" timestamp="2026-10-12" -->
<!-- gitpulse:contribution index="1791861672" timestamp="2026-10-13" -->
<!-- gitpulse:contribution index="1791905734" timestamp="2026-10-13" -->
<!-- gitpulse:contribution index="1791925166" timestamp="2026-10-13" -->
<!-- gitpulse:contribution index="1791941754" timestamp="2026-10-14" -->
<!-- gitpulse:contribution index="1791983938" timestamp="2026-10-14" -->
<!-- gitpulse:contribution index="1792007918" timestamp="2026-10-14" -->
<!-- gitpulse:contribution index="1792026763" timestamp="2026-10-15" -->
<!-- gitpulse:contribution index="1792069473" timestamp="2026-10-15" -->
<!-- gitpulse:contribution index="1792093316" timestamp="2026-10-15" -->
<!-- gitpulse:contribution index="1792112400" timestamp="2026-10-16" -->
<!-- gitpulse:contribution index="1792155670" timestamp="2026-10-16" -->
<!-- gitpulse:contribution index="1792178358" timestamp="2026-10-16" -->
<!-- gitpulse:contribution index="1792199031" timestamp="2026-10-17" -->
<!-- gitpulse:contribution index="1792238309" timestamp="2026-10-17" -->
<!-- gitpulse:contribution index="1792260589" timestamp="2026-10-17" -->
<!-- gitpulse:contribution index="1792283962" timestamp="2026-10-18" -->
<!-- gitpulse:contribution index="1792326415" timestamp="2026-10-18" -->
<!-- gitpulse:contribution index="1792348060" timestamp="2026-10-18" -->
<!-- gitpulse:contribution index="1792370953" timestamp="2026-10-19" -->
<!-- gitpulse:contribution index="1792423039" timestamp="2026-10-19" -->
<!-- gitpulse:contribution index="1792443168" timestamp="2026-10-19" -->
<!-- gitpulse:contribution index="1792460128" timestamp="2026-10-20" -->
<!-- gitpulse:contribution index="1792502458" timestamp="2026-10-20" -->
<!-- gitpulse:contribution index="1792525787" timestamp="2026-10-20" -->
<!-- gitpulse:contribution index="1792545472" timestamp="2026-10-21" -->
<!-- gitpulse:contribution index="1792589214" timestamp="2026-10-21" -->
<!-- gitpulse:contribution index="1792612519" timestamp="2026-10-21" -->
<!-- gitpulse:contribution index="1792631621" timestamp="2026-10-22" -->
<!-- gitpulse:contribution index="1792675684" timestamp="2026-10-22" -->
<!-- gitpulse:contribution index="1792698284" timestamp="2026-10-22" -->
<!-- gitpulse:contribution index="1792717979" timestamp="2026-10-23" -->
<!-- gitpulse:contribution index="1792760699" timestamp="2026-10-23" -->
<!-- gitpulse:contribution index="1792784818" timestamp="2026-10-23" -->
<!-- gitpulse:contribution index="1792804935" timestamp="2026-10-24" -->
<!-- gitpulse:contribution index="1792844839" timestamp="2026-10-24" -->
<!-- gitpulse:contribution index="1792866923" timestamp="2026-10-24" -->
<!-- gitpulse:contribution index="1792889420" timestamp="2026-10-25" -->
<!-- gitpulse:contribution index="1792933060" timestamp="2026-10-25" -->
<!-- gitpulse:contribution index="1792953829" timestamp="2026-10-25" -->
<!-- gitpulse:contribution index="1792976317" timestamp="2026-10-26" -->
<!-- gitpulse:contribution index="1793026301" timestamp="2026-10-26" -->
<!-- gitpulse:contribution index="1793048018" timestamp="2026-10-26" -->
<!-- gitpulse:contribution index="1793065750" timestamp="2026-10-27" -->
<!-- gitpulse:contribution index="1793109522" timestamp="2026-10-27" -->
<!-- gitpulse:contribution index="1793132792" timestamp="2026-10-27" -->
<!-- gitpulse:contribution index="1793152882" timestamp="2026-10-28" -->
<!-- gitpulse:contribution index="1793199106" timestamp="2026-10-28" -->
<!-- gitpulse:contribution index="1793220403" timestamp="2026-10-28" -->
<!-- gitpulse:contribution index="1793239580" timestamp="2026-10-29" -->
<!-- gitpulse:contribution index="1793285818" timestamp="2026-10-29" -->
<!-- gitpulse:contribution index="1793307174" timestamp="2026-10-29" -->
<!-- gitpulse:contribution index="1793327069" timestamp="2026-10-30" -->
<!-- gitpulse:contribution index="1793371815" timestamp="2026-10-30" -->
<!-- gitpulse:contribution index="1793391866" timestamp="2026-10-30" -->
<!-- gitpulse:contribution index="1793412090" timestamp="2026-10-31" -->
<!-- gitpulse:contribution index="1793456275" timestamp="2026-10-31" -->
<!-- gitpulse:contribution index="1793475839" timestamp="2026-10-31" -->
<!-- gitpulse:contribution index="1793497895" timestamp="2026-11-01" -->
<!-- gitpulse:contribution index="1793544309" timestamp="2026-11-01" -->
<!-- gitpulse:contribution index="1793563909" timestamp="2026-11-01" -->
<!-- gitpulse:contribution index="1793585217" timestamp="2026-11-02" -->
<!-- gitpulse:contribution index="1793641810" timestamp="2026-11-02" -->
<!-- gitpulse:contribution index="1793677803" timestamp="2026-11-03" -->
<!-- gitpulse:contribution index="1793720981" timestamp="2026-11-03" -->
<!-- gitpulse:contribution index="1793741387" timestamp="2026-11-03" -->
<!-- gitpulse:contribution index="1793760889" timestamp="2026-11-04" -->
<!-- gitpulse:contribution index="1793807846" timestamp="2026-11-04" -->
<!-- gitpulse:contribution index="1793828762" timestamp="2026-11-04" -->
<!-- gitpulse:contribution index="1793848228" timestamp="2026-11-05" -->
<!-- gitpulse:contribution index="1793895004" timestamp="2026-11-05" -->
<!-- gitpulse:contribution index="1793934665" timestamp="2026-11-06" -->
<!-- gitpulse:contribution index="1793979586" timestamp="2026-11-06" -->
<!-- gitpulse:contribution index="1793999794" timestamp="2026-11-06" -->
<!-- gitpulse:contribution index="1794018735" timestamp="2026-11-07" -->
<!-- gitpulse:contribution index="1794062437" timestamp="2026-11-07" -->
<!-- gitpulse:contribution index="1794081183" timestamp="2026-11-07" -->
<!-- gitpulse:contribution index="1794103399" timestamp="2026-11-08" -->
<!-- gitpulse:contribution index="1794149168" timestamp="2026-11-08" -->
<!-- gitpulse:contribution index="1794168734" timestamp="2026-11-08" -->
<!-- gitpulse:contribution index="1794190958" timestamp="2026-11-09" -->
<!-- gitpulse:contribution index="1794248472" timestamp="2026-11-09" -->
<!-- gitpulse:contribution index="1794284956" timestamp="2026-11-10" -->
<!-- gitpulse:contribution index="1794326782" timestamp="2026-11-10" -->
<!-- gitpulse:contribution index="1794364320" timestamp="2026-11-11" -->
<!-- gitpulse:contribution index="1794412316" timestamp="2026-11-11" -->
<!-- gitpulse:contribution index="1794436129" timestamp="2026-11-11" -->
<!-- gitpulse:contribution index="1794454625" timestamp="2026-11-12" -->
<!-- gitpulse:contribution index="1794501309" timestamp="2026-11-12" -->
<!-- gitpulse:contribution index="1794539320" timestamp="2026-11-13" -->
<!-- gitpulse:contribution index="1794585317" timestamp="2026-11-13" -->
<!-- gitpulse:contribution index="1794606521" timestamp="2026-11-13" -->
<!-- gitpulse:contribution index="1794624868" timestamp="2026-11-14" -->
<!-- gitpulse:contribution index="1794667574" timestamp="2026-11-14" -->
<!-- gitpulse:contribution index="1794687946" timestamp="2026-11-14" -->
<!-- gitpulse:contribution index="1794709438" timestamp="2026-11-15" -->
<!-- gitpulse:contribution index="1794756124" timestamp="2026-11-15" -->
<!-- gitpulse:contribution index="1794775780" timestamp="2026-11-15" -->
<!-- gitpulse:contribution index="1794796461" timestamp="2026-11-16" -->
<!-- gitpulse:contribution index="1794851845" timestamp="2026-11-16" -->
<!-- gitpulse:contribution index="1794891433" timestamp="2026-11-17" -->
<!-- gitpulse:contribution index="1794936180" timestamp="2026-11-17" -->
<!-- gitpulse:contribution index="1794974489" timestamp="2026-11-18" -->
<!-- gitpulse:contribution index="1795021023" timestamp="2026-11-18" -->
<!-- gitpulse:contribution index="1795060694" timestamp="2026-11-19" -->
<!-- gitpulse:contribution index="1795107823" timestamp="2026-11-19" -->
<!-- gitpulse:contribution index="1795146704" timestamp="2026-11-20" -->
<!-- gitpulse:contribution index="1795192945" timestamp="2026-11-20" -->
<!-- gitpulse:contribution index="1795232691" timestamp="2026-11-21" -->
<!-- gitpulse:contribution index="1795276465" timestamp="2026-11-21" -->
<!-- gitpulse:contribution index="1795296421" timestamp="2026-11-21" -->
<!-- gitpulse:contribution index="1795315770" timestamp="2026-11-22" -->
<!-- gitpulse:contribution index="1795362946" timestamp="2026-11-22" -->
<!-- gitpulse:contribution index="1795383271" timestamp="2026-11-22" -->
<!-- gitpulse:contribution index="1795404631" timestamp="2026-11-23" -->
<!-- gitpulse:contribution index="1795463474" timestamp="2026-11-23" -->
<!-- gitpulse:contribution index="1795502767" timestamp="2026-11-24" -->
<!-- gitpulse:contribution index="1795548015" timestamp="2026-11-24" -->
<!-- gitpulse:contribution index="1795583608" timestamp="2026-11-25" -->
<!-- gitpulse:contribution index="1795631156" timestamp="2026-11-25" -->
<!-- gitpulse:contribution index="1795668124" timestamp="2026-11-26" -->
<!-- gitpulse:contribution index="1795716478" timestamp="2026-11-26" -->
<!-- gitpulse:contribution index="1795754849" timestamp="2026-11-27" -->
<!-- gitpulse:contribution index="1795801859" timestamp="2026-11-27" -->
<!-- gitpulse:contribution index="1795840297" timestamp="2026-11-28" -->
<!-- gitpulse:contribution index="1795883883" timestamp="2026-11-28" -->
<!-- gitpulse:contribution index="1795922922" timestamp="2026-11-29" -->
<!-- gitpulse:contribution index="1795970618" timestamp="2026-11-29" -->
<!-- gitpulse:contribution index="1796010991" timestamp="2026-11-30" -->
<!-- gitpulse:contribution index="1796071796" timestamp="2026-11-30" -->
<!-- gitpulse:contribution index="1796124596" timestamp="2026-12-01" -->
<!-- gitpulse:contribution index="1796218492" timestamp="2026-12-02" -->
<!-- gitpulse:contribution index="1796320274" timestamp="2026-12-03" -->
<!-- gitpulse:contribution index="1796383566" timestamp="2026-12-04" -->
<!-- gitpulse:contribution index="1796425148" timestamp="2026-12-04" -->
<!-- gitpulse:contribution index="1796443929" timestamp="2026-12-05" -->
<!-- gitpulse:contribution index="1796489367" timestamp="2026-12-05" -->
<!-- gitpulse:contribution index="1796528479" timestamp="2026-12-06" -->
<!-- gitpulse:contribution index="1796575742" timestamp="2026-12-06" -->
<!-- gitpulse:contribution index="1796615984" timestamp="2026-12-07" -->
<!-- gitpulse:contribution index="1796678742" timestamp="2026-12-07" -->
<!-- gitpulse:contribution index="1796716856" timestamp="2026-12-08" -->
<!-- gitpulse:contribution index="1796780373" timestamp="2026-12-09" -->
<!-- gitpulse:contribution index="1796857537" timestamp="2026-12-09" -->
<!-- gitpulse:contribution index="1796951249" timestamp="2026-12-11" -->
<!-- gitpulse:contribution index="1797037823" timestamp="2026-12-12" -->
<!-- gitpulse:contribution index="1797118938" timestamp="2026-12-12" -->
<!-- gitpulse:contribution index="1797204571" timestamp="2026-12-13" -->
<!-- gitpulse:contribution index="1797309050" timestamp="2026-12-15" -->
<!-- gitpulse:contribution index="1797391725" timestamp="2026-12-16" -->
<!-- gitpulse:contribution index="1797446356" timestamp="2026-12-16" -->
<!-- gitpulse:contribution index="1797476454" timestamp="2026-12-17" -->
<!-- gitpulse:contribution index="1797519134" timestamp="2026-12-17" -->
<!-- gitpulse:contribution index="1797538662" timestamp="2026-12-17" -->
<!-- gitpulse:contribution index="1797558997" timestamp="2026-12-18" -->
<!-- gitpulse:contribution index="1797604865" timestamp="2026-12-18" -->
<!-- gitpulse:contribution index="1797625128" timestamp="2026-12-18" -->
<!-- gitpulse:contribution index="1797645246" timestamp="2026-12-19" -->
<!-- gitpulse:contribution index="1797688311" timestamp="2026-12-19" -->
<!-- gitpulse:contribution index="1797708625" timestamp="2026-12-19" -->
<!-- gitpulse:contribution index="1797730824" timestamp="2026-12-20" -->
<!-- gitpulse:contribution index="1797775476" timestamp="2026-12-20" -->
<!-- gitpulse:contribution index="1797796034" timestamp="2026-12-20" -->
<!-- gitpulse:contribution index="1797817749" timestamp="2026-12-21" -->
<!-- gitpulse:contribution index="1797874521" timestamp="2026-12-21" -->
<!-- gitpulse:contribution index="1797910856" timestamp="2026-12-22" -->
<!-- gitpulse:contribution index="1797953647" timestamp="2026-12-22" -->
<!-- gitpulse:contribution index="1797974056" timestamp="2026-12-22" -->
<!-- gitpulse:contribution index="1797995089" timestamp="2026-12-23" -->
<!-- gitpulse:contribution index="1798039831" timestamp="2026-12-23" -->
<!-- gitpulse:contribution index="1798059855" timestamp="2026-12-23" -->
<!-- gitpulse:contribution index="1798081214" timestamp="2026-12-24" -->
<!-- gitpulse:contribution index="1798125967" timestamp="2026-12-24" -->
<!-- gitpulse:contribution index="1798146050" timestamp="2026-12-24" -->
<!-- gitpulse:contribution index="1798167233" timestamp="2026-12-25" -->
<!-- gitpulse:contribution index="1798212513" timestamp="2026-12-25" -->
<!-- gitpulse:contribution index="1798232817" timestamp="2026-12-25" -->
<!-- gitpulse:contribution index="1798253169" timestamp="2026-12-26" -->
<!-- gitpulse:contribution index="1798296047" timestamp="2026-12-26" -->
<!-- gitpulse:contribution index="1798314949" timestamp="2026-12-26" -->
<!-- gitpulse:contribution index="1798337748" timestamp="2026-12-27" -->
<!-- gitpulse:contribution index="1798383863" timestamp="2026-12-27" -->
<!-- gitpulse:contribution index="1798402918" timestamp="2026-12-27" -->
<!-- gitpulse:contribution index="1798425591" timestamp="2026-12-28" -->
<!-- gitpulse:contribution index="1798482839" timestamp="2026-12-28" -->
<!-- gitpulse:contribution index="1798518801" timestamp="2026-12-29" -->
<!-- gitpulse:contribution index="1798560821" timestamp="2026-12-29" -->
<!-- gitpulse:contribution index="1798600485" timestamp="2026-12-30" -->
<!-- gitpulse:contribution index="1798645939" timestamp="2026-12-30" -->
<!-- gitpulse:contribution index="1798667296" timestamp="2026-12-30" -->
<!-- gitpulse:contribution index="1798687511" timestamp="2026-12-31" -->
<!-- gitpulse:contribution index="1798732746" timestamp="2026-12-31" -->
<!-- gitpulse:contribution index="1798753675" timestamp="2026-12-31" -->
<!-- gitpulse:contribution index="1798774277" timestamp="2027-01-01" -->
<!-- gitpulse:contribution index="1798820540" timestamp="2027-01-01" -->
<!-- gitpulse:contribution index="1798859079" timestamp="2027-01-02" -->
