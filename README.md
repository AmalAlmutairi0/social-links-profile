# Frontend Mentor - Social links profile solution

This is a solution to the [Social links profile challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/social-links-profile-UG32l9m6dQ). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the component depending on their device's screen size
- See hover states for interactive elements


### Screenshot

**Desktop**
![Desktop view](./screenshot/desktop-screenshot.png)

**Mobile**
![Mobile view](./screenshot/mobile-screenshot.png)

### Links

- Solution URL: [Add your Frontend Mentor solution URL here]
- Live Site URL: [View live site](https://amalalmutairi0.github.io/social-links-profile/)

## My process

### Built with

- Semantic HTML5 markup (`index.html`)
- CSS custom properties (`style.css`)
- Flexbox
- Mobile-first workflow with a `@media (min-width: 768px)` breakpoint

### What I learned

**Styling has to target the element that actually holds the content, not just its container.**

I had `text-align: center` on my `<li>` elements but the link text wasn't centering. The text was inside an `<a>` tag nested in the `<li>`, and links are inline by default, so they only take up as much space as their text. The fix was to make the `<a>` fill its parent and center its own content:

```css
.social-links a {
  display: flex;
  justify-content: center;
  align-items: center;
  width: 100%;
  height: 100%;
}
```

**Rule order in a CSS file matters, not just what's inside a media query.**

I updated a `margin` value inside `@media (min-width: 768px)` and nothing changed. It turned out I had a duplicate rule for the same selector written *after* the media query in the file, and since the later rule wins, it was overriding my responsive change. Media queries need to come after the base rules they're adjusting, not before them.

**A percentage width is only as reliable as its parent's width.**

I set `width: 100%` on my links, but they were showing up narrower than the card itself, with empty space on the side. The `<ul>` wrapping them had `align-items: center` from its flex parent and no explicit width of its own, so it was shrinking to fit its content instead of taking up the full card width. Since `100%` on the `<li>` was calculated from this shrunk `<ul>`, it was too narrow. Adding `width: 100%` to the `<ul>` itself fixed the whole chain:

```css
ul {
  width: 100%;
}
```

I also practiced building mobile-first this time — starting with base styles for small screens and using `min-width` media queries to scale up for desktop, instead of the other way around.

### Continued development

- Get more comfortable deciding `min-width`/`max-width` values based on content (longest text, minimum readable size) instead of guessing a number first.
- Keep practicing tracing a percentage width back through its full parent chain when a layout doesn't behave as expected.

### AI Collaboration

I used Claude during this project as a learning partner rather than a code generator.

- **How I used it:** I described what I was seeing (screenshots, layout issues) and worked through the reasoning with guiding questions until I found the cause myself.
- **What worked well:** Being walked through *why* a percentage width broke, step by step through the parent chain, made the concept click in a way it hadn't before.
- **What I'd do differently:** Test the layout at the smallest required width (320px) earlier, instead of only checking after the design felt "done."

## Author

- Frontend Mentor - [@AmalAlmutairi0](https://www.frontendmentor.io/profile/AmalAlmutairi0)
- GitHub - [AmalAlmutairi0](https://github.com/AmalAlmutairi0)