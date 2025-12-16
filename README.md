# Fullstack Todo App

A fullstack todo list application built with Next.js, TypeScript, and Tailwind CSS.

## Features

- ✅ Create, read, update, and delete todos
- 🎨 Beautiful, responsive UI with Tailwind CSS
- ⚡ Fast and optimized with Next.js 16
- 🔄 Real-time updates
- 📱 Mobile-friendly design

## Tech Stack

- **Frontend**: Next.js 16, React 19, TypeScript
- **Styling**: Tailwind CSS 4
- **Backend**: Next.js API Routes
- **Database**: PostgreSQL (coming soon)

## Getting Started

### Prerequisites

- Node.js 20+ or Bun
- npm, yarn, or bun

### Installation

1. Clone the repository:
```bash
git clone https://github.com/RobPruzan/fullstack-todo-app.git
cd fullstack-todo-app
```

2. Install dependencies:
```bash
cd website
npm install
# or
bun install
```

3. Run the development server:
```bash
npm run dev
# or
bun dev
```

4. Open [http://localhost:3000](http://localhost:3000) in your browser

## API Routes

- `GET /api/todos` - Get all todos
- `POST /api/todos` - Create a new todo
- `PATCH /api/todos/[id]` - Update a todo
- `DELETE /api/todos/[id]` - Delete a todo

## Deployment

This app is optimized for deployment on Vercel:

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/RobPruzan/fullstack-todo-app)

## License

MIT
