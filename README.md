<div align="center">

<img src="assets/News-App-cover-rounded.png" alt="Khaloda News cover" width="100%" />

# Khaloda News

**An Angular 14 news portal: live NewsAPI headlines in a Bootstrap 5 carousel and card grids, with an Egypt section (sports, technology, business), a USA section and an article page.**

<p>
  <img src="https://img.shields.io/badge/Angular-DD0031?style=for-the-badge&logo=angular&logoColor=white" alt="Angular" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white" alt="Bootstrap" />
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-663399?style=for-the-badge&logo=css&logoColor=white" alt="CSS3" />
</p>

<a href="https://khaledashraf.vercel.app/en/projects/news-app"><b>Portfolio</b></a> &nbsp;•&nbsp; <a href="https://github.com/KhaledAshrafH/OnlineNewsApp/issues"><b>Report an Issue</b></a>

</div>

---

## 📖 About

**Khaloda News** is a single-page news portal built with **Angular 14**. It loads live headlines from the [NewsAPI](https://newsapi.org/) `top-headlines` endpoint and shows them as a **Bootstrap 5 carousel** on the home page and as **card grids** for each section. Each section is its own routed page with its own API request, and a custom `cut` pipe shortens every description to 100 characters on the cards.

<p align="center">
  <img src="assets/home.png" alt="Home page: carousel of BBC News headlines under the Khaloda News navbar" width="100%" />
</p>

<sub>Screenshots of the production build. The NewsAPI responses were replaced with sample articles and images served locally, so the headlines read “Sample headline”.</sub>

## ✨ Features

| Page | Route | Source |
|---|---|---|
| 🏠 **Home** | `/home` (and any unknown URL) | Carousel of the top **BBC News** headlines (`sources=bbc-news`) |
| 🇪🇬 **Egypt News** | `/egyptnews` | Card grid of Egypt's top headlines (`country=eg`) |
| ⚽ Sports | `/egyptnews/sports` | `country=eg&category=sports` |
| 💻 Technology | `/egyptnews/technology` | `country=eg&category=technology` |
| 💼 Business | `/egyptnews/business` | `country=eg&category=business` |
| 🇺🇸 **USA News** | `/usanews` | Card grid of US top headlines (`country=us`) |
| 📰 **Details** | `/details/:id` | Full image, title and description of one article |
| ℹ️ **About** | `/about` | Static page (placeholder text) |

- **Responsive navbar** in plain HTML and SCSS: hover dropdowns for the Egypt and USA sections, and a CSS-only hamburger menu (a hidden checkbox) on small screens.
- **One service, six endpoints:** `NewsService` wraps every request in an `Observable`, and each page subscribes to its own.
- **Shared template:** the Sports, Technology and Business pages reuse the Egypt page's card template with a different request.

<table>
  <tr>
    <td width="50%"><img src="assets/egypt.png" alt="Egypt News card grid" /></td>
    <td width="50%"><img src="assets/details.png" alt="Article details page" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Egypt News: cards with the description cut to 100 characters</sub></td>
    <td align="center"><sub>Details page opened from a card</sub></td>
  </tr>
</table>

## 🔄 How It Works

```mermaid
flowchart LR
    N[Navbar<br/>routerLink] --> R{Angular Router}
    R --> H[HomeComponent]
    R --> E[EgyptNewsComponent<br/>+ Sports / Technology / Business]
    R --> U[UsaNewsComponent]
    R --> D[DetailsComponent]
    H & E & U & D --> S[NewsService<br/>HttpClient]
    S -->|GET v2/top-headlines| API[(NewsAPI.org)]
    API -->|articles JSON| S
    E -->|Go somewhere: /details/i| D
```

## 🛠️ Tech Stack

| Area | Technologies |
|---|---|
| **Framework** | Angular 14.1 (components, router, HttpClient, RxJS 7) |
| **Language** | TypeScript 4.7 |
| **UI** | Bootstrap 5.2 (carousel, cards), SCSS, custom responsive navbar |
| **Data** | NewsAPI.org `v2/top-headlines` |
| **Tooling** | Angular CLI 14, Karma + Jasmine (generated specs) |

## 📁 Project Structure

```text
OnlineNewsApp
└── src/
    ├── index.html, main.ts, styles.scss
    ├── assets/pageStyle.scss               # card grid styles shared by the news pages
    └── app/
        ├── app.module.ts, app-routing.module.ts
        ├── service/news.service.ts         # the six NewsAPI requests
        ├── pipes/cut.pipe.ts               # {{ text | cut:100 }}
        ├── components/nav-bar/             # responsive navbar with dropdowns
        └── pages/
            ├── home/                       # BBC headlines carousel
            ├── egypt-news/                 # card grid + sports/, technology/, business/
            ├── usa-news/
            ├── details/
            └── about/
```

## 🚀 Getting Started

**Prerequisites:** Node.js 16 or newer (tested with Node 22) and a free API key from [newsapi.org](https://newsapi.org/register).

```bash
git clone https://github.com/KhaledAshrafH/OnlineNewsApp.git
cd OnlineNewsApp
npm ci
```

Put your key in place of the `apiKey` value in the six URLs in `src/app/service/news.service.ts`, then:

```bash
npm start              # http://localhost:4200
npm run build          # production build in dist/news-app
```

`npm test` runs the Karma specs that Angular CLI generated: 5 of 14 pass. The other 9 fail because the test modules do not provide `HttpClient`.

## 📄 License

No license has been chosen for this project yet, so all rights are reserved by default.

---

<div align="center">
  <sub>Built by <a href="https://github.com/KhaledAshrafH">Khaled Ashraf</a> &nbsp;·&nbsp; <a href="https://khaledashraf.vercel.app/en">Portfolio</a> &nbsp;·&nbsp; <a href="https://linkedin.com/in/5aleda4rf">LinkedIn</a></sub>
  <br />
  <sub>If you find this project useful, consider giving it a ⭐</sub>
</div>
