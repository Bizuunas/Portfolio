# Portfolio — Kostas Bizevičius

Front-end / full-stack JavaScript. Vilnius, Lithuania.

This repository collects my coursework, practice projects and client work in one
place. The strongest pieces are listed first; everything below `JavaScript-Full-Stack`
is bootcamp coursework kept for reference rather than as a showcase.

**Live work:** [odontologas-vilniuje.lt](https://odontologas-vilniuje.lt) ·
[vilatola.lt](https://vilatola.lt) ·
[Inside The Box](https://bizuunas.itch.io/inside-the-box-game)

---

## Client work

| Project | What it is | Stack |
| --- | --- | --- |
| `Sodybos Web` | First version of the Vila Tola holiday-house site — static, bilingual, lightbox gallery. Live at vilatola.lt. | HTML, CSS, JS, jQuery |
| `Sodybos Web (Naujas Dizainas)` | Redesign of the same site. | HTML, CSS, JS |

A third version is being rebuilt on Astro with content collections, a Zod schema that
fails the build when a translation is missing, and a hand-written pricing calculator.

## Practice projects

| Project | What it is |
| --- | --- |
| `Pacientu registras` | Patient registry split into an `API` and a `Registras` front end. |
| `Ignitis atranka` | Landing page built for an Ignitis recruitment task. |
| `HotelWeb` | Multi-page hotel site: home, about, contact. |
| `Calculator` | Working calculator in vanilla JavaScript. |
| `ToDoList` | To-do list with persistence. |
| `Clock` | Analogue clock driven by JavaScript. |
| `Grid` | CSS Grid layout exercises. |
| `WorkingLightBulb` | DOM and state exercise. |
| `Animation`, `Crab Animation`, `CrowAnimation` | CSS and JS animation studies. |
| `Mokymuisi`, `Lektoriaus uzduotys` | HTML and CSS fundamentals. |

## `JavaScript-Full-Stack`

Coursework from a 492-hour full-stack JavaScript programme at Vilnius Coding School,
numbered by module: HTML, CSS, SaSS, JavaScript, arrays, objects, functions, DOM,
React, MongoDB, Express, and the final assessment.

### A note on the MongoDB exercises

`MongoDB_pratimai` holds the exercise questions, not the data. The practice datasets
(`listingsAndReviews.json`, `movies.json`, `restaurants.json`) were MongoDB's own
sample collections, around 138 MB in total, and have been removed from this
repository's history — they are not my work and they made the repo slow to clone.

To run those exercises, load MongoDB's sample dataset into an Atlas cluster, or fetch
the collections from
[mongodb/docs-assets](https://github.com/mongodb/docs-assets/tree/drivers).

---

## Running anything here

Most projects are plain HTML, CSS and JavaScript — open `index.html` in a browser.
Projects with a `package.json` need `npm install` then `npm run dev`.
