<div align="center">

# Otakore · Sign-up screen

**A sign-up screen for an anime community, with a split layout, password validation, a social login button and a mobile version.**

[![Live demo](https://img.shields.io/badge/demo-live-C200FB?style=flat-square)](https://betobelch.github.io/otakore-login/)
![HTML](https://img.shields.io/badge/HTML-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
[![MIT License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)

[🇧🇷 Português](README.md) · 🇺🇸 English

</div>

![Otakore sign-up screen: a form on a dark background with purple accents on the left and an anime-style illustration on the right](docs/captura.png)

> Front-end study project (2026). There is no back end: nothing is sent or stored. The interface is in Portuguese.

## The problem

The sign-up screen is someone's first contact with a product and one of the places where people give up most often. It
needs to carry the brand's identity, ask only for what is necessary, flag errors before submitting and work well on a
phone.

## The solution

A single page in plain HTML, CSS and JavaScript:

- **Split layout:** the form on the left and a themed illustration on the right. Below 900 px, only the form is shown.
- **Sign-up with email, name, password and confirmation**, with browser validation (required fields, valid email, at least 6 characters) and a check that both passwords match.
- **"Sign in with Google" button** (simulated), ready for an OAuth integration.
- **Accessible and password-manager friendly:** every field has a label for screen readers and the right `autocomplete` value (`email`, `username`, `new-password`).
- **Visual identity** in black and purple, with Playfair Display for the logo and Inter for the text.

<p align="center"><img src="docs/mobile.png" alt="Mobile version of the sign-up screen, with the form taking the full width" width="260"></p>

## Tech stack

HTML5, CSS3 (Flexbox and media queries) and vanilla JavaScript, with Google Fonts. No frameworks and no build step.

## Results

- **Live demo** at [betobelch.github.io/otakore-login](https://betobelch.github.io/otakore-login/).
- **No password in the console:** the code logged the typed password in plain text to the browser console. That was removed; the demo neither stores nor sends anything.
- **Fixed mobile version:** on small screens the "Already have an account?" link overlapped the heading. The header now flows with the page. Checked at 390 px, with no horizontal scrolling.
- **Copy reviewed:** typos ("Ensira") and half-English buttons ("Sign Up", "Sign in") were fixed.

## Roadmap

- Integration with an authentication service (Firebase Auth, Supabase or a custom back end) and real Google OAuth.
- Inline error messages next to each field instead of `alert`.
- A sign-in screen separate from the sign-up screen.

## Running locally

Open `index.html` in a browser. No dependencies.

## Project structure

```
index.html            page, styles and script
anime-girl-dark.jpg   side illustration
docs/                 screenshots
```

## License and credits

Code released under the [MIT License](LICENSE). The illustration is third-party artwork (the artist's signature is
visible in the image) and is not covered by the license: it is used for study only. For a real project, replace it
with your own or a licensed image.

---

<div align="center">

Made by **Roberto Belchior** · [Bit & Traço](https://any.bittracos.workers.dev)

</div>
