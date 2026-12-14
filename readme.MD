Personal Project that uses messy workout logs and turns them into structured queryable data, provide insights and summaries.

## Structured extraction

The first extraction slice accepts workout-log text and returns a reviewable JSON object. Gemini is the first provider target; the schema and prompt remain provider-neutral for a later Ollama adapter. PDF-to-text conversion, Google Sheets sync, RAG question answering, and future-workout planning are separate follow-on work.

- Schema: [schemas/workout-log-extraction.schema.json](schemas/workout-log-extraction.schema.json)
- Prompt: [prompts/workout-log-extraction.md](prompts/workout-log-extraction.md)
- Synthetic examples: [examples/workout-log-extraction/cases.json](examples/workout-log-extraction/cases.json)

Example inputs and expected outputs are synthetic and contain no personal workout records. Keep real logs and the original PDF out of this public repository.
