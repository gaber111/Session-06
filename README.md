<div align="center">

# 🎨 Session 06: CSS Introduction & Colors

**Front-End Track · Lecture 6 · Task 06**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Status](https://img.shields.io/badge/Task-Completed-success?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-Beginner-blue?style=for-the-badge)

*Linking CSS to HTML, selectors, specificity, and the CSS color systems.*

</div>

---

## 📑 Table of Contents

- [📌 Overview](#-overview)
- [📂 Project Structure](#-project-structure)
- [🚀 Getting Started](#-getting-started)
- [📚 Lecture Summary](#-lecture-summary)
  - [1. Why CSS?](#1-why-css)
  - [2. Three ways to add CSS](#2-three-ways-to-add-css)
  - [3. Linking an external file](#3-linking-an-external-file)
  - [4. Selectors](#4-selectors)
  - [5. Specificity](#5-specificity)
  - [6. Color systems](#6-color-systems)
- [🧪 The Task](#-the-task)
- [🐛 Lesson Learned: the hwb gray problem](#-lesson-learned-the-hwb-gray-problem)
- [🔬 Research](#-research)
- [✅ Checklist](#-checklist)
- [👤 Author](#-author)

---

## 📌 Overview

This repository holds the work for **Session 06**. The session introduces **CSS** and uses it for the first time to style an HTML page. The task is a small page with one heading (`Hello World`) styled through an external stylesheet, used to practice every way of writing a color in CSS.

| | |
|---|---|
| **Topic** | CSS basics, selectors, specificity, colors |
| **Language** | HTML5, CSS3 |
| **Main files** | `index.html`, `css/Style.css` |
| **Output** | A green `Hello World` heading |

---

## 📂 Project Structure

```text
Session-06/
├── index.html              # The page (links the stylesheet)
├── css/
│   └── Style.css           # Styles and color practice
├── research/
│   └── css-colors-research.pdf   # Visual guide to CSS colors
├── OUTPUT.pdf              # Final rendered result
└── NOTES.pdf               # Lecture notes
```

---

## 🚀 Getting Started

```bash
# 1. Clone the repository
git clone https://github.com/gaber111/Session-06.git

# 2. Enter the folder
cd Session-06

# 3. Open the page in your browser
#    (double-click index.html, or use the Live Server extension in VS Code)
```

> [!NOTE]
> No build step and no dependencies. Plain HTML and CSS.

---

## 📚 Lecture Summary

### 1. Why CSS?

HTML gives a page its **structure and content**. CSS controls its **presentation**: colors, fonts, spacing, layout. Keeping them separate means you can restyle a whole site without touching its content.

| HTML | CSS |
|------|-----|
| What is on the page | How it looks |
| `<h2>Hello World</h2>` | `color: green;` |

### 2. Three ways to add CSS

<details>
<summary><b>① Inline</b>: inside the element's <code>style</code> attribute</summary>

```html
<h2 style="color: gold;">Hello World</h2>
```

Affects one element only. Hard to maintain.

</details>

<details>
<summary><b>② Internal</b>: inside a <code>&lt;style&gt;</code> tag in <code>&lt;head&gt;</code></summary>

```html
<head>
  <style>
    h2 { color: gold; }
  </style>
</head>
```

Affects the whole page, but only that page.

</details>

<details open>
<summary><b>③ External</b>: a separate <code>.css</code> file (used in this task)</summary>

```html
<head>
  <link rel="stylesheet" href="css/Style.css">
</head>
```

One file can style many pages. This is the cleanest and most common approach.

</details>

| Method | Scope | Reusable | Used here |
|--------|-------|:--------:|:---------:|
| Inline | One element | ❌ | ❌ |
| Internal | One page | ❌ | ❌ |
| External | Many pages | ✅ | ✅ |

### 3. Linking an external file

```html
<link rel="stylesheet" href="css/Style.css">
```

| Part | Purpose | Note |
|------|---------|------|
| `link` | Connects an outside resource | Goes inside `<head>` |
| `rel="stylesheet"` | Says the file is a stylesheet | |
| `href` | Relative path to the CSS file | Case sensitive on servers: `Style.css` is not `style.css` |

### 4. Selectors

A selector chooses which elements a rule applies to.

| Selector | Syntax | Matches | Example |
|----------|--------|---------|---------|
| Tag | `h2` | Every `<h2>` | `h2 { color: gold; }` |
| Class | `.demo` | Every element with `class="demo"` | `.demo { color: gold; }` |
| ID | `#title` | The one element with `id="title"` | `#title { color: gold; }` |

```html
<h2 class="demo">Hello World</h2>
```

```css
.demo {
    color: gold;
}
```

> [!TIP]
> A class can be reused on many elements. An id should be used once per page.

### 5. Specificity

When several rules target the same element, the more **specific** selector wins:

```text
inline style   >   #id   >   .class   >   tag
```

<details>
<summary><b>Example</b></summary>

```html
<h2 id="title" class="demo">Hello</h2>
```

```css
h2     { color: red;   }   /* tag   (weakest)   */
.demo  { color: blue;  }   /* class             */
#title { color: green; }   /* id    (wins here) */
```

Result: the heading is **green**.

</details>

When two rules have the **same** specificity, the **last one** in the file wins.

### 6. Color systems

`color` sets the text color. Its default is black (`canvastext`). The background is a different property: `background-color`.

| Format | Example | Meaning | Range |
|--------|---------|---------|-------|
| Name | `gold` | A named color | Names only |
| HEX | `#22ff00` | Red, green, blue as 2 hex digits each (`#f00` = `#ff0000`) | `00` to `ff` per channel |
| `rgb()` | `rgb(106, 8, 8)` | Red, green, blue | 0 to 255 |
| `rgba()` | `rgba(255, 0, 0, 0.5)` | `rgb` plus alpha (opacity) | alpha 0 (clear) to 1 (solid) |
| `hsl()` | `hsl(120, 100%, 50%)` | Hue, saturation, lightness | hue 0 to 360, others 0 to 100% |
| `hsla()` | `hsla(240, 100%, 50%, 0.5)` | `hsl` plus alpha | alpha 0 to 1 |
| `hwb()` | `hwb(120 10% 10%)` | Hue, whiteness, blackness | hue 0 to 360, others 0 to 100% |

<details>
<summary><b>🎡 Hue wheel (hsl and hwb)</b></summary>

| Hue | 0 / 360 | 60 | 120 | 180 | 240 | 300 |
|-----|:-------:|:--:|:---:|:---:|:---:|:---:|
| Color | 🔴 Red | 🟡 Yellow | 🟢 Green | 🔵 Cyan | 🔷 Blue | 🟣 Magenta |

- `hsl` lightness: **0%** = black, **50%** = pure color, **100%** = white.
- `hsl` saturation: **0%** = gray, **100%** = full color.

</details>

<details>
<summary><b>🧭 Which format should I use?</b></summary>

| Situation | Best choice |
|-----------|-------------|
| Quick test | Named color |
| Colors copied from a design tool | HEX |
| Need transparency | `rgba()` or `hsla()` |
| Lighter or darker versions of one color | `hsl()` (change only lightness) |

</details>

---

## 🧪 The Task

**`index.html`**

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <link rel="stylesheet" href="css/Style.css">
</head>
<body>
    <h2 class="demo">Hello World</h2>
</body>
</html>
```

**`css/Style.css`**

```css
.demo {
    /* only the last declaration applies, so the others are commented out */
    /* color: gold; */
    /* color: rgb(106, 8, 8); */
    /* color: #22ff00; */
    /* color: rgba(255, 0, 0, 0.5); */
    /* color: hsl(120, 100%, 50%); */
    /* color: hsla(240, 100%, 50%, 0.5); */
    color: hwb(120 10% 10%);
}
```

> [!IMPORTANT]
> When the same property is written more than once in a rule, the browser applies the **last valid** declaration. A line with a syntax error is skipped, so the one before it applies.

<details>
<summary><b>👀 Expected result</b></summary>

A page with a single green **Hello World** heading. See `OUTPUT.pdf`.

</details>

---

## 🐛 Lesson Learned: the hwb gray problem

```css
color: hwb(120, 100%, 50%);   /* ❌ renders gray */
color: hwb(120 10% 10%);      /* ✅ green */
```

In `hwb`, whiteness and blackness add up. If **whiteness + blackness is 100% or more**, the browser has no room left for the hue and the result is a gray. Keep both values low (for example 10% and 10%) to see the real color. Modern syntax uses spaces, not commas.

---

## 🔬 Research

The folder [`research/`](./research) contains `css-colors-research.pdf`, a visual guide covering color values, the main formats, the hue wheel, and the newer formats (`oklch`, `color-mix`). Sources used: **W3C CSS Color Module** and **MDN Web Docs**.

---

## ✅ Checklist

- [x] Create `index.html` with a heading
- [x] Link an external stylesheet with `<link rel="stylesheet">`
- [x] Style the heading with a class selector (`.demo`)
- [x] Practice name, HEX, rgb, rgba, hsl, hsla, and hwb colors
- [x] Find and fix the `hwb` gray problem
- [x] Write a color research guide
- [x] Export `OUTPUT.pdf` and notes

---

## 👤 Author

**Ahmed Gaber**: Front-End Track, Mansoura University

[![GitHub](https://img.shields.io/badge/GitHub-gaber111-181717?style=flat&logo=github)](https://github.com/gaber111)

<div align="center">

⭐ *Part of a session-by-session Front-End learning series.*

</div>
