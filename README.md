# E-Cell IIIT Sonepat: Website

> The website of the Entrepreneurship Cell at IIIT Sonepat: events, registrations, campus ambassadors and a college leaderboard.

**Status:** Completed (2023) · **Stack:** React, Vite, SCSS, Sanity
**API:** [ecell-server](https://github.com/prashant-software-developer/ecell-server)

## About

E-Cell IIIT Sonepat is a student-run body that promotes entrepreneurship on campus. The site presents the cell and its team, lists upcoming and past events with details and registration, and shows a leaderboard of participating colleges. Content such as team and event media comes from Sanity; registrations go to the E-Cell API.

## Pages

| Page | What it shows |
|---|---|
| Home | intro, highlights and upcoming events |
| About | the cell, its mission and team |
| Events / Event details | all events, and one event with registration |
| College | participating colleges |
| Leaderboard | ranked participants |
| Contact | contact form |

## Tech stack

| Layer | Tools |
|---|---|
| Frontend | React, Vite, React Router, SCSS |
| Content | Sanity |
| Other | axios, react-helmet (SEO), lazy-loaded images, carousel |
| Hosting | Vercel (`vercel.json` rewrites for client-side routes) |

## Getting started

```bash
git clone https://github.com/prashant-software-developer/ecell-client.git
cd ecell-client
npm install
npm run dev     # http://localhost:5173
```

Set `VITE_BACKEND_HOST` in `.env` to the API address (for local work, the address `ecell-server` runs on).

## Credits

Built with [Priya434](https://github.com/Priya434) for E-Cell IIIT Sonepat.

## License

MIT, see [LICENSE](LICENSE).

---

<sub>Built by [Prashant Kumar Singh](https://prashantworks.com) · [GitHub](https://github.com/prashant-software-developer) · [LinkedIn](https://www.linkedin.com/in/prashant-product-engineer)</sub>
