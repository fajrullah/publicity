# publicity

A RAG-powered internal AI tools project built with Next.js.

## What is Next.js?

[Next.js](https://nextjs.org) is a React framework for building full-stack web applications. It extends React with features like:

- **File-based routing** — files in `app/` or `pages/` automatically become routes
- **Server-side rendering (SSR)** — pages render on the server for fast initial loads and better SEO
- **API routes** — build backend endpoints in the same project (no separate server needed)
- **Static generation (SSG)** — pre-render pages at build time for maximum performance
- **Edge & serverless** — deploy globally with minimal configuration

## Quick Example

### Project structure

```
my-app/
├── app/
│   ├── layout.tsx        # Root layout (wraps all pages)
│   ├── page.tsx          # Home page  →  GET /
│   ├── about/
│   │   └── page.tsx      # About page →  GET /about
│   └── api/
│       └── ask/
│           └── route.ts  # API route  →  POST /api/ask
├── components/
│   └── ChatBox.tsx
└── package.json
```

### Page component (`app/page.tsx`)

```tsx
export default function Home() {
  return (
    <main>
      <h1>Internal AI Tools</h1>
      <p>Ask questions powered by our knowledge base.</p>
    </main>
  );
}
```

### API route (`app/api/ask/route.ts`)

```ts
import { NextRequest, NextResponse } from "next/server";

export async function POST(req: NextRequest) {
  const { question } = await req.json();

  // Call your RAG pipeline here
  const answer = await queryKnowledgeBase(question);

  return NextResponse.json({ answer });
}

async function queryKnowledgeBase(question: string): Promise<string> {
  // Replace with your actual RAG / LLM call
  return `You asked: "${question}"`;
}
```

### Client component with fetch (`components/ChatBox.tsx`)

```tsx
"use client";

import { useState } from "react";

export default function ChatBox() {
  const [question, setQuestion] = useState("");
  const [answer, setAnswer] = useState("");

  async function handleSubmit(e: React.FormEvent) {
    e.preventDefault();
    const res = await fetch("/api/ask", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ question }),
    });
    const data = await res.json();
    setAnswer(data.answer);
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        value={question}
        onChange={(e) => setQuestion(e.target.value)}
        placeholder="Ask something..."
      />
      <button type="submit">Ask</button>
      {answer && <p>{answer}</p>}
    </form>
  );
}
```

## Getting Started

```bash
# Install dependencies
npm install

# Run the development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Learn More

- [Next.js Documentation](https://nextjs.org/docs)
- [Next.js App Router](https://nextjs.org/docs/app)
- [Vercel Deployment](https://vercel.com)
