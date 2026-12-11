<div align="center">

# 📄 Docs Mini App

**An interactive document board in React — draggable file cards with smooth physics animations powered by Framer Motion.**

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-0055FF?style=flat-square&logo=framer&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)

</div>

## ✨ Features

- **Draggable cards** constrained to the screen with `dragConstraints` and a shared `ref`
- **Physics-based motion** — elastic drag, bounce stiffness/damping and scale-on-drag
- **Data-driven cards** — each card renders its description, file size and status tag from one array
- **Status footers** ("Download Now" / "Upload") with colour-coded tags
- **Layered layout** — a background layer and a foreground layer of cards

## 🏗️ Project structure

```
src
├── App.jsx
└── components
    ├── Background.jsx   # Backdrop / title layer
    ├── Foreground.jsx   # Card data + drag boundary
    └── Cards.jsx        # Single animated card
```

## 🚀 Getting started

```bash
git clone https://github.com/mzeeshanraza/docs-mini-app-react.git
cd docs-mini-app-react
npm install
npm run dev
```

---

<div align="center">
Built by <a href="https://github.com/mzeeshanraza">Muhammad Zeeshan Raza</a>
</div>
