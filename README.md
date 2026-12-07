# WikiAI (Rust)

Ask questions about a Wikipedia article and get answers drawn from the sources the article cites, with links to the sources used.

This is a rewrite of my earlier [WikiAI](https://github.com/LuciusHayden/WikiAI) project, which was in Python. I rewrote it mainly to get better at Rust, and it ended up with more features than the original.

## How it works

1. You give it a Wikipedia article link.
2. The backend scrapes the article's reference list and downloads the cited pages.
3. Each page is embedded and stored in a [Qdrant](https://qdrant.tech/) vector database.
4. When you ask a question, the three most relevant pieces of source text are retrieved and passed to the language model along with your question.
5. The answer comes back with the links it was based on.

The model is told to say it doesn't know when the sources don't contain the answer, and to point out when sources disagree.

## Built with

- **Backend:** Rust, [axum](https://github.com/tokio-rs/axum), tokio, [langchain-rust](https://github.com/Abraxas-365/langchain-rust), Qdrant, OpenAI (GPT-3.5 and embeddings)
- **Scraping:** reqwest and the scraper crate
- **Frontend:** Angular 18 with Bootstrap

## Running it

You need Rust, Node.js, Docker, and an OpenAI API key.

```sh
# 1. Start Qdrant
docker run -p 6333:6333 -p 6334:6334 qdrant/qdrant

# 2. Start the backend (serves on http://127.0.0.1:3000)
cd backend
export OPENAI_API_KEY=your-key-here
cargo run

# 3. Start the frontend (serves on http://localhost:4200)
cd frontend
npm install
npm start
```

Then open the frontend, paste a Wikipedia link as the main reference, and ask a question.

## API

| Method | Route | Body | What it does |
| --- | --- | --- | --- |
| `POST` | `/set-references` | `{"link": "<wikipedia url>", "id": 0}` | Load an article and its cited sources |
| `POST` | `/query` | `{"query": "<question>"}` | Ask a question; returns the answer and its sources |
| `GET` | `/get-references` | | List the sources that were loaded |
| `GET` | `/get-main-reference` | | Show the current article |
| `POST` | `/reset-llm` | | Switch back to a plain chat model that doesn't use sources |

## Limitations

- Rust is not the easiest language for AI applications. langchain-rust works, but it has fewer options than the Python version of LangChain, so there is less control over retrieval than I would like.
- Only cited sources with `https` links are loaded.
- The frontend is minimal. I care more about the backend, so that is where the work went.
