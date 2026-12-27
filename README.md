# OmniLab — Virtual Science Campus

An interactive virtual science laboratory, STEM smart-learning studio, and algorithm/ML exploration web app built with React, TypeScript, Vite, Tailwind CSS, Express, and optional server-side Google Gemini integration.

---

## Key Features

- **Multi-Division Virtual Science Lab**: Interactive Physics, Chemistry, Biology, Astronomy, Engineering, and Environmental Science labs with an apparatus cabinet, chemical pouring workflow (`ChemicalPourWorkflow`), deterministic reaction engine, live data graphs, and CSV/PDF export.
- **AI Smart Learning Studio**: Structured bilingual STEM lessons (English & Kannada), Canvas 2D concept animations, audio narration support, and interactive quizzes.
- **Universal Science Explorer & Experiment Creator**: Ask scientific questions, inspect underlying equations and safety classifications (`SafetyGuardian`), and design structured experiment protocols.
- **Algorithm & ML Explorer**: Step-by-step algorithm execution visualizers, complexity comparison panels, UCI dataset exploration, and an interactive ML playground.
- **Offline-Resilient Deterministic Core**: Core lab simulations, equations, safety rules, and algorithm visualizations run deterministically even when no external AI API key is configured.

---

## Tech Stack

- **Frontend**: React 19, TypeScript, Vite 8, Tailwind CSS v4, Recharts, Lucide React, Motion, jsPDF
- **Backend**: Node.js, Express 4 (`server.ts`), `@google/genai` (server-side only), `dotenv`, `tsx`

---

## Local Setup & Run

### Prerequisites
- Node.js `>= 20.x`
- npm `>= 10.x`

```bash
git clone https://github.com/nithin-reddy2118/omnilab.git
cd omnilab
npm install
cp .env.example .env
npm run dev
```

Open `http://localhost:3000` in your browser.

### Verification & Production Build
```bash
npm run lint        # TypeScript type-check (tsc --noEmit)
npm run build       # Production Vite bundle -> dist/
npm start           # Run server via tsx
```

---

## Environment Variables

Copy `.env.example` to `.env` (never commit `.env`):

| Variable | Required | Description |
| --- | --- | --- |
| `PORT` | No | Express server port (default: `3000`) |
| `GEMINI_API_KEY` | Optional | Server-side Google Gemini API key for concept explanations and TTS narration |
| `GEMINI_MODEL` | Optional | Override default Gemini model name |

---

## Project Structure

```text
omnilab/
├── .env.example
├── .gitignore
├── LICENSE
├── README.md
├── index.html
├── package.json
├── server.ts                  # Express API + Vite dev/static server
├── server/                    # Server-side AI & smart learning services
├── public/                    # Static assets & favicon
└── src/
    ├── App.tsx                # Application router & shell
    ├── components/            # Lab, Explorer, Smart Learning, Algorithms & UI components
    ├── context/               # Global LabContext state
    ├── data/                  # Curricula, divisions, chemicals, reactions, algorithms
    ├── engine/                # Deterministic chemistry, physics, ML, discovery & safety engines
    ├── pages/                 # Multi-division virtual campus views
    ├── types/                 # Shared TypeScript interfaces
    └── utils/                 # CSV/PDF/JSON export utilities
```

---

## Screenshots & Demo

Live demo link and screenshots will be added soon.

---

## Contributors

- **Nithin Reddy** ([@nithin-reddy2118](https://github.com/nithin-reddy2118))

---

## License

Licensed under the [MIT License](./LICENSE).
