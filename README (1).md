# Frontend Mentor - Stats preview card component solution

This is my solution to the [Stats preview card component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/stats-preview-card-component-8JqbgoU62). It is a responsive card that shows a short message, three statistics and a purple-tinted photo.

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
  - [AI collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- View the optimal layout depending on their device's screen size

### Screenshot

![Desktop view of the stats preview card](./screenshot.png)

### Links

- Solution URL: [Add solution URL here](https://your-solution-url.com)
- Live Site URL: [Add live site URL here](https://your-live-site-url.com)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- Mobile-first workflow

### What I learned

**Mobile-first layout with one media query.** I wrote the mobile styles first, then used a single media query to place the text and image side by side on larger screens. `flex-direction: row-reverse` puts the image on the right even though it comes first in the HTML.

```css
@media (min-width: 900px) {
  .card {
    display: flex;
    flex-direction: row-reverse;
  }
}
```

**Tinting a photo purple.** I gave the image container a purple background and blended the photo into it:

```css
.image-box {
  background-color: var(--color-accent);
}

.image-box img {
  mix-blend-mode: multiply;
  opacity: 0.75;
}
```

**Showing a different image on mobile and desktop.** The `<picture>` element lets the browser pick the right image for the screen size:

```html
<picture class="image-box">
  <source media="(min-width: 900px)" srcset="images/image-header-desktop.jpg">
  <img src="images/image-header-mobile.jpg" alt="People working together in an office">
</picture>
```

**Selectors can match more than you expect.** At first I styled the paragraph with `.text-box p`, which also styled the small stat labels. Giving the paragraph its own class (`.description`) fixed it.

### Continued development

- Using `rem` units for font sizes so the text grows when people increase their browser's text size
- Choosing the right HTML elements, such as a description list (`<dl>`) for the stats
- Committing my work in small steps as I build

### Useful resources

- [MDN: The picture element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/picture) - how to show different images at different screen sizes
- [MDN: mix-blend-mode](https://developer.mozilla.org/en-US/docs/Web/CSS/mix-blend-mode) - how the purple image overlay works
- [CSS-Tricks: A Complete Guide to Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/) - a visual guide to Flexbox

### AI collaboration

I used Claude, an AI assistant, to help build this project and to explain the code. I asked it to explain the parts I didn't understand, such as how the Google Fonts link works and how the purple overlay is made.

## Author

- Frontend Mentor - [@yourusername](https://www.frontendmentor.io/profile/yourusername)
