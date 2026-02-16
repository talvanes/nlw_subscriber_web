# NLW React - CodeCraft Summit 2025

A modern event subscription and referral system built during RocketSeat's Next Level Week (NLW). This application provides a complete solution for event registration with a gamified referral program, featuring real-time ranking and invitation tracking.

## 🎯 Overview

This project is a landing page and subscription system for **CodeCraft Summit 2025**, a fictional developer conference. It demonstrates modern React/Next.js patterns with a focus on user experience, form validation, and a referral incentive system.

### Event Details

- **Event**: CodeCraft Summit 2025
- **Date**: March 15-17, 2025
- **Time**: 18:00 - 21:00 (UTC-3)
- **Format**: Online & Free
- **Topics**: Software development, system architecture, emerging technologies, talks, workshops, and hackathons

## ✨ Features

### Home Page

- Event information display with live indicator
- Subscription form with real-time validation
- Responsive design for mobile and desktop

### Invite/Referral System

- Unique invite link generation for each subscriber
- One-click copy to clipboard functionality
- Referral statistics tracking:
    - Link access count
    - Completed subscriptions
    - Current ranking position

### Ranking Leaderboard

- Top 3 referrers displayed with medal icons (gold, silver, bronze)
- Real-time position tracking
- Competitive gamification element

## 🛠️ Tech Stack

### Framework & Runtime

- **[Next.js 15.1.7](https://nextjs.org/)** - React framework with App Router
- **[React 19](https://react.dev/)** - UI library with latest features
- **[TypeScript 5](https://www.typescriptlang.org/)** - Type-safe development

### Styling

- **[Tailwind CSS 4.0.8](https://tailwindcss.com/)** - Utility-first CSS framework
- **[tailwind-merge](https://github.com/dcastil/tailwind-merge)** - Merge Tailwind classes without conflicts
- **Custom color palette** - Blue, purple, danger, and gray scale
- **Google Fonts** - Oxanium (headings) and Montserrat (body text)

### Form Handling

- **[React Hook Form 7.54.2](https://react-hook-form.com/)** - Performant form library
- **[Zod 3.24.2](https://zod.dev/)** - TypeScript-first schema validation
- **[@hookform/resolvers](https://github.com/react-hook-form/resolvers)** - Zod integration

### Icons & Assets

- **[Lucide React](https://lucide.dev/)** - Beautiful open-source icons
- **SVG Assets** - Logo and medal icons

### Code Quality

- **[Biome](https://biomejs.dev/)** - Fast linter and formatter
- **EditorConfig** - Consistent coding style

## 📁 Project Structure

```
nlw_react/
├── public/
│   └── background.png          # Page background image
├── src/
│   ├── app/
│   │   ├── globals.css         # Global styles and Tailwind config
│   │   ├── layout.tsx          # Root layout with fonts and metadata
│   │   ├── (home)/
│   │   │   ├── page.tsx        # Home page with event info
│   │   │   └── subscription-form.tsx  # Subscription form component
│   │   └── invite/
│   │       ├── page.tsx        # Invite/referral page
│   │       ├── invite-link-input.tsx  # Copy-to-clipboard link
│   │       ├── ranking.tsx     # Leaderboard component
│   │       └── stats.tsx       # Referral statistics
│   ├── assets/
│   │   ├── logo.svg            # DevStage logo
│   │   ├── medal-cooper.svg    # Bronze medal icon
│   │   ├── medal-gold.svg      # Gold medal icon
│   │   └── medal-silver.svg    # Silver medal icon
│   └── components/
│       ├── Button.tsx          # Reusable button component
│       ├── IconButton.tsx      # Icon button component
│       └── Input.tsx           # Compound input components
├── biome.json                  # Biome configuration
├── next.config.ts              # Next.js configuration
├── postcss.config.mjs          # PostCSS configuration
├── tailwind.config.ts          # Tailwind configuration
└── tsconfig.json               # TypeScript configuration
```

## 🎨 Design System

### Color Palette

| Color    | Hex       | Usage                       |
| -------- | --------- | --------------------------- |
| Blue     | `#6f9de2` | Primary actions, highlights |
| Purple   | `#9871f3` | Live indicator, accents     |
| Danger   | `#f05d6c` | Error states, validation    |
| Gray 100 | `#dae4f2` | Primary text                |
| Gray 200 | `#c8d0da` | Headings                    |
| Gray 300 | `#95a1b1` | Secondary text              |
| Gray 400 | `#6f7d90` | Placeholders                |
| Gray 500 | `#2a313c` | Button backgrounds          |
| Gray 600 | `#21252c` | Borders                     |
| Gray 700 | `#191d24` | Card backgrounds            |
| Gray 800 | `#13161b` | Input backgrounds           |
| Gray 900 | `#0f1216` | Page background             |

### Typography

- **Headings**: Oxanium (weights: 500, 600)
- **Body**: Montserrat (weights: 400, 600)

### Components

#### Button

Full-width button with hover state transitions from gray to blue.

#### IconButton

Compact button for icon actions with same hover behavior.

#### Input (Compound Pattern)

- `InputRoot` - Container with focus and error states
- `InputIcon` - Icon wrapper with color transitions
- `InputField` - Input element with placeholder styling

## 🚀 Getting Started

### Prerequisites

- Node.js 18+
- npm, yarn, pnpm, or bun

### Installation

1. Clone the repository:

```bash
git clone <repository-url>
cd nlw_react
```

2. Install dependencies:

```bash
npm install
# or
yarn install
# or
pnpm install
# or
bun install
```

3. Run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

4. Open [http://localhost:3000](http://localhost:3000) in your browser.

### Available Scripts

| Script          | Description                             |
| --------------- | --------------------------------------- |
| `npm run dev`   | Start development server with Turbopack |
| `npm run build` | Build for production                    |
| `npm run start` | Start production server                 |
| `npm run lint`  | Run Next.js linter                      |

## 📱 Responsive Design

The application is fully responsive with breakpoints for:

- **Mobile**: Default styles
- **Desktop (md)**: Enhanced layouts with side-by-side components

Key responsive features:

- Flexible grid layouts
- Adaptive typography scaling
- Touch-friendly form inputs
- Optimized spacing for all screen sizes

## 🔧 Configuration

### Next.js Configuration

The project uses Next.js 15 with Turbopack for faster development builds.

### Tailwind CSS v4

Custom theme configuration in [`globals.css`](src/app/globals.css) using the new `@theme` directive.

### Biome

Fast linting and formatting as an alternative to ESLint and Prettier.

## 📄 License

This project is licensed under a custom license that permits free use provided the original author is credited. See the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **[RocketSeat](https://rocketseat.com.br/)** - For organizing NLW and providing the project foundation
- **Next.js Team** - For the amazing framework
- **Tailwind Labs** - For the utility-first CSS framework

---

Built with 💜 during RocketSeat's Next Level Week
