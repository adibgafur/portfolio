<div align="center">

# Adib Gafur | Portfolio

A minimal, modern single-page portfolio, built with **React** in a single `index.html` file.

[![Live site](https://img.shields.io/badge/Live_site-adibgafur.github.io-2b39c9?style=for-the-badge&logo=githubpages&logoColor=white)](https://adibgafur.github.io)

</div>

---

## ✨ Features

- **One section at a time:** Home, About, Education, Skills, Projects, Research, Leadership and Contact. Each menu button shows only its own section, and the address (for example `#projects`) can be shared.
- **Home page:** typing animation, an orbiting tech-stack visual and GitHub, LinkedIn and email icons.
- **About page:** profile summary and an interactive "Want to know me?" map.
- **Projects page:** filter by Web, AI or Desktop, with icons and links to each GitHub repository.
- **Contact page:** email, phone, WhatsApp, GitHub and LinkedIn cards, plus a message form that opens the visitor's email app.
- **Responsive and accessible:** works on phones and desktops, follows light or dark mode automatically, and respects "reduce motion" settings.
- **No build step:** the whole site is one file, with React loaded from a CDN.

## 🚀 Run Locally

Double-click `index.html` to open it in a browser. An internet connection is needed because React and the fonts load from a CDN.

## 🌐 Deploy to GitHub Pages

1. Create a **public** repository named exactly `adibgafur.github.io`.
2. Upload `index.html` (and this `README.md`) to the `main` branch.
3. Open **Settings → Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose **main** and **/ (root)**, then click **Save**.
4. After about a minute the site is live at **https://adibgafur.github.io**.

Every time `index.html` is changed on `main`, the site updates automatically.

## ✏️ Edit the Content

Open `index.html` and look at the top of the `<script>` section. The content is stored in simple lists:

| What to change | Look for |
| --- | --- |
| Email and GitHub link | `GH` and `MAIL` |
| Skills | `SKILLS` |
| Projects and their links | `PROJECTS` |
| "Want to know me?" circles | `ME` |

Colors and fonts are the CSS variables at the top of the `<style>` section.

## 🗂 Repository Contents

```text
├── index.html    # the entire portfolio
└── README.md
```

## 📬 Contact

**Adib Gafur** · Software Engineer
[Portfolio](https://adibgafur.github.io) · [LinkedIn](https://www.linkedin.com/in/adib-gafur-a0392435a/) · [Email](mailto:adib.nsu.cse@gmail.com)
