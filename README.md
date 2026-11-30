# Omnifood

Landing page for **Omnifood**, an AI-powered food subscription that delivers a healthy meal to your door every single day of the year.

Users tell the app what they like and dislike, the AI builds a personal weekly meal plan, and partner restaurants cook and deliver every meal. This repo is the marketing website for that idea: a single, fully responsive page that explains the service and gets visitors to sign up for a free first meal.

## Preview

On a desktop:

![Omnifood hero section on a desktop screen](docs/screenshot-desktop.png)

On a phone, where the navigation turns into a menu button:

<img src="docs/screenshot-mobile.png" alt="Omnifood hero section on a phone screen" width="260">

## What's on the page

| Section | What it shows |
| --- | --- |
| Hero | Headline, call to action and social proof (250,000+ meals delivered) |
| As featured in | Press logos (TechCrunch, Forbes, Business Insider, The New York Times, USA Today) |
| How it works | The 3 steps: pick your tastes, approve your weekly plan, receive your meals |
| Meals | Sample meals with calories, NutriScore and ratings, plus the diets Omnifood works with |
| Testimonials | Customer reviews and a photo gallery |
| Pricing | Two plans: **Starter** ($399) and **Complete** ($649) |
| Sign up | "Get your first meal for free" form |
| Footer | Logo, social links and site navigation |

## Features

- Fully responsive layout, from large desktops down to small phones
- Mobile navigation menu that opens and closes with a button
- Smooth scrolling when you click a link in the navigation
- Sticky navigation bar that appears once you scroll past the hero section
- Footer year that updates itself
- Images below the fold load lazily as you scroll, and each one has its size set so the page does not jump while they load
- Sign-up form with required fields and a "where did you hear from us?" dropdown

## Tech stack

No framework and no build step. It is plain front-end code:

- **HTML5** with semantic tags (`header`, `nav`, `main`, `section`, `figure`, `footer`)
- **CSS3** with Flexbox and CSS Grid, split into three files: general rules, page styles and media queries
- **Vanilla JavaScript** for the mobile menu, smooth scrolling, sticky navigation and the footer year
- [Rubik](https://fonts.google.com/specimen/Rubik) font from Google Fonts
- [Ionicons](https://ionic.io/ionicons) for the icons
- [smoothscroll-polyfill](https://github.com/iamdustan/smoothscroll) so smooth scrolling also works in older Safari

Brand color: `#e67e22`

## Responsive design

The layout is written for desktop first and adapts with `max-width` media queries at 84em, 75em, 59em, 44em and 34em (see `css/queries.css`).

## Design notes

The design rules are written as a comment at the top of `css/general.css`. Here is the short version.

**Colors**

| Role | Values |
| --- | --- |
| Primary | `#e67e22` |
| Tints | `#fdf2e9`, `#fae5d3`, `#eb984e` |
| Shades | `#cf711f`, `#45260a` |
| Greys | `#888`, `#767676`, `#6f6f6f`, `#555`, `#333` |

`#767676` is the lightest grey used on white, and `#6f6f6f` the lightest used on the `#fdf2e9` tint, so the text stays readable.

**Typography**

- Font: Rubik, in weights 400, 500, 600 and 700
- Font sizes (px): 10, 12, 14, 16, 18, 20, 24, 30, 36, 44, 52, 62, 74, 86, 98
- Paragraph line height: 1.6

**Spacing and shape**

- Spacing scale (px): 2, 4, 8, 12, 16, 24, 32, 48, 64, 80, 96, 128
- Border radius: 9px by default, 11px for the meal cards
- One soft shadow, used on the meal cards: `0 2.4rem 4.8rem rgba(0, 0, 0, 0.075)`

**Units**

The root font size is set to 62.5%, so `1rem` equals 10px. That makes the sizes easy to calculate, and they still grow if a user raises the font size in their browser. The page content is capped at `120rem` (1200px) wide.

## Project structure

```
Omnifood/
├── index.html            The whole page
├── css/
│   ├── general.css       Design notes, reset, grid, headings, buttons, shared helpers
│   ├── style.css         Styles for each section of the page
│   └── queries.css       Media queries for tablets and phones
├── js/
│   └── script.js         Mobile nav, smooth scroll, sticky nav, footer year
├── img/                  Logo, favicons, hero, meals, customers, gallery, app screens
├── docs/                 Screenshots shown in this README
├── content.md            Copy and brand brief used to write the page
├── .gitignore            Files git should skip (system files, editor settings, .env)
├── LICENSE               MIT license for the code
└── manifest.webmanifest  Web app manifest with the app icons
```

## Run it locally

There is nothing to install. Clone the repo and open the page:

```bash
git clone https://github.com/beRajeevKumar/Omnifood.git
cd Omnifood
open index.html
```

Or serve it with a small local server, which behaves more like a real website:

```bash
python3 -m http.server 8000
```

Then visit <http://localhost:8000>.

The fonts, icons and smooth-scroll polyfill load from the internet (Google Fonts and unpkg), so you need to be online to see the page exactly as designed.

## Notes

- The sign-up form has the `netlify` attribute, so it is ready for [Netlify Forms](https://docs.netlify.com/forms/setup/). On its own it does not send the data anywhere.
- `content.md` holds the original copy and brand brief, handy if you want to change the text.

## Known limitations and ideas

This is a front-end practice project, so a few things are still unfinished. Nothing here is broken, but these are good next steps:

- **Placeholder links.** 17 links point to `#` and go nowhere yet: the "See all recipes" link, both "Start eating well" plan buttons, the three social icons and the 11 footer links.
- **Sign-up form.** It has no backend. The "Sign up now" button needs Netlify Forms or an API endpoint to store the sign-ups.
- **License.** There is no license file yet. Pick one before sharing the code publicly.

## Credits

Built while learning front-end development, following Jonas Schmedtmann's HTML and CSS course. The Omnifood idea, brand brief and design come from that course.

## License

The source code is released under the [MIT License](LICENSE). You can use it, copy it and change it, as long as you keep the copyright notice.

The license covers the code only. The Omnifood brand, text and images come from the course (see Credits above) and may have their own terms.

## Author

[Rajeev Kumar](https://github.com/beRajeevKumar)
