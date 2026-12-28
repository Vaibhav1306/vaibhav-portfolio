# Vaibhav Shrivastava

AI Engineer and Software Engineering Lead. Live at **[vaibhavs-dev.vercel.app](https://vaibhavs-dev.vercel.app)**

This is the source of my site: my work on AI agents, RAG, evals and engineering leadership, plus an assistant that answers questions about it by text or voice.

## The assistant

- Answers in first person from a fixed set of facts, with rules against adding to them
- `openai/gpt-oss-120b` on Groq for chat, `whisper-large-v3-turbo` for voice input
- Stops listening about a second after you stop speaking

## Run it

```bash
npm install
echo "VITE_GROQ_API_KEY=your_key" > .env
npm run dev
```

`npm run build` renders the page to static HTML at build time. Pushes to `main` deploy on Vercel.
