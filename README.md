# Pathfinder

A Go command-line prototype for retrieval-augmented generation (RAG) over local documents.

## Workflow

- `ingest`: reads input data, chunks text and creates embeddings for vector search.
- `ask`: retrieves relevant context from Chroma and invokes the language model.
- Separate parser, embedding, Chroma and RAG packages make the pipeline easier to reason about and extend.

## Technology

Go 1.23.6 · Chroma · Google Generative AI SDK · Docker Compose.

## Local development

The [`docker-compose.yml`](./docker-compose.yml) includes Chroma and the Pathfinder service. Create a local `.env` for the provider credentials and Chroma connection settings before using the Compose setup. Do not commit credentials.

Build the CLI from the repository root and use a running, configured Chroma instance:

```bash
go build -o pathfinder ./cmd/pathfinder
./pathfinder ingest --data ./data
./pathfinder ask "What is described in the data?" -k 5
```

See `cmd/pathfinder/main.go` and `internal/config/` for the current CLI flags and configuration. This is a development prototype, not a hosted service.
