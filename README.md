# Next.js AI Assistant Starter

Production-ready **Next.js App Router + TypeScript** starter featuring a clean LLM chat API route handler (`app/api/chat/route.ts`) with payload validation, context window slicing, and environment-based configuration.

## Features
- **Next.js App Router** (`POST /api/chat`) with strict TypeScript types
- Context-bounded message slicing (last 12 turns)
- Clean upstream error propagation and JSON validation
- Ready for OpenAI or OpenAI-compatible LLM endpoints

## Environment Setup (`.env.local`)
```env
OPENAI_API_KEY=your_openai_api_key_here
OPENAI_MODEL=gpt-4o-mini
```

## Usage Example (`curl`)
```bash
curl -X POST http://localhost:3000/api/chat \
  -H "Content-Type: application/json" \
  -d '{
    "messages": [
      { "role": "system", "content": "You are a helpful engineering assistant." },
      { "role": "user", "content": "Summarize how Next.js Route Handlers work." }
    ]
  }'
```

## Author
**Tandle Saikiran** — [Portfolio](https://webzap.in/) · [LinkedIn](https://www.linkedin.com/in/tandlesaikiran/)
