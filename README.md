# Frontend Mentor - Stats preview card component solution

This is a solution to the [Stats preview card component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/stats-preview-card-component-8JqbgoU62). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)
- [Acknowledgments](#acknowledgments)


## Overview

### The challenge

Users should be able to:

- View the optimal layout depending on their device's screen size

### Screenshot

![A screenshot oa the stats preview card component](./images/Annotation%202026-12-26%20075302.png)

### Links

- Solution URL: (https://github.com/MahmoudAlqirsh/Stats-preview-card-component)
- Live Site URL: (https://mahmoudalqirsh.github.io/Stats-preview-card-component/)

## My process

### Built with

- Semantic HTML5 markup
- Accessibility features with `role="img"` and `aria-label` to the background-image
- CSS custom properties
- Use Flexbox
- Use CSS Grid
- Use logical features in css like (`margin-block-end`).
- Use `background-blend-mode` feature to add purple layer on the image
- responsive workflow start from descktop first using `@media (max-width: 768px)`
- Google Fonts ([Inter](https://fonts.google.com/specimen/Inter) and [Lexend Deca](https://fonts.google.com/specimen/Lexend+Deca)).

### What I learned

- I focused on combining Css grid and flexbox in this project and control the color layer on the image without adding elements, addition and rearrangement the content with a responsive manner between desktop and mobile monitor
- **Purple image overlay without extra elements:** Blending the accent color directly with the background image using `background-blend-mode: multiply` kept the markup simple.
- **Explicit Grid positioning for responsive reordering:** Keeping the image first in the HTML made mobile stacking natural, while placing `.image` and `.content` on opposite columns handled the desktop layout.

```css
.container .image {
  background-color: var(--Purple-accent);
  background-image: url("images/image-header-desktop.jpg");
  background-blend-mode: multiply;
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
  grid-column: 2 / 3;
  grid-row: 1;
}

@media (max-width: 768px) {
  .container .image {
    background-image: url("images/image-header-mobile.jpg");
    grid-column: 1 / -1;
    grid-row: 1;
    min-height: 240px;
  }
}
```

- **Accessible CSS background image:** Since the header image is rendered via CSS rather than an `<img>` tag, adding `role="img"` and a descriptive `aria-label` provides context for screen readers.

```html
<div class="image" role="img" aria-label="team collaborating at a desk"></div>
```

- **CSS logical properties and Flexbox stats row:** Using `margin-block-end` alongside `display: flex` with `gap` made spacing easier to maintain and straightforward to switch to a stacked column on smaller screens.

### Continued development

In future projects, I plan to focus on:

- Practicing a **mobile-first workflow** using `min-width` media queries
- Using the `<picture>` element with `<img>` for responsive art direction instead of background images
- Building larger multi-column layouts and full landing pages to sharpen CSS Grid and Flexbox skills