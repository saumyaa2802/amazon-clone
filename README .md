# Amazon Homepage Clone

A responsive clone of the Amazon.com homepage built with HTML5 and CSS3. It recreates the main layout: the top navigation bar with search, the category panel, the hero banner, a grid of product category sections, and the multi-column footer.

> This is an educational project. It is not affiliated with, endorsed by, or sponsored by Amazon.com, Inc. The Amazon logo and name belong to their respective owners.

## Preview

### Navigation bar and hero banner
![Navigation bar and hero banner](screenshots/01-navbar-hero.png)

### Category card
![Cosmetics category card](screenshots/02-category-card.png)

### Footer links
![Footer link columns](screenshots/03-footer-links.png)

### Footer bottom
![Footer logo and legal links](screenshots/04-footer-bottom.png)

## Features

- Navigation bar with logo, delivery location, search bar, sign-in, returns and cart
- Category panel with hover highlights
- Hero banner with a message linking to amazon.in
- 12 category cards with images, titles and "See More" links
- Footer with link columns, logo, and legal links
- Responsive layout for desktop, tablet and mobile screens
- Icons from Font Awesome 7.0.1 (loaded from a CDN)

## Built With

- HTML5
- CSS3 (Flexbox, media queries)
- Font Awesome for icons

## Project Structure

```
amazon-clone/
├── index.html
├── style.css
├── README.md
├── screenshots/
│   ├── 01-navbar-hero.png
│   ├── 02-category-card.png
│   ├── 03-footer-links.png
│   └── 04-footer-bottom.png
├── amazonimg.png
├── herosection.jpg
├── box1img.jpg
├── box1img.webp
├── box3_image.jpg
├── box4img.jpg
├── box6img.jpg
├── box7img.jpg
├── box8img.jpg
├── box9img.jpg
├── boxfemalecloth.jpg
├── childclothing.jpg
├── jewellerryimg.jpg
└── maleclothing.jpg
```

All image paths are relative, so keep the images in the same folder as `index.html`.

## How to Run

No build step or installation is needed.

1. Clone or download this repository.
2. Make sure all image files are in the same folder as `index.html`.
3. Open `index.html` in any modern browser.

You need an internet connection for the Font Awesome icons to load.

## Live Demo

<!-- If you publish with GitHub Pages, add the link here: https://<your-username>.github.io/amazon-clone/ -->

## What I Learned

- Structuring a page with semantic sections (`header`, `main`, `section`, `footer`)
- Building a flexible grid with Flexbox and `flex-wrap`
- Using `background-size: cover` and `background-position` for consistent image cards
- Writing media queries so the layout works on different screen sizes

## Possible Improvements

- Replace the `#` placeholder links with real pages
- Add a dropdown for the "All" category menu
- Add a carousel to the hero banner
- Use CSS Grid for the category cards
- Add hover effects to the category cards

## Author

**Saumyaa Agrawal**
B.Tech, Computer Engineering with Cyber Security, LNCTS (RGPV)
GitHub: [saumyaa2802](https://github.com/saumyaa2802)

## License

This project is for learning and portfolio purposes only.
