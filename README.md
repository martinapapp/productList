# React Product List

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-latest-646CFF?logo=vite&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

A simple React app that renders a large list of fake products with dark mode, item selection, and a live counter.

## Index

- [About](#about)
- [Usage](#usage)
- [Development](#development)
- [Contribution](#contribution)
- [License](#license)

---

## About

A practice project for building a performant React UI with a large dataset. The main goal was to learn how to:

- Use `React.memo` to prevent unnecessary re-renders of child components
- Use `useMemo` to memoize derived style objects so they're not recreated on every render
- Pass callback props correctly to memoized components
- Simulate expensive renders with a synchronous `sleep` utility to make optimizations observable
- Generate realistic fake data with **Faker.js**
- Toggle dark mode via state and apply dynamic inline styles

---

## Usage

### Installation

1. Clone or download this repository.
2. Install dependencies:
   ```
   npm install
   ```
3. Start the development server:
   ```
   npm run dev
   ```
4. Open the URL shown in your terminal (usually `http://localhost:5173`).

### Commands

```
npm run dev      // Starts the project so I can see changes live.
npm run build    // Prepares the project for the real world (deployment).
npm run preview  // Lets me check the build version locally.
```

---

## Development

### Pre-Requisites

- Node.js (v18 or higher recommended)
- A text editor
- Basic familiarity with React

### File Structure

| No | File Name | What it does |
| -- | ---------- | ------------ |
| 1 | `index.html` | Entry HTML file — mounts the React root |
| 2 | `index.jsx` | Root component — holds state for counter, dark mode, and selected product |
| 3 | `Product.jsx` | Memoized product card component |
| 4 | `data.js` | Generates 300 fake products using Faker.js |
| 5 | `utils.js` | Contains a synchronous `sleep` helper to simulate slow renders |
| 6 | `style.css` | Global styles for the layout and components |

### Build

The app renders 300 product cards generated with Faker.js. Each card is wrapped in `React.memo` so it only re-renders when its own props change. The parent computes a shared `productStyles` object with `useMemo`, keyed on the `darkMode` flag, so a dark/light toggle doesn't cause all 300 cards to recompute their styles unnecessarily. Clicking a card highlights it by merging a `selectedStyles` override on top of the shared style object.

---

## Contribution

1. Found a bug? Open an issue and I'll try to fix it.
2. Advice? If you have ideas for improving the performance patterns or expanding the product UI, let me know!

### Guideline

Keep changes focused — one feature or fix per pull request. Make sure `npm run build` passes before submitting.

---

## License

Feel free to use this for your own practice! **MIT** License.
