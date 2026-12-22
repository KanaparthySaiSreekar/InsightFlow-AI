# InsightFlow AI

Upload a data file, ask questions about it in plain English, and get back SQL results with a chart.

## How it works

1. A CSV, Excel, JSON or SQLite file is loaded into its own DuckDB database.
2. Your question and the table schema go to a language model, which writes the SQL.
3. The query runs in DuckDB. If it fails, the error goes back to the model for another try.
4. The result comes back as a table and, where it fits, a bar, line, pie or scatter chart.

You bring your own API key for OpenAI, Google Gemini or Anthropic. Keys are encrypted before they are stored.

## Stack

FastAPI, LangChain, DuckDB, PostgreSQL, SQLAlchemy, Next.js, TypeScript, Tailwind CSS, Recharts.

## Run it

Generate an encryption key and put it in the environment file as `ENCRYPTION_KEY`:

```bash
python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
cp backend/.env.example backend/.env
docker-compose up -d       # app on http://localhost:3000, API docs on http://localhost:8000/docs
```

Without Docker, you need PostgreSQL running:

```bash
cd backend && pip install -r requirements.txt && uvicorn app.main:app --reload
cd frontend && npm install && npm run dev
```

Then sign up, add an API key in settings, create a project from a file, and ask.

## Status

Prototype, without automated tests. The model writes SQL that runs against your uploaded data, so check important results. Change the default secrets in `docker-compose.yml` before putting it anywhere public.

## License

MIT
