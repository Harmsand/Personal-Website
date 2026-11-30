# harmsandhu.com

The source for my personal site, [harmsandhu.com](https://harmsandhu.com).

I lead platform and AI products that redesign enterprise workflows, so systems handle the routine and people handle what matters. This site is where I show that work and the things I build on my own time.

## Why I built it

A CV says what I've done. I wanted somewhere that shows it: how I think about workflows, AI and the line between what systems should do and what people should do, plus working prototypes people can click through.

I also wanted to build it myself rather than use a template. I'm a product leader, not an engineer, and I wanted to see how far I could take real code by making the product and design calls and using AI as my engineering partner.

## What's on it

- **Document intelligence:** the AI product I lead that turns incoming faxes, scans and files into fields a claims system can use.
- **[Fireside](https://harmsandhu.com/projects/fireside/):** a subscription product for sharing live speakers across companies, built end to end on my own. The case study covers how it was built and what went wrong.
- **[Baseline](https://harmsandhu.com/baseline/):** a clickable prototype of a patient-facing health dashboard that brings lab results and wearable data into one view. It uses synthetic data.

## How it's built

- **[Astro](https://astro.build)** for a fast, static site with almost no JavaScript.
- **GitHub Pages** for free hosting, with a GitHub Action that publishes every push to `main` in about a minute.
- **Claude** as a coding partner. I set the direction, wrote the copy and made the design decisions; Claude wrote most of the code.
- **Plain CSS** with one type system and one accent colour, and no UI framework.

```
src/pages/index.astro     Home page text and sections
src/config.ts             Site name, links and feature switches
src/components/           The document-flow animation and diagrams
src/content/articles/     Writing (hidden until it's ready)
public/                   Prototypes and images
```

## Run it locally

```
npm install
npm run dev
```

Then open http://localhost:4321.

## Get in touch

The best way to reach me is on [LinkedIn](https://linkedin.com/in/harmsandhu).
