# JavaScript_Assignments
A clean, responsive HTML5 &amp; CSS3 portal for browsing 13 JavaScript practice assignments in one unified workspace. Built with zero-JS iframe routing, full-area clickable sidebar navigation, active selection highlights, accessible keyboard focus states, CSS custom properties, and a mobile-friendly layout for instant live previews.
# JS Assignments

A clean, responsive single-page portal for browsing and previewing 13 JavaScript practice assignments side by side using an embedded `<iframe>` workspace.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

> **Live Demo:** [View on GitHub Pages](https://<your-username>.github.io/<your-repo-name>/) *(update after enabling GitHub Pages)*

---

## Features

- **Unified Assignment Hub:** Browse and launch all 13 JavaScript assignments from one index page without opening separate tabs.
- **Zero-JS Navigation:** Uses native `<a target="...">` and `<iframe>` routing for instant switching and lightweight loading.
- **Responsive Layout:** Full-viewport sidebar + preview workspace on desktop, automatically adapting to a horizontal scrollable bar on mobile (`<= 768px`).
- **Accessible & Tactile UI:** Includes keyboard `:focus-visible` outlines, active-item focus highlights, and CSS custom properties for easy theming.

---

## Project Structure

```text
.
├── index.html                  # Main JS Assignments portal
├── README.md
└── Assignments/
    ├── Ass1.html
    ├── Ass2.html
    ├── Ass3.html
    ├── Ass4.html
    ├── Ass5.html
    ├── Ass6.html
    ├── Ass7.html
    ├── Ass8.html
    ├── Ass9.html
    ├── Ass10.html
    ├── Ass11.html
    ├── Ass12/
    │   └── Ass12.html
    └── Ass13.html
```

---

## Assignments Overview

| # | Assignment | File Path | Topic / Description |
| :- | :--- | :--- | :--- |
| 01 | Assignment 1 | [`Assignments/Ass1.html`](Assignments/Ass1.html) | *Add topic (e.g., Variables & Operators)* |
| 02 | Assignment 2 | [`Assignments/Ass2.html`](Assignments/Ass2.html) | *Add topic* |
| 03 | Assignment 3 | [`Assignments/Ass3.html`](Assignments/Ass3.html) | *Add topic* |
| 04 | Assignment 4 | [`Assignments/Ass4.html`](Assignments/Ass4.html) | *Add topic* |
| 05 | Assignment 5 | [`Assignments/Ass5.html`](Assignments/Ass5.html) | *Add topic* |
| 06 | Assignment 6 | [`Assignments/Ass6.html`](Assignments/Ass6.html) | *Add topic* |
| 07 | Assignment 7 | [`Assignments/Ass7.html`](Assignments/Ass7.html) | *Add topic* |
| 08 | Assignment 8 | [`Assignments/Ass8.html`](Assignments/Ass8.html) | *Add topic* |
| 09 | Assignment 9 | [`Assignments/Ass9.html`](Assignments/Ass9.html) | *Add topic* |
| 10 | Assignment 10 | [`Assignments/Ass10.html`](Assignments/Ass10.html) | *Add topic* |
| 11 | Assignment 11 | [`Assignments/Ass11.html`](Assignments/Ass11.html) | *Add topic* |
| 12 | Assignment 12 | [`Assignments/Ass12/Ass12.html`](Assignments/Ass12/Ass12.html) | *Add topic* |
| 13 | Assignment 13 | [`Assignments/Ass13.html`](Assignments/Ass13.html) | *Add topic* |

---

## Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   cd <your-repo-name>
   ```

2. **Run locally**
   - Open `index.html` directly in your browser, **or**
   - Use a local static server (recommended so relative scripts/assets inside assignments work consistently):
     ```bash
     npx serve .
     ```
     *(or use the **Live Server** extension in VS Code).*

---

## Deploying to GitHub Pages

1. Push your project to GitHub.
2. Go to **Settings → Pages** in your repository.
3. Under **Build and deployment → Source**, select **Deploy from a branch**, choose `main` and `/ (root)`, then click **Save**.
4. Your portal will be live at `https://<your-username>.github.io/<your-repo-name>/`.

---

## Author

- **<Your Name>** — [@<your-username>](https://github.com/<your-username>)
