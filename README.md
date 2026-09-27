<div align="center">

# ✍️ WriteSphere

A modern, responsive landing page designed for content creators, bloggers, and storytellers. Built with clean HTML5 semantic markup, modern CSS styling featuring a Neo-Brutalist aesthetic, and smooth, scroll-triggered animations powered by GSAP.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![GSAP](https://img.shields.io/badge/GSAP-88CE02?style=flat&logo=greensock&logoColor=black)
![License](https://img.shields.io/badge/license-MIT-green)

</div>

---

## 🎮 Overview

WriteSphere is a landing page concept for a writing/publishing platform — think a home for bloggers and storytellers to showcase their work. It pairs a bold, high-contrast Neo-Brutalist visual style with smooth, scroll-driven micro-interactions to create an engaging, modern first impression.

## ⚡ Features

- 🎬 **Scroll-Triggered Micro-Interactions** — smooth entrance and stagger transitions driven by GSAP and ScrollTrigger
- 🎨 **Modern Aesthetic** — clean Neo-Brutalist visual accents, custom badges, high-contrast typography, and solid drop-shadow depth
- 📱 **Fully Responsive Design** — adaptive multi-column grid that shifts smoothly across mobile, tablet, and desktop viewports
- 🧩 **Comprehensive Sections**:
  - Hero showcase with dynamic call-to-action
  - Category overview cards
  - Step-by-step onboarding walkthrough
  - Reader & writer testimonials
  - Interactive contact form and footer newsletter integration

## 🚀 Getting Started

### Prerequisites

Just a web browser. No installation or build step required.

### Run Locally

```bash
# Clone the repository
git clone https://github.com/your-username/writesphere.git

# Navigate into the project directory
cd writesphere

# Open the page directly
open index.html        # macOS
start index.html         # Windows
xdg-open index.html       # Linux
```

Or serve it with any static file server:

```bash
npx serve .
```

Then visit the local address it prints (e.g. `http://localhost:3000`).

## 📁 Project Structure

```
├── images/             # Static graphics and animated illustrations
├── index.html          # Core semantic structure
├── index.css           # Custom styles, theme variables, and media queries
├── index.js            # GSAP timeline configuration and scroll logic
└── package.json        # Project metadata
```

## 🧠 How It Works

1. `index.html` lays out the page's semantic sections: hero, categories, onboarding steps, testimonials, contact form, and footer.
2. `index.css` handles the Neo-Brutalist visual language — bold borders, drop shadows, high-contrast color pairings, and responsive CSS Grid/Flexbox layouts with `clamp()`-based fluid sizing.
3. `index.js` initializes GSAP and registers the ScrollTrigger plugin, defining timelines that animate sections into view (fades, staggers, slide-ins) as the user scrolls.
4. The layout reflows across breakpoints so the multi-column grid gracefully collapses on tablet and mobile.

## 🛠️ Tech Stack

| Layer       | Technology                                              |
|-------------|---------------------------------------------------------------|
| Markup      | HTML5 semantic architecture                                    |
| Styling     | Custom CSS3 (CSS Grid, Flexbox, responsive clamping)            |
| Animations  | GSAP 3 & GSAP ScrollTrigger                                     |
| Typography  | [Space Grotesk](https://fonts.google.com/specimen/Space+Grotesk) (Google Fonts) |
| Icons       | [Remix Icon](https://remixicon.com/) & [Simple Icons](https://simpleicons.org/) CDN |

## 🗺️ Possible Improvements

- [ ] Wire up the contact form and newsletter signup to a real backend or service (e.g. Formspree, Mailchimp)
- [ ] Add dark mode support
- [ ] Add `prefers-reduced-motion` handling for GSAP animations
- [ ] Add real testimonial content and avatars
- [ ] Add SEO meta tags and Open Graph previews

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the [issues page](https://github.com/your-username/writesphere/issues) or open a pull request.

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

<div align="center">
Made with ✍️ and GSAP
</div>
