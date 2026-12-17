# Campus Work (StudentFairWork)

A student part-time job website built for the Web Programming final project at Yuan Ze University.
It supports **UN Sustainable Development Goal 8 (Decent Work and Economic Growth)** by helping
students find part-time roles with clear pay, study-friendly shifts and honest information.

Built with plain HTML, CSS and JavaScript. No frameworks, no build step, no server.

## Pages and features

| Page | What it does |
|---|---|
| `index.html` | Home page: auto-sliding banner, SDG 8 intro, job list with filters, tools, contact form |
| `quiz.html` | "Find My Role": 6 questions (mostly personality) that match you to roles |
| `cv.html` | CV builder: form, live preview, ID photo upload, print or save as PDF |
| `post-job.html` | Employers post a role; it appears on the home page and in the quiz |

Highlights:

- **Job list** drawn from a JavaScript array, with shift filters, keyword search and an "open roles only" toggle
- **Header search** works on every page and filters the job list
- **Quick Apply** modal with validation and a warning above 20 hours a week
- **Fair-work commitments** that employers tick when posting (pay on time, breaks, exam-week swaps, written agreement)
- **Student roles are capped at 20 hours a week** when posting, so classes come first
- Keyboard accessible controls, visible focus styles, reduced-motion support

## Project structure

```
index.html
quiz.html
cv.html
post-job.html
assets/
  css/   grid.css, style.css, responsive.css
  img/   slider/, tour/, and other images
  fonts/ Themify icons
```

## Run it

Open `index.html` in a browser, or use GitHub Pages (Settings, Pages, branch `main`, folder `/ (root)`).

## Notes

- This is a **demo**. Posted jobs are saved in the browser (`localStorage`), so they are only visible on the
  device that posted them. The contact form and the apply form do not send data anywhere.
- Job, pay and hour figures are **sample data**, not real listings.
- Everything users type is escaped before it is shown on a page.

## Credits

- Icons: [Themify Icons](https://themify.me/themify-icons)