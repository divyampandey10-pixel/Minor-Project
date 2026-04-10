# Army Personnel Management System

## Abstract

The **Army Personnel Management System** is a high-altitude personnel monitoring and management application designed to track and manage the health, equipment, and environmental conditions of personnel deployed in extreme environments. The system provides real-time alerts, quick stats, and detailed insights into the status of personnel, ensuring their safety and operational efficiency. It features a login system for administrators, a dashboard for monitoring personnel, and modals for adding and editing personnel details.

## Features

- **Login System**: Secure login for administrators.
- **Dashboard**: Overview of personnel with quick stats and detailed insights.
- **Alerts**: Real-time alerts for critical conditions.
- **Personnel Management**: Add, edit, and delete personnel records.
- **Health, Equipment, and Environmental Monitoring**: Track vital signs, equipment status, and environmental conditions.

## Prerequisites

- [Node.js](https://nodejs.org/) (version 16 or higher)
- [npm](https://www.npmjs.com/) (comes with Node.js)
- [Git](https://git-scm.com/)

## Getting Started

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd <repository-folder>
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm run dev
   ```

4. Open your browser at `http://localhost:5173`

## Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start development server |
| `npm run build` | Build for production |
| `npm run preview` | Preview production build |
| `npm run lint` | Run ESLint |

## Project Structure

```
src/
├── components/       # React components (Login, Dashboard, Modals)
├── index.css         # Tailwind CSS styles
├── main.tsx          # Entry point
├── App.tsx           # Main application component
└── types.ts          # TypeScript interfaces and types
```

## Technologies Used

- [React](https://react.dev/) — Frontend UI library
- [TypeScript](https://www.typescriptlang.org/) — Typed JavaScript
- [Vite](https://vitejs.dev/) — Build tool
- [Tailwind CSS](https://tailwindcss.com/) — Utility-first CSS framework
- [Lucide React](https://lucide.dev/) — Icon library
